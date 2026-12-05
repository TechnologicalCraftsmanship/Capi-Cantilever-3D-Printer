# Wiring — MKS SBase V1.3

Pins below match [`firmware/config.txt`](../firmware/config.txt) and the board silkscreen (Smoothieware notation: `P2.7` is written `2.7`).

**Safety:** Unplug the 24 V PSU before touching any wire or terminal. The MKS SBase V1.3 uses low-side MOSFETs (switches negative), so all heater and fan terminals share a live `+24 V` rail when powered.

## Pinout layout

![MKS SBase V1.3 Pinout](../images/mks-sbase-v1.3-pinout.jpg)

## Pre-power checks (multimeter, power off)

- **Hotend cartridge resistance:** 24 V 40 W measures ~14–15 Ω cold. (~3–4 Ω indicates a 12 V cartridge — do not run at 24 V.)
- **Bed resistance:** 24 V 140 W measures ~4 Ω cold.
- **Polarity:** Verify `+24 V` and `GND` on `POWER`. Reversed polarity destroys the board.
- **Driver cooling:** Point a dedicated fan at the board; integrated DRV8825 drivers dissipate heat through the PCB.

## 1. Power

| Terminal | Connection | Notes |
|---|---|---|
| `POWER` + / − | 24 V PSU | Never reverse polarity |
| `5V` / `VCC` | Unconnected | Not used with 24 V PSU |
| USB | Host PC | Set USB/INT jumper to match power source |

## 2. Stepper motors (on-board DRV8825, 1/32 microstepping)

| Axis | Connector | Step | Dir | Enable | Default current |
|---|---|---|---|---|---|
| X | `X` (M2) | `2.0` | `0.5!` | `0.4` | 0.6 A |
| Y | `Y` (M3) | `2.1` | `0.11` | `0.10` | 0.6 A |
| Z | `Z` (M4) | `2.2` | `0.20!` | `0.19` | 0.8 A |
| E0 | `E0` (M1) | `2.3` | `0.22` | `0.21` | 0.9 A |

- Never plug or unplug motors while powered.
- To reverse an axis, flip the 4-pin plug (power off) or toggle `!` on its `dir_pin` in `config.txt`.

## 3. Thermistors (100k NTC `EPCOS100K`, non-polarized)

| Connector | Pin | Sensor |
|---|---|---|
| `TH1` | `0.23` | Heated bed |
| `TH2` | `0.24` | Hotend |
| `TH3` / `TH4` | `0.25` / `0.26` | Unused |

## 4. Heaters and fans (green screw terminals)

| Terminal | Pin | Load | Polarity |
|---|---|---|---|
| `H-BED` / `BED` | `2.5` | Heated bed (180 × 180 mm, 24 V) | None (unless bed has LED) |
| `Heater1` / `E0` | `2.7` | Hotend heater (24 V 40 W) | None |
| `Heater2` / `E1` | `2.6` | Optional controlled heatsink fan | Red `+`, Black `−` |
| `FAN` | `2.4` | Part cooling fan (PWM) | Red `+`, Black `−` |

Wire the hotend heatsink fan directly to 24 V PSU (or 12 V buck output) so it runs at 100 % whenever powered on.

## 5. Endstops

| Connector | Pin | Axis | `config.txt` |
|---|---|---|---|
| `X-` | `1.24` | X min | `alpha_min_endstop 1.24^!` |
| `Y-` | `1.26` | Y min | `beta_min_endstop 1.26^!` |
| `Z-` | `1.28` | Z min | `gamma_min_endstop 1.28^!` |
| `X+` / `Y+` / `Z+` | `1.25` / `1.27` / `1.29` | Unused | `nc` |

- Wire 2-pin mechanical switches to **`S` (Signal)** and **`GND` (`−`)** only. Never wire a switch across `+V` and `GND`.
- Set jumper `J4` to `3V3`.
- Test with `M119` before homing: released = `0`, pressed = `1`. Toggle `!` on the pin if inverted.

## 6. 12 V fans on a 24 V PSU

Do not run a 12 V fan on a 24 V PWM output at 50 %; 24 V pulses destroy the fan driver IC. Use an LM2596 buck converter:

```text
  24V PSU (+) ---> LM2596 IN+ | OUT+ (+12V) ---> Heatsink Fan (+) & Part Fan (+)
  24V PSU (-) ---> LM2596 IN- | OUT- (GND)  ---> Heatsink Fan (-)
                                                 Part Fan (-) ---> MKS FAN (-) [Pin 2.4]
```

1. Connect buck `IN+` / `IN−` to the 24 V PSU.
2. Adjust the potentiometer while measuring with a multimeter until `OUT` = **12.0 V** before connecting any fan.
3. Common ground allows normal 0–100 % PWM control on the part cooling fan at 12 V.

## 7. Host serial

- Baud rate: `115200`
- Host software: Pronterface or OctoPrint. (Cura's USB plugin is unreliable with Smoothieware; slice to `.gcode` and print via Pronterface or `play /sd/file.gcode`.)

Next: [`firmware/README.md`](../firmware/README.md).
