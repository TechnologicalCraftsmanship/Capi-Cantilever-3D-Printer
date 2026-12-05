# Capi — Cantilever 3D Printer

Open-source cantilever FDM 3D printer built with 2020/2040 aluminium extrusions, MGN9H linear rails on X, Y and Z, a T8 trapezoidal lead screw on Z, and a 180 × 180 mm 24 V heated bed. Controlled by an MKS SBase V1.3 running Smoothieware (`config.txt` on microSD — no compiling required).

![Capi Cantilever 3D Printer](images/capi-printer.jpg)

## Build order

1. Source parts from [`BOM.csv`](BOM.csv) (verify exact positions in [`CAD/SolidWorks`](CAD/SolidWorks)).
2. Print the STL parts in [`CAD/STL`](CAD/STL).
3. Assemble the frame and X/Y/Z axes: [`docs/assembly.md`](docs/assembly.md).
4. Wire the MKS SBase V1.3: [`docs/wiring.md`](docs/wiring.md).
5. Prepare the microSD card and load `config.txt`: [`firmware/README.md`](firmware/README.md).
6. Calibrate axes, PID, bed level, and slicer profile: [`docs/calibration.md`](docs/calibration.md).

## Specifications

| Parameter | Value |
|---|---|
| Kinematics | Cartesian, cantilever |
| Build volume | 180 × 180 × 180 mm |
| Heated bed | 180 × 180 mm, 24 V (~140 W), glass or magnetic PEI |
| Linear rails | 3 × MGN9H — X, Y, Z |
| Z drive | T8 trapezoidal lead screw (8 mm lead) + 5 × 8 mm aluminium coupler |
| Motors | 4 × NEMA 17 (X, Y, Z, Extruder) |
| Extrusions | 2040 Z (300 mm), 2040 Y (250 mm), 2020 X (300 mm), 2020 Z-Y coupler (150 mm) |
| Extruder & Hotend | Red aluminium Ender-3 MK8 Bowden extruder + Ender-3 hotend (0.4 mm nozzle, 1.75 mm PLA) |
| Control board | MKS SBase V1.3 (LPC1768, on-board DRV8825 @ 1/32) |
| Firmware | Smoothieware (`config.txt` on microSD) |
| Power supply | 24 V (150–200 W) |
| Host | Pronterface / OctoPrint over USB serial (115200 baud) |

## Repository layout

```text
CAD/
  STL/           Printable parts
  SolidWorks/    Parametric sources (.SLDPRT / .SLDASM)
docs/
  assembly.md    Frame and X/Y/Z axis assembly guide
  wiring.md      MKS SBase V1.3 pinout and power/fan wiring
  calibration.md Endstops, steps/mm, PID, bed leveling, slicer G-code
firmware/
  config.txt     Smoothieware config (180x180, T8 Z, X/Y/Z endstops)
  README.md      SD card formatting, flashing, and serial verification
images/
  capi-printer.jpg
  printer-render.png
  mks-sbase-v1.3-pinout.jpg
BOM.csv          Complete bill of materials with fastener counts
```

## Printed parts

All STL files are in [`CAD/STL`](CAD/STL). Recommended print settings: PETG or ABS, 0.2 mm layer height, 4 perimeters, 40 % infill. Reference assembly: [`CAD/SolidWorks/impressora 3d montagem solid.SLDASM`](CAD/SolidWorks/impressora%203d%20montagem%20solid.SLDASM).

