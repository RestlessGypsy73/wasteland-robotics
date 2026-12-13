# ESP32 safety guard

Low-level motor firmware for the fleet. The split in [STANDARDS.md](../../STANDARDS.md) is:

- The Raspberry Pi does vision, voice, navigation, and high-level planning.
- The ESP32 runs motor and encoder loops and a **motor safety guard**.
- A **hardware e-stop** stops the bot if the Pi hangs. The guard has to be able to cut the motors without waiting for the Pi.

The motor and encoder loops follow the micro-ROS pattern in [hippo5329/linorobot2_hardware](https://github.com/hippo5329/linorobot2_hardware). That repository is a reference. This folder does not vendor it.

`stub_esp32_safety_guard.ino` is a **stub**. It has no pins, no watchdog, no e-stop input, and no motor output. Flashing it does not make a robot safe.

**TODO:**

- Which boards (ESP32, ESP32-S3, or something else) and which bots.
- Pin map for motor enable, e-stop, and encoders.
- Fail-safe state of the motor enable line.
- Watchdog timeout and what a Pi hang looks like on the wire.
- Current limits, supply voltage, and how the guard shares ground with the servo rail.
- Whether the first bring-up uses micro-ROS or a standalone loop.

Servo power is a separate regulated rail (5 V, 6 V, or 12 V) with bulk capacitance. It does not come from the Pi's 5 V pins. See the power section of the standards.
