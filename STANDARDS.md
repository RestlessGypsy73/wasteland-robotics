# Wasteland Fleet Standards

Standing engineering playbook for the Wasteland Robotics fleet ("Wasteland of Clunkers"): R2-D3 (desk droid), R2-D4 / Aegis (mobile droid), RoboFido (quadruped), desk gimbals, and bipedal walkers.

Where a dimension, part, or procedure is not settled, it is marked **TODO**. Leave those gaps empty until a measured value exists.

## 1. Shared mechanical and actuator standard

- **20 mm modular bolt grid (LeKiwi pattern).** Every chassis deck, bulkhead, and accessory plate uses a 20 mm grid of M3 holes at 3.5 mm clearance. Sensors, battery packs, spotlights, antennas, and armor plates then move between bots without a new mount.
- **M3 heat-set inserts.** Holes for M3 heat-set inserts are 4.2 mm in diameter and 5.7 mm deep. Clearance holes on the bolt grid stay 3.5 mm. The insert pocket is a separate feature.
- **Primary bus servo family — Feetech STS3215 / STS3250.** Mobile droids, RoboFido, and walking bipeds use Feetech serial-bus servos. One family means daisy-chained wiring, one spare-parts stock, and built-in position and load telemetry for stall detection. OpenCat-style Puppet Mode (teach-by-hand) is part of that choice.
- **Micro servos for light desk loads.** 9 g SG90-class micro servos are for lightweight desk gimbals, sensor pods, and eyes. Keep the payload under 60–100 g and the continuous torque near 0.4–0.6 kg·cm. They take torque only. Axial loads are outside this use.
- **Unload every servo axis.** Printed thrust bushings, lazy-susan rings, or bearings sit under pan and base joints so the servo transmits torque and the joint carries the vertical dead weight.

## 2. Field-repairable printing

