# Tensbot — Embodied Intelligence for Industrial Line Automation

We build and validate closed-loop robotic workcells that unite **multi-view RGB-D perception**, **1:1 physics simulation**, **deterministic PLC synchronization**, and **cross-robot transfer verification** on fully offline edge compute.

## Explore Our Public Engineering Evidence

| Reviewer Path | Repository | What You Can Inspect / Run |
|---|---|---|
| **1. Watch the Physical Robot** | [`tensbot/tensbot-cell-verification`](https://github.com/tensbot/tensbot-cell-verification) | Sanitized `4×` continuous physical benchtop recording (`187.40 s` real-time), SHA-256 verifier, consecutive logged runs, and a real safe-abort failure case study |
| **2. Explore the 3D Simulation** | [`tensbot/tensbot-sim-platform`](https://github.com/tensbot/tensbot-sim-platform) | Interactive 1:1 MuJoCo 4.1 + MuJoCo Studio Web 3D digital twin (`67/67` kinematic reachability tasks, collision-mask negative test, wrist-camera rendering) |
| **3. Reproduce Engineering Failures** | [`tensbot/tensbot-transfer-bench`](https://github.com/tensbot/tensbot-transfer-bench) | Fully offline cross-robot transfer & failure-injection suite: pure-NumPy 6-DOF IK, physical-invariant calibration (Hypothesis), CRC-16 abstract PLC interlocks, synthetic RGB-D IBVS, and `T0–T3` fault regressions |

---

## Verified Engineering Baselines

We strictly separate metrics between our **Generation-1 physical hardware baseline** and **Generation-2 simulation migration**:

| Metric | Verified Result | Hardware / Evidence Scope |
|---|---|---|
| Consecutive offline physical runs | `184.53 s` & `186.95 s` (`3` stages, `5` PLC handshakes each, `0` interventions) | Generation-1 6-DOF arm (sealed offline baseline logs) |
| Vertical extraction lateral drift | `0.123–0.234 mm` (controller FK estimate) | Generation-1 6-DOF arm (2 consecutive runs) |
| Closed-loop leveling residual | `0.000°–0.264°` (`< 0.3°`, encoder feedback) | Generation-1 6-DOF arm (pre-release / pre-insertion) |
| MuJoCo 4.1 station-level kinematics | `67/67 PASS` (max residual `0.799 mm`, axis `0.086°`, min margin `11.38°`) | Generation-2 6-DOF arm (`tensbot-sim-platform`, offline sim) |
| Offline transfer & fault-injection suite | `100% PASS` (kinematics, Hypothesis invariants, Modbus CRC/PLC, RGB-D IBVS, `T0–T3`) | Hardware-independent (`tensbot-transfer-bench`) |

---

## Active Research Challenge

**Autonomous Cross-Robot Transfer of Long-Horizon Industrial Manipulation:** Transferring a validated multi-stage industrial workflow across heterogeneous 6-DOF arms—without manually rebuilding hand-eye calibration, gripper continuity, contact clearance, perception gates, and PLC failure recovery—remains our hardest multi-day engineering bottleneck.

- **Website:** https://tensbot.dev
- **Engineering Inquiries:** `engineering@tensbot.dev`
- **Security & Integrity:** `security@tensbot.dev`
