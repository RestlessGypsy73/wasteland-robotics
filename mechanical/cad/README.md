# CAD

Design files for the fleet. Three exports of the same part, tracked with Git LFS (see `.gitattributes` at the repository root):

| Folder | Format | Role |
| --- | --- | --- |
| [STEP](STEP/README.md) | `.step` | Exchange solid. This is the file to edit from. |
| [STL](STL/README.md) | `.stl` | Print mesh generated from the STEP. |
| [3MF](3MF/README.md) | `.3mf` | Slicer project for that mesh. |

Conventions:

- Units are millimeters.
- One stem per part, repeated in all three folders: `<bot>/<stem>.step`, `<bot>/<stem>.stl`, `<bot>/<stem>.3mf`.
- `<bot>` matches a directory under [`bots/`](../../bots): `r2-d3`, `r2-d4-aegis`, `robofido`, `desk-gimbal`, or `biped`. Shared plates use `grid`.
- A revision suffix is **TODO**. Until one exists, replace the file in place and describe the change in the pull request.
- Decks, bulkheads, and accessory plates follow the 20 mm M3 grid (3.5 mm clearance) in [STANDARDS.md](../../STANDARDS.md). M3 heat-set pockets are 4.2 mm in diameter and 5.7 mm deep.
- Structural parts (arms, legs, hands, body, base) need the reinforcement review in the standards before the design is frozen. Record the chosen reinforcement and the load-path print orientation in the pull request. A home for those notes inside the CAD tree is **TODO**.
- File a black PLA fit coupon (see [`mechanical/coupons`](../coupons/README.md)) before the structural print. Structural material, armor, and TPU bumpers follow the print order in the standards.

These design files are hardware source under CERN-OHL-S-2.0. See [LICENSE](../../LICENSE).

No CAD files are in the repository yet.
