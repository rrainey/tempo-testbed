# Tempo-BT: Skydiver Pose & Orientation Estimation

*Master technical reference for the Tempo ecosystem (`tempo-bt`, `tempo-core`, `tempo-testbed`). Originally drafted February 2026; expanded December 2026 to document all current on-device and analysis-side implementations, empirical corpus benchmarks, verified bugs, and improvement directions.*

---

## 1. The Core Problem

A Tempo-BT logger rides loosely in a skydiver's jumpsuit chest pocket or pouch, with no fixed mechanical mount and (by default) no magnetometer heading lock. As a result, **two unknown transforms** separate the logged inertial data from the skydiver's true world-frame pose:

1. **Mounting / Pocket Transform (`R_B←D` / `q_D→B`)**: How the device's PCB/sensor frame (`D`) sits relative to the skydiver's torso/body frame (`B`). Unknown for each jump, assumed approximately constant throughout the jump.
2. **Inertial Heading Offset (`ψ` / `q_NED←E`)**: In 6-DOF (IMU-only) mode, the on-device AHRS locks pitch and roll to gravity in a pseudo-NED Earth frame (`E`, called `R` in the formation module), but its heading starts at an arbitrary azimuth at boot and drifts over time due to uncompensated gyroscope bias.

Recovering skydiver pose requires reverse-engineering both transforms from flight-phase physics (atmospheric freefall drag, quasi-steady canopy flight, GNSS velocity/ground track, and—when enabled—magnetometer readings).

---

## 2. End-to-End Architecture & Coordinate Frames

```mermaid
flowchart LR
    subgraph FW["tempo-bt Firmware (nRF5340)"]
        ICM["ICM-42688-V\n200 Hz FIFO\n±8g, ±500 dps"] --> AHRS["Fusion AHRS (NED)\n6-DOF default\n(mag_mode=0)"]
        MAG["MMC5983MA Mag\n(disabled by default)"] -.-> AHRS
        AHRS --> LOG["Aggregator (20 Hz)\n$PIMU + $PIM2\n(+$PMAG if enabled)"]
    end

    subgraph CORE["tempo-core Ingestion"]
        LOG --> DR["DropkickReader\n• 20 Hz imuPackets / im2Packets\n• GNSS-cadence logEntries\n• $PMAG not parsed"]
    end

    subgraph EST["Unified Pose Engine (tempo-core)"]
        DR --> OFF["offline-ahrs.ts\n20 Hz Mahony Fallback\n(v110 / missing $PIM2)"]
        DR --> TORSO["analysis/torso-orientation.ts\n• Two-phase pocket-agnostic R(T←IMU)\n• Canopy wind + linear yaw-drift fit\n• Final-approach / single-window fallback"]
        OFF --> TORSO
        TORSO --> FORM["formation/orientation-estimator.ts\nestimateFormationPose()\nActive Body→BEF quaternions"]
    end

    subgraph USE["Consumers (tempo-testbed + tempo-core)"]
        FORM --> FV["FormationViewer.tsx\n3D HumanoidMesh\n(+ optional manual azimuth trim)"]
        TORSO --> OA["opening-anomalies.ts\nOff-heading & Line Twist"]
        TORSO --> LF["landing-flare.ts\n2D Flare Stick Figures"]
    end
```

### Coordinate Frame Definitions

