# Assembly Guide

Reference assembly for part placement: [`CAD/SolidWorks/impressora 3d montagem solid.SLDASM`](../CAD/SolidWorks/impressora%203d%20montagem%20solid.SLDASM).

## Hardware & components required

| Component | Qty | Placement / Notes |
|---|---|---|
| 2040 V-Slot extrusion (300 mm) | 1 | Vertical Z column |
| 2040 V-Slot extrusion (250 mm) | 1 | Horizontal Y base |
| 2020 V-Slot extrusion (300 mm) | 1 | X cantilever arm |
| 2020 V-Slot extrusion (150 mm) | 1 | Z-to-Y coupling beam |
| Internal V-Slot L-corner brackets (2020) | 4 | 2 between Z and 150 mm beam (1 per side) + 2 between 150 mm beam and Y (1 per side) |
| M3 screws | 50 | MGN9H rails, printed mounts, stepper motors, brackets |
| M4 screws | 10 | Structural brackets, L support, frame mounts |
| M5 screws | 2 | Structural frame fasteners |
| M4 15×5 shoulder screws (15 mm straight shaft) | 2 | Idler pulley axles on X (`2gt x pulley.STL`) and Y (`pulley support y axis.STL`) |
| M3 V-Slot T-nuts | 30 | Rails and printed brackets on extrusions |
| M4 V-Slot T-nuts | 10 | Frame brackets and L reinforcement on extrusions |
| GT2 pulleys (NEMA 17, 5 mm bore) | 5 | Drive and idler pulleys for X and Y |
| 5 × 8 mm aluminium shaft coupler | 1 | Couples Z NEMA 17 shaft to T8 trapezoidal lead screw |
| Red aluminium Ender-3 extruder + PTFE tube | 1 set | MK8 Bowden kit mounted via `support extruder.STL` |
| Endstops (mechanical) | 3 | `X-`, `Y-`, `Z-` mounted with `endstop bracket_v2.STL` |

## Tools required

- Hex keys: M2, M2.5, M3, M4, M5
- Small Phillips and flathead screwdrivers (board screw terminals)
- Carpenter's square (90° reference)
- Wire strippers, flush cutters, zip ties
- Multimeter (PSU voltage, buck converter, heater resistance)
- Calipers or ruler

## 1. Print the parts

Slice all files in [`CAD/STL`](../CAD/STL) with:
- Material: PETG or ABS (PLA softens near hotend/motors)
- Layer height: 0.2 mm
- Perimeters: 4
- Infill: 40 %

Test-fit screws before mounting parts onto the aluminium extrusions.

## 2. Frame assembly (Y, Z, and 150 mm coupling beam)

1. Mount the printed feet (`feet 20x40.STL` / `pé perfil 20x40.STL`) onto the **250 mm 2040 Y base** using M4 screws and M4 V-Slot T-nuts.
2. Join the **300 mm 2040 Z column** to one end of the **150 mm 2020 coupling beam** using **2 × internal 2020 V-Slot L-corner brackets** (one on each side inside the V-slot channel).
3. Bolt **`20x20 L support.stl`** / **`20x20 90° L support.stl`** into the 90° corner between the **2040 Z column** and the **150 mm 2020 coupling beam** using M4 screws and M4 T-nuts for extra cantilever rigidity.
4. Join the opposite end of the **150 mm 2020 coupling beam** to the **250 mm 2040 Y base** using the remaining **2 × internal 2020 V-Slot L-corner brackets** (one on each side).
5. Check 90° squareness on all axes with a carpenter's square before tightening the corner brackets fully.

## 3. Y axis assembly

1. Center the **Y MGN9H linear rail** on top of the 250 mm 2040 Y extrusion and fasten it with M3 screws and M3 V-Slot T-nuts, tightening from the center outward. Slide the carriage by hand to verify smooth travel with no binding. Do not slide the block off the rail (bearing balls will fall out).
2. Mount the Y NEMA 17 stepper motor using **`support nema 17 y axis.STL`** at one end of the 2040 Y extrusion, with a GT2 pulley on the motor shaft.
3. Mount **`pulley support y axis.STL`** at the opposite end of the Y extrusion and install the idler pulley using one **M4 15×5 shoulder screw** (15 mm straight shaft).
4. Bolt **`support hotbed.STL`** and **`hotbed mount.STL`** onto the Y MGN9H carriage block using M3 screws.
5. Route the 6 mm GT2 belt around the Y motor pulley and idler, fasten both ends under the bed carriage, and tension until taut.

## 4. Z axis assembly

1. Mount the **Z MGN9H linear rail** along the front face of the 300 mm 2040 Z column using M3 screws and M3 V-Slot T-nuts, tightening from the center outward.
2. Mount the Z NEMA 17 stepper motor at the base of the Z column using **`support z nema 17.STL`**.
3. Attach the **5 × 8 mm aluminium shaft coupler** onto the Z motor shaft.
4. Bolt **`z mount v3.STL`** onto the Z MGN9H carriage block (M3 screws), and attach **`t8 nut support.STL`** with the **T8 brass nut** installed.
5. Insert the **T8 trapezoidal lead screw** down through the T8 nut and into the top of the 5 × 8 mm coupler (leaving ~1 mm clearance above the motor shaft). Tighten the coupler grub screws onto the motor shaft flat.
6. Mount **`support t8.STL`** at the top of the 2040 Z column to support the upper end of the T8 lead screw.

## 5. X axis cantilever assembly

1. Bolt the **300 mm 2020 X cantilever arm** horizontally onto **`z mount v3.STL`**. Check with a square that the X arm sits at 90° to the Z column.
2. Mount the **X MGN9H linear rail** onto the 300 mm 2020 X extrusion using M3 screws and M3 V-Slot T-nuts.
3. Install the X NEMA 17 motor on the Z-column side of the X arm (keeps weight close to the vertical column) with a GT2 pulley on the shaft.
4. Install **`2gt x pulley.STL`** at the free end of the X arm with the idler pulley mounted on the second **M4 15×5 shoulder screw**.
5. Bolt **`x axis carrier.STL`** onto the X MGN9H carriage block.
6. Route and tension the 6 mm GT2 belt around the X drive pulley and idler, anchoring both ends to the X carriage.

## 6. Toolhead, extruder, and bed

1. Mount **`support hotend.STL`** / **`support hotend v2.STL`** onto `x axis carrier.STL`.
2. Install the **Ender-3 hotend**, **`hotend fan enclousure.STL`**, and the part cooling fan.
3. Mount the **red aluminium Ender-3 extruder** using **`support extruder.STL`** and connect the **PTFE Bowden tube**. Cut the hotend side of the PTFE tube perfectly flat at 90° and seat it firmly against the nozzle to prevent jams.
4. Install the 4 leveling springs/screws and the 180 × 180 mm 24 V heated bed onto `hotbed mount.STL`. Compress springs to ~50 % travel and place the build surface on top.

## 7. Endstops and pre-wiring check

1. Mount the three mechanical endstops (`X-`, `Y-`, `Z-`) using **`endstop bracket_v2.STL`** (or `endstop bracket.STL`).
2. Measure how far left of the bed edge the nozzle stops when `X-` triggers, and enter that negative distance as `alpha_min` in `firmware/config.txt`.
3. Verify by hand before wiring:
   - Frame corners are square and tight.
   - X, Y, and Z carriages travel smoothly end-to-end without binding.
   - GT2 belts are taut and all pulley grub screws sit tightly on motor shaft flats.
   - No cables can be pinched by moving rails or the heated bed.

Next: [`docs/wiring.md`](wiring.md).