- **Look.** Restrained industrial wasteland: HD-101 monitor cues, early copper-top R2 styling, and exposed fasteners. The styling stays restrained.
- **Printer.** This workflow is written for a Bambu X2D.
- **Print order.** Roles, filament handling, and an example AMS loadout are in [Materials](#3-materials).
  1. Black PLA fit coupons first. Every new interface gets a coupon before a real part.
  2. Structural skeletons, frames, and roll cages in PA6-CF or PET-CF.
  3. Bolt-on armor plates, bezels, and enclosures in PETG or ASA.
  4. TPU 95A bumpers and foot soles at about 40% infill. Foot soles follow the Open Duck Mini pattern.
- **Support-free where the part allows.** Limbs and brackets are designed to print without support, following the SpotMicroESP32 pattern, so a broken part can be reprinted in the field.
- **Reinforcement review.** Every structural part (arms, legs, hands, body, base) gets a comparison of at least two reinforcement options before the design is frozen. The options are: embedded carbon rods, steel pins, or nuts inserted with a pause-at-layer; printed ribs or locally dense infill along the load path; dual-material interlocks; print orientation aligned with the load path.
- **Printed gearboxes.** When a joint needs more torque than the servo provides on its own, use the modular printed gearbox patterns from [Berkeley Humanoid Lite](https://github.com/HybridRobotics/berkeley-humanoid-lite).

## 3. Materials

| Role | Material | Notes |
| --- | --- | --- |
| Fit coupons | Black PLA | Always. Every new interface gets a PLA coupon before real parts. |
| Structure, frames, and roll cages | PA6-CF (or PET-CF) | Needs a hardened nozzle. Keep it sealed. If it has absorbed moisture (popping, fuzzy surfaces, or weak layers), dry at about 80 °C for about 8 h, or use the dryer's maximum temperature for longer. |
| Armor plates, bezels, and enclosures | PETG or ASA | Metallic bronze PETG for the main faces. Orange PETG for small accents only. Keep the accents understated. |
| Bumpers and foot soles | TPU 95A | About 40% infill. Feed it from the external spool. |
| M3 heat-set inserts | Heat-set insert | 4.2 mm hole, 5.7 mm deep. |

Example AMS loadout. TPU stays on the external spool.

| Slot | Load |
| --- | --- |
| 1 | Bronze PETG |
| 2 | Orange PETG |
| 3 | Black PA6-CF |
| 4 | Black PLA, for coupons |
| External spool | TPU |

## 4. Compute, safety, and power

- **The Pi plans. The ESP32 drives and guards.**
  - A Raspberry Pi 5 (a Pi 4 on desk units) handles vision, voice, Nav2 / SLAM (the [`linorobot2`](https://github.com/linorobot/linorobot2) layout), and high-level planning.
  - An ESP32 handles low-level motor and encoder loops, following the [`linorobot2_hardware`](https://github.com/hippo5329/linorobot2_hardware) micro-ROS pattern, and runs a dedicated motor safety guard. A hardware e-stop stops the bot if the Pi hangs.
- **Power.** Size the battery, BMS, fusing, wire gauge, and Pi cooling for the real load. Servos get their own regulated 5 V, 6 V, or 12 V rail, with 470–1000 µF of bulk capacitance and a shared ground. Servo power stays off the Pi's 5 V pins.

## 5. Sim-to-real

Walking and stair-climbing policies are trained in MuJoCo and deployed to the Pi as lightweight ONNX policies. Modeling references are Open Duck Mini, [`Open_Duck_Playground`](https://github.com/apirrone/Open_Duck_Playground), and [BAM](https://github.com/Rhoban/bam) servo modeling. [Stanford Pupper](https://github.com/stanfordroboticsclub/StanfordQuadruped) is the reference for a Pi 5 policy runtime.

**TODO:** training host, scene files, and the checks between simulation and the robot are not specified yet.

## 6. Reference repositories

These repositories were checked on 2026-12-13. Star counts, push dates, and notes from that check are in [docs/references.md](docs/references.md).

**Droids**

- [SIGRobotics-UIUC/LeKiwi](https://github.com/SIGRobotics-UIUC/LeKiwi)
- [linorobot/linorobot2](https://github.com/linorobot/linorobot2)
- [hippo5329/linorobot2_hardware](https://github.com/hippo5329/linorobot2_hardware)
- [joshnewans/articubot_one](https://github.com/joshnewans/articubot_one)

**Quadrupeds**

- [stanfordroboticsclub/StanfordQuadruped](https://github.com/stanfordroboticsclub/StanfordQuadruped)
- [michaelkubina/SpotMicroESP32](https://github.com/michaelkubina/SpotMicroESP32)
- [mike4192/spotMicro](https://github.com/mike4192/spotMicro)
- [PetoiCamp/OpenCatEsp32-Quadruped-Robot](https://github.com/PetoiCamp/OpenCatEsp32-Quadruped-Robot)

**Bipeds**

- [apirrone/Open_Duck_Mini](https://github.com/apirrone/Open_Duck_Mini), plus [Open_Duck_Mini_Runtime](https://github.com/apirrone/Open_Duck_Mini_Runtime) and [Open_Duck_Playground](https://github.com/apirrone/Open_Duck_Playground)
- [zeroth-robotics/zeroth-bot](https://github.com/zeroth-robotics/zeroth-bot)
- [HybridRobotics/berkeley-humanoid-lite](https://github.com/HybridRobotics/berkeley-humanoid-lite)
- [hshi74/toddlerbot](https://github.com/hshi74/toddlerbot)

## 7. Wheels

Interchangeable driven-wheel standard.

- **Hub.** Every driven wheel uses the 12 mm hex RC hub on a Pololu #2687 (35 mm) 6 mm-shaft adapter, held by the adapter's two M3 set screws.
- **Retention.** An M4 screw and washer go into the adapter's tapped M4 hole (7 mm deep). Printed rims and store-bought wheels share this interface.
- **Printed rims are the primary wheel.** The hex pocket is 12 mm across and 12 mm deep, at 0 mm offset, with the hub face flush to the rim face. The default is a 1.9 inch bead (48.26 mm seat) beadlock. Heavier bots use a 2.2 inch bead (55.88 mm) by changing `BEAD_D`. Store-bought tires mount on the printed rims.
- **Envelopes.** A 1.9 inch wheel is about 120 mm outside diameter and about 42–45 mm wide. A 2.2 inch wheel is about 128–146 mm outside diameter and about 40–58 mm wide. Leave at least 4 mm of clearance around the tire, both radially and axially.
- **Spares.** Keep one off-the-shelf 12 mm hex 1.9 inch wheel set as a backup. It bolts onto the same adapter.