| Frame | Symbol | Axes Definition | Notes |
|---|---|---|---|
| **Device / IMU** | `D` / `IMU` | ICM-42688-V body axes on PCB (`±Z` is flat enclosure face normal) | Raw specific force (`m/s²`) and angular rate (`rad/s`) logged in `$PIMU`. |
| **AHRS Earth** | `E` (or `R`) | Gravity-aligned NED: `+Z` down, `+X/+Y` horizontal at arbitrary, drifting azimuth | On-device Fusion AHRS reference frame (`FusionConventionNed`). |
| **Navigation** | `NED` | `+X` True North, `+Y` East, `+Z` Down | Standard aviation frame; used for GNSS track and `torso-orientation.ts`. |
| **Base Exit Frame** | `BEF` | Origin at base jumper; `+X` along jump-run track, `+Y` right, `+Z` down | Used by `FormationViewer.tsx`; mapped to Three.js world via `X→X, Y→Z, Z→-Y`. |
| **Body / Torso** | `B` / `T` | `+X` forward (out of chest when standing), `+Y` right, `+Z` down (head→feet) | Right-handed (`Y = Z × X`). Belly-to-earth freefall corresponds to pitch `≈ -90°` (`+X` down, `-Z` head forward). |

### Physical Observables by Flight Phase

- **Stable Belly-to-Earth Freefall**: Unlike freefall in a vacuum, a skydiver in the atmosphere is only near 0 g briefly after exit. By ~10–15 s after exit (terminal velocity), aerodynamic drag balances weight and the accelerometer again reads ~1 g (`~9.81 m/s²`) opposing gravity (i.e., specific force pointing upward, chest-to-back `-X_b`, so `-f` points out of the chest `+X_b`). Because skydivers fly with a chest arch, the raw angle between canopy `-f` and freefall `-f` across the corpus sits in **`67.5°–92.5°`**.
- **Steady Canopy Flight**: Under an open canopy in straight, unaccelerated glide, the accelerometer measures a clean ~1 g specific force opposing gravity (`a_D ≈ -g · ẑ_upright^D`). Because sport jumpers vary their harness posture (sometimes loosening the chest strap to lean forward), no artificial harness-recline offset is imposed; steady canopy flight defines `0°` upright pitch directly.
- **Canopy Ground Track (`$GNVTG`) & Wind**: Under canopy, the jumper hangs facing into the canopy's airspeed vector (`v_ground(t) = W + V_air · u(heading(t))`). Across multiple steady canopy legs, wind vector `W`, canopy airspeed `V_air`, AHRS yaw offset `ψ_0`, and linear gyro yaw drift `ω_drift` are jointly observable. On final approach, parachutists are trained to land directly into the wind, making final approach a low-crab fallback heading anchor when a canopy ride lacks heading diversity (bearing in mind that wind direction and speed can shear with altitude between opening and landing).

---

## 3. On-Device Firmware Pipeline (`tempo-bt`)

Primary source files (under `tempo-bt/zephyr/tempo-bt-v1/`):
- `src/services/orientation.c` & `include/services/orientation.h`
- `src/services/imu_icm42688.c`
- `src/services/mag_mmc5983ma.c`
- `src/services/aggregator.c`
- `src/config/settings.c`
- `Fusion/FusionAhrs.c`, `Fusion/FusionAhrs.h`, `Fusion/FusionBias.c`

### Implementation Summary
- **IMU Sampling**: ICM-42688 / ICM-42688-V hardware FIFO polled every 20 ms (`FIFO_POLL_PERIOD_MS = 20`) at **200 Hz**, configured to **`±8 g`** and **`±2000 °/s`** (`imu_icm42688.c`; raised from `±500 °/s` in December 2026 after corpus analysis showed `±500.3 °/s` saturation on 4 of 31 jumps). Sample timestamps are reconstructed by stepping backward from the FIFO drain time in 5 ms increments.
- **AHRS Evolution**:
  - **v1.0.0 (`$PVER` 110)**: Used a simplified custom Fusion subset (`src/attic/fusion.c`) with incompatible rejection/feedback behavior. All 9 v110 logs in the test corpus fail gravity-agreement checks.
  - **v1.2.0+ (`$PVER` 112/114/115)**: Switched to upstream `xioTechnologies/Fusion` (commit `b1d09be`). Runs continuously from boot and is never reset between flights (`orientation_reset()` and `orientation_set_heading()` exist in the API but have no callers).
