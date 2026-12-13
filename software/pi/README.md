# Pi

High-level computer for the fleet, as set in [STANDARDS.md](../../STANDARDS.md).

- Mobile, quadruped, and biped machines use a Raspberry Pi 5.
- Desk units use a Raspberry Pi 4.
- The Pi runs vision, voice, Nav2 / SLAM (the [linorobot2](https://github.com/linorobot/linorobot2) layout is the reference), and high-level planning.
- Walking and stair policies trained in MuJoCo arrive here as lightweight ONNX policies. Training lives in [`software/sim`](../sim/README.md).

Motor loops and the safety guard stay on the ESP32. See [`firmware/esp32-safety-guard`](../../firmware/esp32-safety-guard/README.md). Servo power is a separate regulated 5 V, 6 V, or 12 V rail. The Pi's 5 V pins are not a servo supply. Size Pi cooling for the real load.

**TODO:** operating-system image, installed packages, node layout, camera and microphone parts, and which ONNX runtime this tree will use. No application code is in this folder yet.
