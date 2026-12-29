# AYAB-ESP32-P4

Controller board for Brother knitting machines, built around a [Waveshare ESP32-P4-WIFI6-DB](https://docs.waveshare.com/ESP32-P4-WIFI6-DB) module on sockets. It is derived from [AYAB-ESP32](../ayab-esp32) rev C and has the same size, mounting holes and machine connectors.

**Status: P4 rev A, not built or tested yet.** The firmware is in the branch [ayab-esp32p4](https://github.com/anlumo/ayab-firmware/tree/ayab-esp32p4) of a fork of ayab-firmware, not tested on hardware yet either.

More documents: [circuit and connector pins](../docs/circuit.md), [first start of a new board](../docs/first-start.md), [production files](../docs/production-files.md), [Luckfox Lyra instead of the ESP32-P4](../docs/lyra.md).

## What to buy

| Part | Note |
| --- | --- |
| ESP32-P4-WIFI6-DB-**UM** (SKU 35806) | "U": socket for an external antenna, "M": pins already soldered. The board also takes a [Luckfox Lyra](../docs/lyra.md), but there is no firmware for it. |
| Waveshare 8.8-DSI-TOUCH-A | optional display. Its DSI cable goes to the module, its power cable to J206, see [Display power](../docs/circuit.md#display-power-j206). |
| USB-C charger with USB PD, 9V 3A (30W or more), and a USB-C cable | power supply, see [Power](#power) |

The USB-C connector of the module points to the right. The first tall part in line with it, the coil L601 (8 mm high), is 32 mm away. The capacitors in between are at most 8.1 mm high, below the plug. Use only a "U" version: there is ground copper under the radio end, so a module with a PCB antenna would have poor reception. The DSI cable of the display (picture and touch), USB and antenna connect to the module. Only the power of the display comes from this board.

## Parts lists

All SMD parts are placed by JLCPCB, all through-hole parts are soldered by hand.

- `assembly/jlcpcb-bom.csv`: SMD parts, all from the JLCPCB in-stock library
- `assembly/mouser-bom.csv`: connectors and module sockets. Only the connector set of your machine is needed. The Hirose HNC2 connectors (J403, J404, J405, J408) are for KH910/950 only. The 8-pin and 10-pin ones are discontinued, see [KH910](#kh910) for a replacement.

J602 and J604 (power connectors of the machine) are in neither list, the project has no part number for them. They are not needed if the board is powered through J601 or J605.

## Power

J601 is a USB-C socket for power only, it has no data connection to the module. The computer connects to the USB-C socket of the module. J207 is a third USB-C socket, only for [debugging](../docs/circuit.md#usb-debug-port-j207).

- The controller U602 (CH224A) asks the charger for 9V. Nearly every USB PD charger above 15W has that. To ask for 12V instead, cut the solder jumper JP601. Many chargers do not have 12V.
- Q601 connects the board only after the charger has agreed, and charges the capacitors slowly.
- J605 is a two-pin header behind the switch, marked + and -. With a USB-C charger it shows its voltage minus the drop of the diode D601, about 8.6V of 9V. If USB-C does not work, solder a cable to it and supply 9V to 12V DC. It is protected against reversed polarity, and D601 keeps this voltage away from the USB-C socket. Do not use both at the same time. More than 17.6V can destroy the board, see [Input voltage](../docs/circuit.md#input-voltage).
- The voltage of the solenoids ("12V" on the board and in the schematic) is about 8.5V with a 9V charger. The AYAB Interface also runs these machines from 9V.

Not documented for the CH224A, so to be measured: what it does when the charger does not have the requested voltage.

## KH910

Not tried on a machine yet. The machine signals are on the same connector pins as on the AYAB Interface.

Through-hole parts to solder, all other connectors stay empty:

| Part | Quantity | For |
| --- | --- | --- |
| Harwin M20-7822046 (Mouser 855-M20-7822046) | 2 | J203, J204 (module) |
| Hirose HNC2-2.5P-3DS(02) (Mouser 798-HNC2-2.5P-3DS02) | 1 | J408 |
| Harwin M20-9994046 (Mouser 855-M20-9994046) or another straight 2.54 mm pin header strip with 40 pins, 0.64 mm square | 1 | cut into 5+5 pins for J403, 5+5 for J405 and 4+4 for J404 |
| Harwin M20-9980846 (Mouser 855-M20-9980846) or another straight 2x8 pin header, 2.54 mm | 1 | J205, optional, for [expansions](../docs/circuit.md#expansion-header-j205) |
| JST B3B-XH-A(LF)(SN) (Mouser 306-B3BXHALFSNP) | 1 | J206, [power for the display](../docs/circuit.md#display-power-j206). Three pins of the strip above fit as well. |

The holes and the plugs of the machine have a pitch of 2.50 mm. A 10-pin strip with 2.54 mm is 0.36 mm too long, and its end pins do not quite fit into the 1.1 mm holes. With two 5-pin strips, no pin is more than 0.08 mm off. File about 0.1 mm off the two ends that touch each other. Only 28 of the 40 pins are needed (30 with J605), so it is easiest to cut through a pin position and file the end back. Try the strips in the plugs of the machine before soldering.

Kits for the AYAB Shield, which has the same pitch, come with 2.54 mm pin headers for this machine, too.

Hirose HNC2-2.5P-10DS (J403, J405) and HNC2-2.5P-8DS (J404) are the better choice if you can get them, in the version (02) or (55). They have the right pitch, lock, and only fit one way round. Mouser, LCSC and the broker Ovaga did not have them in December 2026. Other brokers may list them, but have them confirm the stock and the total price before paying. Do not buy the versions with DSL (angled pins) or 2.5S (cable side).

Pin headers do not prevent plugging in a cable the wrong way round. S2 and S5 both have 10 pins, so they can be swapped with either type of connector. J403 carries 12V, so a wrong cable there could damage the sensors of the machine. Label S2, S3 and S5 and their pin 1 before unplugging them from the old controller. Check the wire colors, they are from the [AYAB manual](https://manual.ayab-knitting.com/1.0/development/connectors/). Pin 1 has the square pad.

| Machine cable | Board | Right way round |
| --- | --- | --- |
| S2 | J403 | green and blue wires at pins 10 and 9 |
| S3 | J404 | label facing the same way as on S2 |
| S5 | J405 | white wire at pin 1 |
| S7 | J408 | white wire at pin 1, red wire at pin 3 |

Power: USB-C charger at J601, see [Power](#power). Leave the power cable S1 of the machine disconnected, and do not connect the machine to mains. S1 has its own 5V supply, which would be connected directly to the one of this board.

The module is about 17 mm high above the board (estimated from drawings). Check that it fits under the cover, with the USB cable.

## Ordering at JLCPCB

Upload these files from `assembly/`:

- `jlcpcb-gerbers.zip`: Gerber and drill files (not in git, has to be exported from the board)
- `jlcpcb-bom.csv`: parts list
- `jlcpcb-cpl.csv`: placement file, with the rotations adjusted for JLCPCB

Settings: 4 layers, 1.6 mm, assembly on the top side, "Confirm Parts Placement" switched on.

Compare the placement preview with `placement-check.png`. A part that is turned by 180 degrees still fits on its pads, so look at these first:

- C606, C607, C609, C612: the + side. A capacitor with the wrong polarity can burst.
- Q603: pin 1. There are two orientations in JLCPCB's library for this package.
- Diodes and LEDs: cathode
- U602: pin 1
- J601, J207: the opening has to face the edge of the board
- J803: the opening has to face the edge of the board
- J701, J702, J806, L601: the pins have to be on the pads

## Differences from AYAB-ESP32 rev C

- Module instead of the ESP32-S3. The USB port, the 3.3V regulator, the reset and boot buttons, the UART, SPI and spare pin headers are gone, the module brings its own or does not need them.
- 3.3V comes from the module.
- Rectangular outline: the antenna notch of the ESP32-S3 is gone.
- 5V supply set to 5.08V (R608 4k7, R606 1k5), because the display needs 4.75V to 5.30V. An ideal diode (Q602, Q603) replaces the Schottky diode, so the drop is much smaller. It keeps the USB power of the module out of the 12V supply.
- Wider 12V track to the 5V regulator (was 0.25 mm).
- USB-C with USB PD instead of the barrel jack and the bridge rectifier, with a spare two-pin input.
- SMD instead of through-hole: the 220uF capacitors, the headers J701, J702 and J806 (now vertical) and the user button (now pressed from above). J702 sits next to the user button.
- Filter capacitors C705 and C706 of the analog sensors sit next to the module.
- Expansion header J205 with all free GPIOs, VIN, 5V, 3.3V and ground.
- J206 supplies the display with 5V.
- J207 is a USB-C socket for the debug port of the ESP32-P4.
- The sockets also take a Luckfox Lyra or Lyra Plus, see [Luckfox Lyra](../docs/lyra.md).

## Pin map

| Signal | GPIO | Note |
| --- | --- | --- |
| Encoder A / B / belt phase | 33 / 32 / 27 | through the level shifter |
| Left sensor | 23 | analog, 0.34 x sensor voltage |
| Right sensor | 22 | analog, 0.34 x sensor voltage, all machines except KH910/950 |
| KH910/950 right sensor, knit | 21 | digital, active low |
| KH910/950 right sensor, lace | 26 | digital, active high |
| Solenoid expander MCP23017 SDA / SCL | 3 / 2 | |
| User I2C SDA / SCL (J803) | 5 / 4 | |
| Buzzer | 50 | |
| LED red / green / yellow | 31 / 30 / 49 | active low |
| User button | 20 | active low |
| USB debug port J207, D- / D+ | 24 / 25 | also on J205 |
| Expansion header J205 | 24, 25, 28, 29, 46 to 48, 51, 52 | not used by the firmware, see [pins and limits](../docs/circuit.md#expansion-header-j205) |

Not used on purpose: GPIO7/8 (I2C bus of the display, touch and audio).

## Check before ordering

- Current of module and display together at 5V, and the 5V rail under that load (XL1509: 2A).
- Pin order of J411-J413 and J602 on a real machine.
- USB-C input with the real charger: voltage at J605 before connecting the machine, temperature of D601, Q601 and Q604 under load, and solenoids at 9V.
- Fit of the module on its sockets, with a USB cable plugged in.