- **AHRS Settings (`aggregator.c` & `orientation.c`, updated December 2026)**:
  - `convention = FusionConventionNed`
  - `gain = 0.5f` (ramps down from `INITIAL_GAIN = 10.0f` over `INITIALISATION_PERIOD = 3.0f` s; in no-mag mode, `FusionAhrsSetHeading(ahrs, 0.0f)` zeroes yaw during initialization)
  - `gyroscopeRange`: dynamically read from `imu_get_config()` (`2000.0f` dps) so AHRS saturation recovery always matches the hardware range
  - `accelerationRejection = 10.0f` (degrees), `magneticRejection = 10.0f` (degrees)
  - `recoveryTriggerPeriod`: configured as `5.0f` seconds and converted internally via `roundf(recovery_trigger_period / sample_period)` → **`1000` samples** at 200 Hz
  - **Gyroscope Bias Compensation (`FusionBias`)**: Wired into `orientation.c` at 200 Hz. Adapts on stationary periods (`< 3 °/s` for `5 s`) while on the ground (`IDLE` / `ARMED`), and freezes (`orientation_set_bias_tracking(false)`) during active flight logging (`aggregator_start()` → `aggregator_stop()`) so slow coordinated aircraft climbing turns cannot corrupt the learned offset. Raw uncompensated readings remain logged in `$PIMU`.
- **Logged Quaternion Convention (`$PIM2`)**: `FusionAhrs` maintains the **Sensor → Earth** quaternion `q_E←D`, such that `v_earth = R(q) · v_sensor` (verified in `FusionAhrsGetEarthAcceleration()` and empirically confirmed across all 22 v112+ logs).
- **Magnetometer Status**: The MMC5983MA driver, SET/RESET bridge-offset elimination, diagonal hard/soft-iron NVM calibration, PCB axis remap (`IMU +X = MAG -Y`, `+Y = +X`, `+Z = -Z`), and `$PMAG` logging are implemented, with `app_settings.mag_mode` defaulting to **`0` (disabled)**. In December 2026, magnetometer polling was decoupled from the 200 Hz per-sample loop to **25 Hz** (`MAG_POLL_DIVIDER = 2`) in the orientation thread with cached `orientation_get_latest_mag()` for `aggregator.c`, eliminating both the 200 Hz I2C overload and the cross-thread I2C race. `DropkickReader` in `tempo-core` now parses `$PMAG` into `magPackets`.
- **Logging Cadence**: `aggregator.c` emits paired `$PIMU` (latest single 200 Hz raw sample, unaveraged) and `$PIM2` (current quaternion) sentences at **20 Hz** (50 ms interval).

### Historical Firmware Bugs Resolved (December 2026 — present in historical v1.2–v1.7.1 logs)

1. **`recoveryTriggerPeriod` units mismatch (`orientation.c`)**: Previously cast `5.0f` seconds directly to `(unsigned int)5` samples (**25 ms** at 200 Hz instead of 5 s = `1000` samples), bypassing accelerometer rejection after 25 ms of sustained dynamic acceleration. Fixed via `roundf(recovery_trigger_period / sample_period)`.
2. **`gyroscopeRange` mismatch & `±500 °/s` saturation (`imu_icm42688.c` / `orientation.c`)**: Hardware previously ran at `±500 °/s` (clipping at `500.3 °/s` on 4 of 31 corpus logs) while Fusion was told `2000.0f` dps. Raised hardware default to `±2000 °/s` and synced `gyroscopeRange` dynamically via `imu_get_config()`.
3. **Missing gyroscope bias compensation**: `FusionBias` was bundled but never called, leaving 10–60 °/min yaw drift in `$PIM2`. Now wired in with ground-only adaptation and in-flight freeze.
4. **Magnetometer 200 Hz I2C overload & thread race**: Previously called blocking `mag_read_fusion()` on every 200 Hz IMU sample AND `mag_read()` concurrently from `aggregator.c`. Now polled at 25 Hz inside `orientation_thread_fn` and shared via `orientation_get_latest_mag()`.
5. **Misleading unit comments**: Fixed `acceleration_rejection` / `magnetic_rejection` comments from `m/s²` / `uT` to **degrees**.

