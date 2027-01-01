# Delta3030

![Delta 3030](media/delta3030.png)

This repository contains the design and firmware sources for the Delta 3030, a 300 mm delta 3D printer. It includes editable OpenSCAD models, printable STL parts, a Cura slicing profile, media, and customized Marlin firmware.

## Repository layout

| Path | Contents |
| --- | --- |
| [`openscad/`](openscad/) | Editable OpenSCAD sources for printer components |
| [`stl/`](stl/) | Ready-to-print STL exports |
| [`firmware/Marlin-1.1.8/`](firmware/Marlin-1.1.8/) | Main customized Marlin 1.1.8 firmware source |
| [`firmware/Marlin D1/`](firmware/Marlin%20D1/) | Older firmware snapshot retained for reference |
| [`cura_delta3030_abs.ini`](cura_delta3030_abs.ini) | Cura profile used for ABS printing |
| [`media/`](media/) | Printer photos and other project media |

## Printer design

The machine is configured as a delta printer with a 98 mm printable radius, approximately 220.93 mm height, and 222.5 mm diagonal rods in the primary Marlin configuration. See [`firmware/Marlin-1.1.8/Marlin/Configuration.h`](firmware/Marlin-1.1.8/Marlin/Configuration.h) for the complete geometry and motion settings.

The STL files can be used directly for printing. Open the matching `.scad` file before changing dimensions or creating a new export.

## Firmware

The maintained firmware source is [`firmware/Marlin-1.1.8/Marlin/`](firmware/Marlin-1.1.8/Marlin/). It contains Delta 3030-specific settings, including:

- Delta kinematics and custom machine name
- 80 steps/mm for XYZ and 86 steps/mm for extrusion
- 200 mm/s maximum XYZ feedrate
- Heated bed and hotend temperature sensors
- Delta auto calibration
- Piezo/Z-probe-related probe settings
- Calibrated delta height, radius, endstop offsets, and tower angle trims

Treat geometry and calibration values as machine-specific. Verify the board, pin assignments, probe behavior, temperatures, homing direction, and EEPROM calibration data before installing firmware on a printer.

### Building

Open `Marlin.ino` in the Arduino IDE or use the included Makefile from `firmware/Marlin-1.1.8/Marlin/`. Use a toolchain compatible with Marlin 1.1.8 and configure the target board and upload port for the controller in your printer.

The Makefile example for a RAMPS-based build uses:

```bash
cd firmware/Marlin-1.1.8/Marlin
make ARDUINO_VERSION=10609 \
  AVR_TOOLS_PATH=/path/to/arduino/hardware/tools/avr/bin/ \
  HARDWARE_MOTHERBOARD=43 \
  ARDUINO_INSTALL_DIR=/path/to/arduino
```

Adjust `HARDWARE_MOTHERBOARD`, the Arduino installation path, AVR tools path, and upload port for the installed controller. The legacy `Marlin D1` directory is an earlier snapshot and should not be mixed with files from `Marlin-1.1.8`.

## Slicing

The [`cura_delta3030_abs.ini`](cura_delta3030_abs.ini) profile is a starting point for ABS. Before printing:

1. Import or recreate the profile in the same Cura version it was exported from.
2. Confirm nozzle size, filament diameter, nozzle/bed temperatures, and retraction settings.
3. Verify the printer dimensions and delta configuration in Cura.
4. Use the manufacturer's material recommendations and perform a first-layer calibration.

## Calibration

The firmware enables delta auto calibration. Calibration values are already set in `Configuration.h`, but the exact values can vary between assemblies. Re-run auto calibration after changing the arms, effector, endstops, frame, or Z-probe.

A piezo sensor is used for probing on this printer. Probe timing and vibration delay are configured in `Configuration.h`; keep the printer mechanically stable and verify that the probe signal is reliable before enabling or changing the calibration process.

## Parts and models

The source and exported files cover the fan mount, LCD holder, cable and clamp mounts, carriage, effector, endstop, extruder, fan duct, motor mounts, piezo mount, PSU cover, rod end, spool parts, and other accessories.

OpenSCAD is not required to print the STL files. It is needed only to edit the source models or regenerate variants.

## Media

The printer photo used above is [`media/delta3030.png`](media/delta3030.png). Additional project images are available in [`media/`](media/).

