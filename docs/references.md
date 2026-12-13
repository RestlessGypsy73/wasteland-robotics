# Reference repositories

Public robot repositories surveyed on 2026-12-13 for the wheeled droid, the quadruped, and the walking bipeds. Star counts and last-push dates are the figures reported for those repositories that day. They are a snapshot. BOM prices below are what those projects stated. They are costs published by those projects, and they are not a bill of materials for this fleet.

The shorter list the fleet actually standardizes on is also in [STANDARDS.md](../STANDARDS.md).

## Droids and wheeled robots

- [SIGRobotics-UIUC/LeKiwi](https://github.com/SIGRobotics-UIUC/LeKiwi) — 1547 stars, pushed 2026-08-05. Pi 5, 3-wheel kiwi holonomic drive, Feetech ST/STS3215 bus servos (about $14–15 each in that BOM), SO-101 arm, LeRobot stack. That BOM is split into base structure $44.96, sensors and compute $98, 12 V base electronics $108.50, and SO-101 arm $199.78.
- [linorobot/linorobot2](https://github.com/linorobot/linorobot2) — 1108 stars, pushed 2026-12-12. ROS 2 (Jazzy/Lyrical), 2WD/4WD/mecanum, Nav2, SLAM Toolbox, and `robot_localization` wired up, plus Gazebo simulation.
- [linorobot/linorobot2_hardware](https://github.com/linorobot/linorobot2_hardware) — 194 stars, pushed 2026-12-08. micro-ROS motor and encoder firmware for ESP32, ESP32-S3, and Pico, with a `test_motors` utility.
- [hippo5329/linorobot2_hardware](https://github.com/hippo5329/linorobot2_hardware) — 47 stars, pushed 2026-12-12. Active ESP32/Pico fork of the repository above. This is the fork named in the fleet standards.
- [joshnewans/articubot_one](https://github.com/joshnewans/articubot_one) — 508 stars, pushed 2024-10-08. ROS 2 robot package template (URDF, `ros2_control`, differential drive).
- [ROBOTIS-GIT/turtlebot3](https://github.com/ROBOTIS-GIT/turtlebot3) — 2116 stars. Support reference. A last-push date was not recorded in the survey.
- [micro-ROS/micro_ros_arduino](https://github.com/micro-ROS/micro_ros_arduino) — 584 stars. Support reference. A last-push date was not recorded in the survey.

## Quadrupeds

- [mike4192/spotMicro](https://github.com/mike4192/spotMicro) — 2171 stars, pushed 2026-12-07. Pi 3B, PCA9685, 12× PDI-HV5523MG PWM servos, ROS 1 Kinetic, 8-phase crawl gait.
- [stanfordroboticsclub/StanfordQuadruped](https://github.com/stanfordroboticsclub/StanfordQuadruped) — 1838 stars, pushed 2024-10-24. Pupper v3: Pi 5, GIM4305 brushless actuators, a reinforcement-learning policy included, BOM about $1000.
- [PetoiCamp/OpenCat-Quadruped-Robot](https://github.com/PetoiCamp/OpenCat-Quadruped-Robot) — 5635 stars, pushed 2026-12-08. Legacy NyBoard repository.
- [PetoiCamp/OpenCatEsp32-Quadruped-Robot](https://github.com/PetoiCamp/OpenCatEsp32-Quadruped-Robot) — 581 stars, pushed 2026-12-06. Current ESP32 OpenCat repository.
- [michaelkubina/SpotMicroESP32](https://github.com/michaelkubina/SpotMicroESP32) — 439 stars, pushed 2024-11-25. Support-free printable SpotMicro remix, ESP32, MG996R/DS3218MG PWM servos.
- [adham-elarabawy/open-quadruped](https://github.com/adham-elarabawy/open-quadruped) — 530 stars, pushed 2024-08-23. 12-DOF Bézier gaits.
- [chvmp/champ](https://github.com/chvmp/champ) — 2348 stars, pushed 2024-07-04.
- [mangdangroboticsclub/mini-pupper-ros](https://github.com/mangdangroboticsclub/mini-pupper-ros) — 199 stars, pushed 2026-10-23. ROS 2 Humble.

## Bipeds and walking

- [apirrone/Open_Duck_Mini](https://github.com/apirrone/Open_Duck_Mini) — 4885 stars, pushed 2026-01-31. BDX-style mini duck, about 42 cm, BOM stated as "under $400", Feetech STS3215, Pi Zero 2W runtime. Print notes from that repo: PLA at 15% infill, TPU foot bottoms at 40%.
- [apirrone/Open_Duck_Playground](https://github.com/apirrone/Open_Duck_Playground) — 212 stars. Reinforcement-learning playground for Open Duck Mini. A last-push date was not recorded in the survey.
- [Rhoban/bam](https://github.com/Rhoban/bam) — 660 stars. Servo model used with Open Duck Mini. A last-push date was not recorded in the survey.
- [apirrone/Open_Duck_Mini_Runtime](https://github.com/apirrone/Open_Duck_Mini_Runtime) — 204 stars, pushed 2026-11-29. Runtime for Open Duck Mini.
- [pollen-robotics/microduck](https://github.com/pollen-robotics/microduck) — 14462 stars, pushed 2026-12-13. About 25 cm and 800 g, RK3566, 50 Hz policy loop, 15 servos, Dynamixel bus (XC330 references). Sold as a product. No printable files were found in the repo on the survey date.
- [pollen-robotics/microduck_rl](https://github.com/pollen-robotics/microduck_rl) — 3049 stars. Reinforcement learning for microduck. A last-push date was not recorded in the survey.
- [zeroth-robotics/zeroth-bot](https://github.com/zeroth-robotics/zeroth-bot) — 862 stars, pushed 2025-05-24. 3D-printed humanoid, BOM stated as starting at $350, Feetech servos, KOS and ksim reinforcement learning (public beta).
- [hshi74/toddlerbot](https://github.com/hshi74/toddlerbot) — 816 stars, pushed 2026-11-16. 3D-printed humanoid, Dynamixel (2XC430 and 2XM430 hip options), MuJoCo reinforcement learning, pip-installable. That repo does not state a cost.
- [HybridRobotics/berkeley-humanoid-lite](https://github.com/HybridRobotics/berkeley-humanoid-lite) — 2375 stars, pushed 2026-03-10. Printed gearboxes, cost stated as under $5,000.
- [poppy-project/poppy-humanoid](https://github.com/poppy-project/poppy-humanoid) — 1115 stars. 25 Dynamixel servos, cost stated as $8000–9000. A last-push date was not recorded in the survey.