---

## 4. Log Ingestion (`tempo-core`)

Primary source files (`tempo-core/src/analysis/`):
- `dropkick-reader.ts`
- `log-parser.ts`

`DropkickReader` produces two parallel inertial representations from each flight log:
- **Full-rate 20 Hz streams**: `im2Packets` (`$PIM2`) and `imuPackets` (`$PIMU`), correlated to UTC/log `timeOffset` via `$PTH` anchors.
- **GNSS-cadence resampled entries**: `logEntries` (`KMLDataV1[]`), where `accel_mps2` and `rot_rps` are averaged over each GNSS interval (1 Hz during climb/ground, 10 Hz during freefall/canopy).

`$PMAG` sentences are parsed into `magPackets` (20 Hz calibrated magnetic field in µT) when present.

---

## 5. Unified Analysis-Side Pipeline (Current — Implemented December 2026)

All analysis-side consumers (`FormationViewer`, `opening-anomalies`, `landing-flare`, and `tools/torso-orientation/validate.ts`) now share a single unified pose calibration engine in `tempo-core/src/analysis/torso-orientation.ts`, backed by an offline 20 Hz AHRS fallback in `tempo-core/src/analysis/offline-ahrs.ts` and exposed to the 3D Formation Viewer via `estimateFormationPose()` in `tempo-core/src/formation/orientation-estimator.ts`.

### Stage 1: AHRS Stream Resolution (`resolveAhrsStream` + `runOfflineAhrs`)
- **v112+ logs (`$PVER ≥ 112`)**: Uses the 200 Hz-integrated `$PIM2` stream directly (avoiding 20 Hz gyro aliasing during fast spins). Quaternion convention (`sensor-to-earth` vs. `earth-to-sensor`) is auto-verified against canopy gravity using a hemisphere-aligned quaternion mean (`averageQuaternions`) over the calibration window instead of a single sample.
- **Legacy v110 logs (`$PVER < 112`) or corrupted/missing `$PIM2`**: When `allowOfflineAhrs: true` is passed (enabled in `analysis-runner.ts`, `formation-loader.ts`, and `validate.ts`), automatically runs `runOfflineAhrs()` — a 20 Hz gravity-gated Mahony complementary filter with exact exponential-map quaternion integration, `[8.3, 11.3] m/s²` magnitude gating, and a 3 s (60-sample) recovery trigger — producing NED Sensor→Earth quaternions directly from `$PIMU`.

### Stage 2: Pocket-Agnostic Mounting Calibration (`twoPhasePocketTransform`)
- **Quiet Canopy Window (`z_T`)**: Slides a 5 s window over `[deploy+20s, landing-8s]` using 20 Hz `$PIMU` + GNSS track (`findCalibrationWindow`). Sets `z_T = normalize(-meanF_canopy)`.
- **Quiet Freefall Window (`x_T`)**: Slides an adaptive 2–4 s window over terminal freefall (`findFreefallWindow`) minimizing `|mean(|f|) - g| + std(|f|) + 4·gyroRms + 10·(1 - coherence)` with `coherence ≥ 0.85` and `7.0 ≤ mean(|f|) ≤ 12.5 m/s²`.
- **Two-Phase Orthogonalization**: Takes `x_raw = normalize(-meanF_freefall)`, validates `interAxisAngle_deg ∈ [45°, 125°]`, projects `x_raw ⊥ z_T`, and sets `y_T = z_T × x_T`. Works for **any** pocket orientation (eliminating the 15°–55° `IMU ±Z` azimuth errors seen on real jumps) and resolves sign automatically.
- **Fallback**: For hop-n-pops with insufficient freefall (or when `forwardSign` is explicitly supplied), falls back cleanly to classical `IMU ±Z` TRIAD (`mountMethod: 'triad-z-fallback'`).

