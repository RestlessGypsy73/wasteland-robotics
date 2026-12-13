# ROS 2

Home for ROS 2 packages: navigation, SLAM, localization, and the robot description. Nothing here is a working package yet.

References, from the 2026-12-13 survey in [docs/references.md](../../docs/references.md):

- [linorobot/linorobot2](https://github.com/linorobot/linorobot2) wires Nav2, SLAM Toolbox, and `robot_localization` for 2WD, 4WD, and mecanum, and ships a Gazebo simulation. That repository targets ROS 2 Jazzy/Lyrical.
- [joshnewans/articubot_one](https://github.com/joshnewans/articubot_one) is a package-template reference (URDF, `ros2_control`, differential drive).

This fleet has not chosen a ROS 2 distro, a drive type per bot, or a description format beyond "URDF is what the references use." Those choices are **TODO**.

Motor and encoder loops run on the ESP32 under micro-ROS, not as a ROS 2 control loop on the Pi. See [`firmware/esp32-safety-guard`](../../firmware/esp32-safety-guard/README.md).
