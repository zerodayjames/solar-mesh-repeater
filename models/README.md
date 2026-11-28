# WisBlock base-board mount

[Download RAK-1W-vZERO1.stl](RAK-1W-vZERO1.stl)

This asymmetric mount supports the RAK base board used in the build and fastens to the internal mesh attachment board. Download the STL above and import it in millimeters.

| Feature | Dimension |
|---|---|
| Base plate | 72 × 42 × 2.8 mm |
| Posts above plate | 18 mm |
| Overall size | 72 × 42 × 20.8 mm |
| Board post centers, relative to hole 1 | (0,0), (0,22), (53.52,23.89), (51.62,0) mm |
| Mesh attachment hole spacing | 64 × 34 mm, center to center |
| Mesh attachment hole diameter | 2.4 mm, nominal M2 clearance |
| Board-post pilot diameter | 2.15 mm |

Coordinates are independent X/Y projections, not diagonal distances. The posts support the base board, not the booster board. Check your physical board and screw fit before printing, including for a non-1 W variant using the same mounting approach. Printed hole sizes depend on printer calibration.

Print settings used for this mount: Bambu H2S, 0.4 mm nozzle, black ASA, 0.2 mm layers, four walls, 25% gyroid infill, no supports. These differ from the solar bracket's infill. This STL carries no settings: use your printer's appropriate profile, inspect orientation and plate contact, and review Prepare and Preview before printing. For the H2S workflow, retain supported probing-based nozzle-clumping detection and the associated prime tower and clearance requirements.

SHA-256 for the downloadable STL:

```text
40655c4ef177216a9f6f90eb83770a3f70bffb29fe8d4cc19a97343c0c8eafdc  RAK-1W-vZERO1.stl
```

The board photographs show why low-profile screw heads may matter beneath the booster; this build uses three M2 × 6 mm board screws because the fourth head interfered. Do not countersink the PCB to force a screw to fit.