### Stage 3: Wind-Aware Heading & Linear Gyro Yaw-Drift Fit (`fitCanopyWindAndYawDrift`)
- Samples steady canopy flight at 0.5 s cadence (`gyroRms ≤ 0.45 rad/s`, `|f| ≈ g`, `|roll| ≤ 22°`, `|pitch| ≤ 28°`, and `|Δtrack| ≤ 15°/s` to exclude turn boundaries).
- When conditioning passes (`≥ 16` samples, span `≥ 20 s`, heading resultant `R_hdg ≤ 0.85`), solves the exact 4×4 linear least squares for `(W_N, W_E, V_air·cos ψ_0, V_air·sin ψ_0)` across `v_ground(t) = W + V_air · u(yaw_E(t) + ψ_0 + ω_drift·(t - t_ref))`.
- When span `≥ 30 s` and `R_hdg ≤ 0.80`, optimizes linear yaw drift `ω_drift ∈ [-60, +60] °/min` with light quadratic regularization, accepting non-zero drift only when it meaningfully reduces velocity RMS (`≥ 5%` or `≥ 0.15 m/s`).
- Physical sanity gates: `7 ≤ V_air ≤ 25 m/s`, `W ≤ 20 m/s`, `RMS ≤ 3.0 m/s`.
- **Graceful Fallbacks**: If heading diversity is too narrow (e.g., straight-in canopy ride), prefers an into-the-wind **final-approach** anchor (`[landing-18s, landing-5s]`, minimal crab) and otherwise uses the primary quiet calibration window (`ω_drift = 0`).

### Stage 4: Unified Output & Fixed Formation Viewer Pipeline
- **NED Attitude (`torsoMatrixAt` / `torsoAttitudeAt`)**: `R(NED←T)(t) = Rz(ψ(t)) · R(E←IMU)(t) · R(T←IMU)ᵀ` with `ψ(t) = ψ_0 + ω_drift · clamp(t - t_ref, -300, 300)`.
- **Base Exit Frame Quaternions (`torsoQuatInBaseExitFrame` / `estimateFormationPose`)**: Directly computes the active **Body → Base Exit Frame** quaternion `q_BEF←T(t) = matToQuat(Rz(-jumpRunTrack_degT) · R(NED←T)(t))` without passing through gimbal-locked Euler angles, then SLERPs onto GNSS timestamps.
- **Legacy Entry Points Fixed**: Both `estimateOrientation()` (corrected `Sensor→Earth` conjugate + `[45°, 125°]` gate + active `Body→BEF` chain) and `interpolateQuaternionsHumanAssisted()` (fixed `q_delta_earth ⊗ Q_BELLY_DOWN` order so horizontal turns yaw cleanly instead of barrel-rolling) were also fixed; in `formation-loader.ts`, Manual mode applies per-jumper azimuth sliders as a world-up heading trim on top of the unified pose.

---

## 6. Historical Legacy Approaches (Replaced / Fixed)

Prior to unification, three disconnected approaches existed across `formation/orientation-estimator.ts` and `analysis/torso-orientation.ts`:

