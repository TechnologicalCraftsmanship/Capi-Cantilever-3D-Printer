# Calibration and Slicer Setup

Run these steps in order over USB in Pronterface (`115200` baud) after `M105` reports room temperatures ([`firmware/README.md`](../firmware/README.md)).

## 1. Endstops

Test before running `G28`:
1. Send `M119` with all switches released. Expected: `min_x:0 min_y:0 min_z:0`.
2. Hold each switch closed one by one and send `M119`. Expected: `1`.
3. If any switch reads inverted, add or remove `!` on its pin in `config.txt`, save, eject SD, and reset.

## 2. Axis directions and X offset

1. Jog each axis +10 mm:
   - `+X`: toolhead moves right (away from Z column)
   - `+Y`: nozzle moves toward back of bed
   - `+Z`: cantilever moves up
   - If reversed, toggle `!` on `dir_pin` in `config.txt` (or flip the 4-pin plug with power off).
2. Home one axis at a time (`G28 X`, `G28 Y`, `G28 Z`) ready to cut power if a switch misses.
3. **Set `alpha_min`:** After `G28 X`, jog X right until the nozzle aligns with the bed's left edge. Set `alpha_min` in `config.txt` to the negative of that distance (e.g. `-10` or `-50`) so `X = 0` is the bed edge.

## 3. Steps/mm

MKS SBase V1.3 DRV8825 drivers run at 1/32 microstepping:

```text
steps_per_mm = motor_steps * microsteps / mm_per_revolution
```

| Axis | Motor | Microsteps | Mechanics | Default `steps_per_mm` |
|---|---|---|---|---|
| X | 200 | 32 | 16T GT2 (32 mm/rev) | 200 (160 for 20T) |
| Y | 200 | 32 | 16T GT2 (32 mm/rev) | 200 (160 for 20T) |
| Z | 200 | 32 | T8 lead screw, 8 mm lead | 800 |

Verify by commanding a 50 mm or 100 mm move (`G91`, `G1 X50 F600`, `G90`), measuring actual travel, and updating:

```text
new_steps_per_mm = current_steps_per_mm * (requested_mm / measured_mm)
```

## 4. Motor currents

Defaults: X/Y `0.6 A`, Z `0.8 A`, Extruder `0.9 A`. Too low causes skipped steps; too high overheats motors (> 50 °C). Adjust live without editing `config.txt`:

```gcode
M907 X0.6 Y0.6 Z0.8 E0.9
M500
```

## 5. PID tuning

Run PID auto-tune to prevent temperature overshoot:

```gcode
M303 E0 S200 C8     ; hotend @ 200 C
M303 E1 S60 C8      ; bed @ 60 C
M500                ; save to config-override
```

Alternatively, paste the reported values into `config.txt` as `p_factor`, `i_factor`, `d_factor` (add `i_max 128` if overshoot persists).

## 6. Extruder steps/mm

1. Heat hotend to 200 °C.
2. Mark filament 120 mm above the extruder inlet.
3. Run `G91`, `G1 E100 F100`, `G90`.
4. Measure remaining length to mark (`extruded = 120 - remaining`).
5. Compute `new_steps = current_steps * 100 / extruded`, update `extruder.hotend.steps_per_mm`, and re-test until within 1 %.

## 7. Bed leveling

1. Heat bed to 60 °C and nozzle to 170 °C.
2. Home all axes (`G28`).
3. Move to each corner (`X20 Y20`, `X160 Y20`, `X160 Y160`, `X20 Y160` at `Z0.1`) and adjust knobs until a sheet of printer paper drags lightly under the nozzle.
4. Repeat one full pass around all four corners.

## 8. Slicer profile (Cura / OrcaSlicer)

| Setting | Starting value |
|---|---|
| Build volume | 180 × 180 × 180 mm |
| Nozzle | 0.4 mm |
| Filament diameter | **1.75 mm** (Cura Custom FFF defaults to 2.85 mm — change this) |
| G-code flavor | Smoothieware (or Marlin legacy with machine limits disabled) |
| Layer height | 0.2 mm (0.24 mm first layer) |
| Speed | 40–60 mm/s (20 mm/s first layer, 100–120 mm/s travel) |
| PLA temps | Nozzle 200 °C, Bed 60 °C |
| Retraction (Bowden) | 2.5–3.0 mm @ 25 mm/s |
| Part cooling | 0 % layer 1, 100 % from layer 2–3 |

### Start G-code (Cura)

```gcode
G21
G90
M82
M140 S{material_bed_temperature_layer_0}
M104 S{material_print_temperature_layer_0}
G28
G1 Z10 F300
M190 S{material_bed_temperature_layer_0}
M109 S{material_print_temperature_layer_0}
G92 E0
G1 E15 F200
G1 E13.5 F1800
G92 E0
G1 X0 Y0 F3000
```

### Start G-code (OrcaSlicer)

```gcode
G21
G90
M83
M140 S[bed_temperature_initial_layer_single]
M104 S[nozzle_temperature_initial_layer]
G28
G1 Z10 F300
M190 S[bed_temperature_initial_layer_single]
M109 S[nozzle_temperature_initial_layer]
G92 E0
G1 E15 F200
G1 E-1.5 F1800
G92 E0
G1 X0 Y0 F3000
```

### End G-code (Cura and OrcaSlicer)

```gcode
G91
G1 E-2 F1800
G1 Z10 F300
G90
G1 X0 Y170 F3000
M104 S0
M140 S0
M107
M84
```

## 9. Common print issues

- **Extruder clicking / mid-print jams:**
  - Verify the hotend heatsink fan runs at 100 % constantly.
  - Eliminate any PTFE gap: heat nozzle to 200 °C, loosen nozzle 3/4 turn, push a flat 90°-cut PTFE tube firmly down against the nozzle, lock the coupler, then re-tighten the nozzle hot.
  - Wet PLA pops during extrusion; dry the spool on the heated bed at 45–50 °C for 4–6 hours under a vented cardboard box.
- **Oval circles:** Tighten GT2 belts and pulley grub screws on the motor shaft flats.
