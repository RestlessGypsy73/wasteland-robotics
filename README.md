# Wasteland Robotics

Wasteland of Clunkers is an open hobby fleet of rugged, field-repairable, 3D-printed robots. The look is restrained industrial wasteland: exposed fasteners, HD-101 monitor cues, and early copper-top R2 styling.

Shared rules for every bot live in [STANDARDS.md](STANDARDS.md). Each bot below is **concept/in progress**. Dimensions, parts, and procedures that are still open are marked TODO.

## Fleet

| Bot | Role | Folder |
| --- | --- | --- |
| R2-D3 | Desk droid | [bots/r2-d3](bots/r2-d3/) |
| R2-D4 / Aegis | Mobile droid | [bots/r2-d4-aegis](bots/r2-d4-aegis/) |
| RoboFido | Quadruped | [bots/robofido](bots/robofido/) |
| Desk gimbal | Lightweight pan/tilt, sensor pods, and eyes | [bots/desk-gimbal](bots/desk-gimbal/) |
| Biped | Small walking biped | [bots/biped](bots/biped/) |

## Repository layout

```text
.
├── STANDARDS.md          shared mechanical, print, power, and safety rules
├── LICENSE               MIT for software, CERN-OHL-S-2.0 for hardware
├── mechanical/
│   ├── grid-plates/      20 mm M3 bolt-grid plates
│   ├── cad/
│   │   ├── STEP/         exchange solids (Git LFS)
│   │   ├── STL/          print meshes (Git LFS)
│   │   └── 3MF/          slicer projects (Git LFS)
│   └── coupons/          black PLA fit coupons
├── firmware/
│   └── esp32-safety-guard/   motor guard and hardware e-stop (stub)
├── software/
│   ├── pi/               high-level computer
│   ├── ros2/             Nav2 / SLAM packages
│   └── sim/              MuJoCo training, ONNX on the Pi
├── bots/                 one folder per machine
└── docs/
    └── references.md     public robot repos surveyed 2026-12-13
```

## License

This repository uses two licenses. The full texts are in [LICENSE](LICENSE).

- **Software** is under the **MIT License**. That covers `firmware/`, `software/`, and the documentation in this repository (README files, `STANDARDS.md`, and `docs/`).
- **Hardware designs** are under **CERN-OHL-S-2.0**, the CERN Open Hardware Licence Version 2 - Strongly Reciprocal. That covers `mechanical/` (CAD, STEP, STL, 3MF, grid plates, and fit-coupon geometry).

CERN-OHL-S-2.0 is strongly reciprocal. Someone who makes a product from these designs and conveys that product also shares the complete source of their changes under the same license. The source location is this repository:

<https://github.com/RestlessGypsy73/wasteland-robotics>

## Contributing

1. Read [STANDARDS.md](STANDARDS.md) before adding a part, a print, or a controller.
2. Print a black PLA fit coupon before a structural skeleton. Run the reinforcement review in the standards before freezing a structural part.
3. Leave unknown specs marked TODO. Guessed dimensions, prices, pin maps, and test results do not belong in this tree.
4. This repository is public. Add public design and code only.
5. Install [Git LFS](https://git-lfs.com) before committing `.step`, `.stl`, or `.3mf` files. Those extensions are assigned to LFS in `.gitattributes`.
6. Open a pull request against `main`. Say which bot the change is for.

The sketch in `firmware/esp32-safety-guard/` is a stub. It is a placeholder until a motor guard exists. Flashing it does not produce a safety stop.