- **Legacy Approach A (Formation Auto `estimateOrientation`)**: Inverted the `$PIM2` quaternion convention (`Earth→Sensor` instead of Fusion's `Sensor→Earth`, causing 45°–69° errors vs. freefall `-accel`), used an unrealistic `< 63°` inter-axis rejection gate, failed on short freefalls (`deploy - exit < 35 s`), lacked a v110 gate, and failed on **10 of 22** modern (v112+) corpus logs.
- **Legacy Approach B (Formation Manual `interpolateQuaternionsHumanAssisted`)**: Never solved `q_D→B` and computed `Q_BELLY_DOWN ⊗ q_delta`, applying Earth-frame rotations in the standing mesh's local frame so flat horizontal freefall turns rendered as barrel rolls around the spine.
- **Legacy Approach C (Early Torso TRIAD `torso-orientation.ts`)**: Used the correct `sensor-to-earth` convention and 20 Hz `$PIMU`, passing 22/22 v112+ logs on tilt residual (`≤ 9.7°`), but relied on a hard-coded `IMU ±Z = chest normal` pocket assumption (15°–55° off on angled pockets, causing Roger/Chuck to show `±57°–67°` roll and `-31°` pitch in freefall), single-sample quaternion lookup, static yaw `ψ` (ignoring 10–60°/min gyro drift and wind crab), and rejected all v110 logs.

---

## 7. Empirical Corpus Benchmark (All 31 Flight Logs in `test-data/`)

### Before vs. After Unification

| Corpus Segment | Logs | Legacy Formation Auto | Legacy Torso TRIAD | **Unified Pipeline (Current)** |
|---|---|---|---|---|
| **v110 (`1.0.0`)** | 9 logs (`01`–`04`) | Unchecked / invalid | Refused (`< 112`) | **8/9 calibrated via `offline-pimu` + `two-phase`** (`tilt 0.7°–4.1°`, `ffPitch -68.9° to -86.3°`, 7/8 `wind-fit`). Only failure is `02/russ` (missing deployment event). |
| **v112 (`1.2.0`)** | 3 logs (`05`) | 1/3 pass | 3/3 pass (`tilt 0.0°–5.1°`) | **3/3 pass** (`two-phase`, all 3 `wind-fit`: Riley `8.6@188°`, Russ `8.6@199°`, Scott `9.4@168°`, `ffPitch -67.7° to -72.7°`). |
| **v114 (`1.4.0`)** | 9 logs (`06`–`12`) | 7/9 pass | 9/9 pass (`tilt 0.0°–7.6°`) | **9/9 pass** (`two-phase`, `tilt 0.2°–4.8°`, `ffPitch -63.4° to -85.1°`; 7 `wind-fit`, 2 `final-approach`; Jump 12 Riley & Scott_Z match at `4.7 m/s @ 194°/199°`). |
| **v115 (`1.5.0`)** | 10 logs (`13`–`18`) | 4/10 pass | 10/10 pass, but 6 logs showed `±57°–67°` roll leakage (`ffPitch -31° to -49°`) | **10/10 pass** (`two-phase`, `tilt 0.5°–4.2°`, `ffPitch -63.5° to -84.4°` — zero roll leakage; 8 `wind-fit`, 2 `final-approach`). |
| **Total** | **31 logs** | 12/22 v112+ (invalid on v110) | 22/31 (6 with pocket roll error) | **30/31 calibrated cleanly** (100% of logs with detected events; `tilt 0.2°–6.4°`, 25 `wind-fit`, 4 `final-approach`, 1 `single-window`). |

---

## 8. Remaining Roadmap (Next Phases)

1. **Field Validation of Firmware AHRS Updates & 9-DOF Magnetometer (`tempo-bt`)**:
   - Bench- and flight-test the updated firmware (`recoveryTriggerPeriod = 1000` samples, `±2000 °/s` gyro range, ground-adapted/flight-frozen `FusionBias`, and 25 Hz cached magnetometer polling) to measure post-fix yaw drift and dynamic tilt stability.
   - Run controlled field tests with calibrated 9-DOF magnetometer (`mag_mode = 2`) and validate `$PMAG` ingestion and heading lock in freefall/canopy (including magnetic disturbance rejection inside the jump aircraft).
2. **Enclosure / Mounting Ergonomics**: Explore wider enclosure base or chest-centered harness/jumpsuit mounting to further stabilize pocket geometry.
3. **Altitude-Varying Wind & Advanced Offline Smoothing**: Extend canopy wind modeling to handle altitude wind shear (e.g., upper vs. lower canopy layers) and optionally evaluate an offline forward-backward RTS smoother / EKF for full-jump bias and attitude estimation.
