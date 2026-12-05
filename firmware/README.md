# Firmware — Smoothieware (MKS SBase V1.3)

The MKS SBase V1.3 (LPC1768) runs [Smoothieware](https://smoothieware.org/) configured by a single plain-text file (`config.txt`) on a microSD card. No compiling is needed.

| File | Purpose |
|---|---|
| `config.txt` | Printer configuration. Copy to the root of the microSD card. |
| `FIRMWARE.CUR` | Created by the board automatically after `firmware.bin` flashes. |

## 1. Format the microSD card

Required format for the LPC1768 bootloader:
- Partition table: **MBR** (not GPT)
- Filesystem: **FAT32**
- Allocation unit: **4096 bytes (4 KB)**
- Size: <= 32 GB (a 2 GB partition is most reliable)

If the board ignores the card, format it via Windows `cmd` as Administrator (replace `X` with your SD card number from `list disk`; verify carefully before running `clean`):

```text
diskpart
list disk
select disk X
clean
convert mbr
create partition primary size=2048
format fs=fat32 unit=4096 quick
assign
exit
```

## 2. Copy `config.txt`

1. Copy [`config.txt`](config.txt) to the root of the microSD card.
2. Confirm the filename is `config.txt` and not `config.txt.txt`.
3. Always use Safely Remove / Eject in Windows before unplugging or resetting the board to avoid FAT dirty-bit corruption.

## 3. Flash Smoothieware (blank or Marlin boards only)

If the board already runs Smoothieware, skip this step.

1. Download `firmware.bin` (LPC1768 3D-printer build, not `-cnc`) from [Smoothieware FirmwareBin](https://github.com/Smoothieware/Smoothieware/tree/edge/FirmwareBin) or [makerbase-mks/MKS-SBASE](https://github.com/makerbase-mks/MKS-SBASE). Use **Download raw file** (~400 KB binary, not an HTML page).
2. Place `firmware.bin` in the root of the microSD card alongside `config.txt`.
3. Insert the card and power on. LEDs blink for ~10 s and `firmware.bin` is renamed to `FIRMWARE.CUR`.

## 4. Verify over serial

1. Power off, insert the SD card, power on.
2. Connect in Pronterface at `115200` baud.
3. Send `M105`. Expected response:

```text
ok T:21.4 /0.0 B:20.8 /0.0
```

- `T:` (hotend) and `B:` (bed) near room temperature: config loaded properly.
- Only `ok`: `config.txt` was not read (check filename, MBR/FAT32 format, or try another card).
- `T:inf` / `B:inf` / `-14` / `0`: thermistor disconnected or `TH1`/`TH2` swapped.

Enable **Monitor printer** in Pronterface to view live temperature graphs.

## 5. Console commands

| Command | Action |
|---|---|
| `M105` | Read temperatures |
| `M119` | Read endstop states (`0` open, `1` triggered) |
| `M114` | Read current position |
| `M115` | Read firmware version |
| `M503` | Print saved settings |
| `M500` | Save tuned settings to `config-override` |
| `ls /sd` | List SD card files |
| `cat /sd/config.txt` | Print `config.txt` from SD over serial |
| `play /sd/file.gcode` | Print file directly from SD card |
| `reset` | Reboot board |

Next: [`docs/calibration.md`](../docs/calibration.md).
