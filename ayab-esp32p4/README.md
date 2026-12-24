# AYAB-ESP32-P4

Controller board for Brother knitting machines, built around a [Waveshare ESP32-P4-WIFI6-DB](https://docs.waveshare.com/ESP32-P4-WIFI6-DB) module on sockets. It is derived from [AYAB-ESP32](../ayab-esp32) rev C and has the same size, mounting holes and machine connectors.

**Status: P4 rev A, not built or tested yet. There is no firmware for it yet.**

## What to buy

| Part | Note |
| --- | --- |
| ESP32-P4-WIFI6-DB-**UM** (SKU 35806) | "U": socket for an external antenna, "M": pins already soldered |
| Waveshare 8.8-DSI-TOUCH-A | optional display |

The USB-C connector of the module points to the right. The first tall part in line with it, the coil L601 (8 mm high), is 32 mm away. The capacitors in between are at most 8.1 mm high, below the plug. Use only a "U" version: there is ground copper under the radio end, so a module with a PCB antenna would have poor reception. Display, touch, USB and antenna connect to the module, not to this board.

## Parts lists

All SMD parts are placed by JLCPCB, all through-hole parts are soldered by hand.

- `assembly/jlcpcb-bom.csv`: SMD parts, all from the JLCPCB in-stock library
- `assembly/mouser-bom.csv`: connectors and module sockets. Only the connector set of your machine is needed. The Hirose HNC2 connectors (J403, J404, J405, J408) are for KH910/950 only and are being discontinued by the manufacturer.

J602 and J604 (power connectors of the machine) are in neither list, the project has no part number for them.

## Ordering at JLCPCB

Upload these files from `assembly/`:

- `jlcpcb-gerbers.zip`: Gerber and drill files (not in git, has to be exported from the board)
- `jlcpcb-bom.csv`: parts list
- `jlcpcb-cpl.csv`: placement file, with the rotations adjusted for JLCPCB

Settings: 4 layers, 1.6 mm, assembly on the top side, "Confirm Parts Placement" switched on.

Compare the placement preview with `placement-check.png`. A part that is turned by 180 degrees still fits on its pads, so look at these first:

- C606, C607, C609, C612: the + side. A capacitor with the wrong polarity can burst.
- Q603: pin 1. There are two orientations in JLCPCB's library for this package.
- D601 and the other diodes and LEDs: + terminal or cathode
- J803: the opening has to face the edge of the board
- J701, J702, J806, L601: the pins have to be on the pads

## Differences from AYAB-ESP32 rev C

- Module instead of the ESP32-S3. The USB port, the 3.3V regulator, the reset and boot buttons, the UART, SPI and spare pin headers are gone, the module brings its own or does not need them.
- 3.3V comes from the module.
- Rectangular outline: the antenna notch of the ESP32-S3 is gone.
- 5V supply set to 5.08V (R608 4k7, R606 1k5), because the display needs 4.75V to 5.30V. An ideal diode (Q602, Q603) replaces the Schottky diode, so the drop is much smaller. It keeps the USB power of the module out of the 12V supply.
- Wider 12V track to the 5V regulator (was 0.25 mm).
- SMD instead of through-hole: the 220uF capacitors, the headers J701, J702 and J806 (now vertical) and the user button (now pressed from above). J702 sits next to the user button.
- Filter capacitors C705 and C706 of the analog sensors sit next to the module.

## Pin map

| Signal | GPIO | Note |
| --- | --- | --- |
| Encoder A / B / belt phase | 33 / 32 / 27 | through the level shifter |
| Left sensor | 23 | analog, 0.6 x sensor voltage |
| Right sensor | 22 | analog, 0.6 x sensor voltage, all machines except KH910/950 |
| KH910/950 right sensor, knit | 21 | digital, active low |
| KH910/950 right sensor, lace | 20 | digital, active high |
| Solenoid expander MCP23017 SDA / SCL | 3 / 2 | |
| User I2C SDA / SCL (J803) | 5 / 4 | |
| Buzzer | 26 | |
| LED red / green / yellow | 31 / 30 / 29 | active low |
| User button | 28 | active low |

Not used on purpose: GPIO7/8 (I2C bus of the display, touch and audio), GPIO24/25 (USB debug port), GPIO46-48 (IO bank on a programmable supply).

## Check before ordering

- Current of module and display together at 5V, and the 5V rail under that load (XL1509: 2A).
- Pin order of J411-J413 and J602 on a real machine.
- Solenoid current against the input rectifier.
- Fit of the module on its sockets, with a USB cable plugged in.
