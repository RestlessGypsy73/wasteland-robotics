# Biped

**Status:** concept/in progress

**Purpose:** Small walking biped. Actuators are Feetech STS3215 / STS3250 serial-bus servos. Walking and stair-climbing policies are trained in MuJoCo and deployed to the Pi as lightweight ONNX. When a joint needs more torque than the servo alone, the reference is the modular printed gearbox in Berkeley Humanoid Lite. Foot soles are TPU 95A. The ESP32 motor guard and a hardware e-stop are required once the robot can move.

Height, joint count, and which reference morphology this bot follows (Open Duck Mini, toddlerbot, or another) are **TODO**. See [STANDARDS.md](../../STANDARDS.md) and [`software/sim`](../../software/sim/README.md).

## Parts list

| Part | Qty | Specification | Notes |
| --- | --- | --- | --- |
| TODO | TODO | TODO | Not selected. Add one row per part once it is chosen. |