| Subsystem | STL File(s) | Purpose |
|---|---|---|
| Frame | `20x20 L support.stl`, `20x20 90° L support.stl` | Reinforces 90° joint between Z 2040 column and 150 mm 2020 coupling beam |
| Frame | `feet 20x40.STL`, `pé perfil 20x40.STL` | Base feet for 2040 Y extrusion |
| Y axis | `support nema 17 y axis.STL` | Y stepper motor mount |
| Y axis | `pulley support y axis.STL` | Y belt idler mount (uses M4 15×5 shoulder screw) |
| Y axis / Bed | `support hotbed.STL`, `hotbed mount.STL` | Y carriage interface and heated bed mounting plate |
| Z axis | `support z nema 17.STL` | Z stepper motor mount at column base |
| Z axis | `support t8.STL` | Upper bearing/support for T8 lead screw |
| Z axis | `t8 nut support.STL`, `z mount v3.STL` | T8 nut mount and Z carriage / X arm bracket |
| X axis | `2gt x pulley.STL` | X belt idler mount (uses M4 15×5 shoulder screw) |
| X axis | `x axis carrier.STL` | X carriage plate on MGN9H block |
| Toolhead | `support hotend.STL`, `support hotend v2.STL` | Hotend mount and airduct/bracket |
| Toolhead | `hotend fan enclousure.STL` | Hotend heatsink fan shroud |
| Extruder | `support extruder.STL` | Bracket for red aluminium Ender-3 extruder |
| Endstops | `endstop bracket_v2.STL`, `endstop bracket.STL` | Mechanical limit switch mounts (X-, Y-, Z-) |

## Wiring summary

Full pinout and safety checks: [`docs/wiring.md`](docs/wiring.md).

| Component | Terminal | Pin |
|---|---|---|
| Heated bed (24 V) | `H-BED` | `2.5` |
| Bed thermistor (100k NTC) | `TH1` | `0.23` |
| Hotend heater (24 V) | `Heater1` | `2.7` |
| Hotend thermistor (100k NTC) | `TH2` | `0.24` |
| Part cooling fan (PWM) | `FAN` | `2.4` |
| Endstops (X / Y / Z min) | `X-` / `Y-` / `Z-` | `1.24` / `1.26` / `1.28` |
| Stepper motors | `X` / `Y` / `Z` / `E0` | On-board DRV8825 |

If using 12 V fans on a 24 V PSU, power them via an LM2596 buck converter set to 12.0 V. Do not drive 12 V fans from a 24 V PWM output at 50 %.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `M105` returns only `ok` | `config.txt` not loaded | Verify filename is not `config.txt.txt`; format SD as MBR + FAT32 (4 KB clusters) — see [`firmware/README.md`](firmware/README.md) |
| `T:inf` / `B:inf` / `-14` | Open thermistor or swapped plugs | Reseat `TH1` (bed) and `TH2` (hotend) |
| Endstop reads inverted | NO vs NC switch wiring | Test with `M119`; add or remove `!` on that pin in `config.txt` |
| Axis moves backwards | Motor polarity | Flip 4-pin plug (power off) or toggle `!` on `dir_pin` |
| Temperature overshoots | Uncalibrated PID | Run `M303 E0 S200 C8`, `M303 E1 S60 C8`, then `M500` |
| Extruder clicks / jams | Heat creep or PTFE gap | Keep heatsink fan at 100 %; hot-tighten nozzle against flat-cut PTFE ([`docs/calibration.md`](docs/calibration.md)) |
| Severe under-extrusion in Cura | Default 2.85 mm filament | Set filament diameter to 1.75 mm in machine settings |
| Oval circles | Loose belt or pulley grub screw | Tighten GT2 belts and pulley grub screws on shaft flats |
| Excessive stringing | Long Bowden PTFE retraction slack | Tune retraction/drying PLA; planned upgrade to Direct Drive |

## Next steps

- **Electronics enclosure:** Design a protective case for the MKS SBase V1.3 and 24 V PSU with active driver cooling.
- **Direct Drive upgrade:** Replace the Bowden setup to reduce retraction slack and eliminate excessive stringing.
- **X and Y belt tensioners:** Add screw-adjustable pulley tensioners on both axes for quick GT2 belt tuning.

## License

Creative Commons Attribution-ShareAlike 4.0 International — see [`LICENSE`](LICENSE).
