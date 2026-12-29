# Circuit of the AYAB-ESP32-P4 board

Describes P4 rev A with the ESP32-P4 module. What is different with a Luckfox Lyra is in [its own document](lyra.md). The pin tables come from the netlist of the schematic. GPIO numbers are in the [pin map](../ayab-esp32p4/README.md#pin-map) of the board README.

![Board from above](board.png)

The board is 279.5 x 48.3 mm, 1.6 mm thick, and has 4 copper layers. All parts are on the top side.

## Overview

```text
USB-C charger -> U602 asks for 9 V -> Q601 switch -> "12V" -> solenoids
                                                       |
                                                       +-> U601 converter -> 5 V -> sensors, module, display
                                                                                      |
                                                                    3.3 V <-----------+

machine sensors  -> level shifter U701 or voltage divider -> module
module           -> I2C -> expander U301 -> drivers U302 to U304 -> solenoids
```

## Power

| Part | Job |
| --- | --- |
| J601 | USB-C socket, only for power |
| U602 (CH224A) | asks the charger for 9 V, or 12 V if JP601 is cut |
| D601 | keeps a voltage at J605 away from the USB-C socket |
| Q601 | connects the board after the charger has agreed. R602 and C613 make it switch on slowly. |
| J605 | two-pin input for 9 to 12 V, if USB-C does not work |
| Q604 | protects against reversed polarity |
| U601 (XL1509-ADJ) | makes 5.08 V: 1.23 V x (1 + R608 / R606) = 1.23 V x (1 + 4.7 / 1.5) |
| Q602, Q603 | ideal diode: lets current flow from the converter to the 5 V supply, but not back |

- The net **+12V** is the solenoid supply. With a 9 V charger it has only about 8.6 V.
- **5 V** supplies the module (pin 39), the display (J206), the buzzer and the sensors of the machine.
- **3.3 V** comes from the module (pin 36). Without the module, there is no 3.3 V.
- **USB cable of the module and power supply at the same time:** allowed according to the schematics. The module has an ideal diode at its USB socket as well, so neither side should feed the other one. Not measured yet.
- **Only the USB cable of the module:** the module and the sensors work, the solenoids do not.

### Input voltage

**Use 9 to 12 V DC at J605.** The electronics of the board should work with about 7 to 15 V. This was calculated from the datasheets and not measured.

| Limit | Voltage at J605 | Reason |
| --- | --- | --- |
| Minimum | about 7 V | U601 loses up to 1.4 V at 2 A, so it needs about 6.5 V for its 5.08 V, plus some margin. |
| Practical maximum | about 15 V | Leaves some margin to the next limit. |
| Absolute maximum | 17.6 V | The gate of Q604 can take 12 V. R605 and R607 give it 100 / 147 = 68 % of the input voltage. |

- **Do not connect a 19 V laptop supply or a 24 V supply.** It can destroy Q604.
- The other parts can take more: capacitors 25 V, U601 40 V, solenoid drivers 50 V.
- **The solenoids of the machine get the input voltage directly, and their rating is not known.** Above 12 V they get hotter: 15 V means 56 % more power than 12 V. Below 9 V they may be too weak to select needles reliably.
- J601 (USB-C) only asks for 9 V, or for 12 V if JP601 is cut. Other voltages cannot be set.

## Machine connectors

The print on the board uses three groups. Only the connectors of one group are needed.

| Group | Machines | Solenoids | Encoders | Left sensor | Right sensor |
| --- | --- | --- | --- | --- | --- |
| A | KH910, KH950 | J403, J404 | J405 | J408 | in J405 |
| B | KH930, KH940 | J406, J407 | J410 | J414 | J409 |
| C | KH900, KH965, KH270 | J401, J402 | J413 | J411 | J412 |

In the schematic, group C also has the name CK35. The firmware has no setting for a CK35.

### Solenoids

The numbers are the same as in the hardware test of the firmware, 0 to 15. The pins have the same order in all three groups.

| Pin | J401, J403, J406 | J402, J404, J407 |
| --- | --- | --- |
| 1 | solenoid 7 | solenoid 15 |
| 2 | solenoid 6 | solenoid 14 |
| 3 | solenoid 5 | solenoid 13 |
| 4 | solenoid 4 | solenoid 12 |
| 5 | solenoid 3 | solenoid 11 |
| 6 | solenoid 2 | solenoid 10 |
| 7 | solenoid 1 | solenoid 9 |
| 8 | solenoid 0 | solenoid 8 |
| 9 | +12V | - |
| 10 | +12V | - |

### Encoders

| Signal | J405 (A) | J410 (B) | J413 (C) |
| --- | --- | --- | --- |
| 5 V | 1 | 1 | 5 |
| Ground | 2 | 2 | 4 |
| Encoder A (`ENC_V1`) | 4 | 4 | 2 |
| Encoder B (`ENC_V2`) | 5 | 3 | 3 |
| Belt phase | 6 | 5 | 1 |
| KH910 lace signal, right (`EOL_R_S`) | 7 | - | - |
| KH910 knit signal, right (`EOL_R_N`) | 8 | - | - |

J405 pin 3 is not connected. Pins 9 and 10 only go to the test points TP401 and TP402.

### Sensors at the ends of the needle bed

| Signal | J408 (A, left) | J414 (B, left) | J409 (B, right) | J411 (C, left) | J412 (C, right) |
| --- | --- | --- | --- | --- | --- |
| 5 V | 1 | 1 | 1 | 3 | 3 |
| Ground | 2 | 2 | 2 | 2 | 2 |
| Signal | 3 | 3 | 3 | 1 | 1 |

### Power connectors of the machine

J602 and J604 are not fitted, see the [board README](../ayab-esp32p4/README.md#parts-lists).

| Signal | J602 | J604 |
| --- | --- | --- |
| +12V | 2 | 1 |
| Ground | 3, 4 | 2, 3 |
| 5 V | 5 | 4 |

**5 V of these connectors goes directly to the 5 V supply of the board.** Do not connect a power supply there while the board has another one.

## Signals

### Solenoid outputs

The module writes 16 bits to the expander U301 (MCP23017, I2C address 0x20, 400 kHz). Its outputs switch the drivers U302 to U304 (ULN2003A).

- A driver connects its solenoid to ground. The other end of the solenoid is at +12V.
- The drivers contain the diodes that absorb the voltage peak when a solenoid is switched off.
- Solenoids 0 to 7 are at the expander pins GPB7 to GPB0, in reversed order. Solenoids 8 to 15 are at GPA0 to GPA7. The firmware takes care of this.
- The expander keeps its state if only the processor restarts. The firmware switches all solenoids off when it starts.

### Digital inputs

The level shifter U701 (SN74LVC4245) converts the 5 V signals of the machine to 3.3 V: both encoders, belt phase, and the two right signals of the KH910.

- The KH910 signals have pull-up resistors to 5 V (R712, R714). With nothing connected, both are high.
- **The encoder signals have no resistors.** There are places for them (R701 to R706), but they stay empty. With nothing connected, these three signals are undefined and can change by themselves.
- One channel is free. It goes from J702 pin 8 to J701 pin 8.

### Analog sensors

```text
5 V --- 47k ---+--- sensor signal
               |
              10k
               |
               +--- 10 nF to ground, module
               |
              5.1k
               |
             ground
```

The module gets 0.34 x the sensor voltage, 1.72 V at most. That is low enough for the analog inputs of the [Luckfox Lyra](lyra.md), which only take 1.8 V. With nothing connected, it is 5.08 V x 5.1 / (47 + 10 + 5.1) = 0.42 V. The firmware shows this as about 250 on its scale from 0 to 1023. A carriage is in front of the sensor below 200 or above 600.

## Expansion header J205

For sensors and actuators that are added later. It has all GPIOs of the module that nothing else uses. The header is optional and soldered by hand. **The firmware does not use it yet.**

Seen from above, with the print on the board upright:

| Row | | | | | | | | |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Top | 2: ground | 4: 5 V | 6: ground | 8: GPIO25 | 10: GPIO47 | 12: GPIO29 | 14: GPIO51 | 16: ground |
| Bottom | 1: VIN | 3: ground | 5: 3.3 V | 7: GPIO24 | 9: GPIO46 | 11: GPIO48 | 13: GPIO28 | 15: GPIO52 |

| Pins | Note |
| --- | --- |
| all GPIOs | 3.3 V only. They go directly to the chip, without any protection. |
| GPIO51, 52 | digital or analog (ADC2) |
| GPIO46 to 48 | get their supply from the internal regulator LDO 4 of the chip, together with the SD card. The firmware has to switch it on before these pins work. |
| GPIO24, 25 | connected to the [USB debug port J207](#usb-debug-port-j207). Leave them free if you want to use it. |
| VIN | the net +12V: about 8.6 V with a 9 V charger. **Never connect it to a GPIO.** |
| 5 V, 3.3 V | shared with the module and the display. How much current is left was not measured, so use them for small loads only. |

- Motors, relays and other large loads need their own driver, and a diode if they have a coil. A GPIO cannot supply them.
- For I2C parts, J803 is easier. It has GPIO4 and GPIO5.
- With a Luckfox Lyra, some of these pins have another use, see [there](lyra.md#expansion-header-j205).

## Display power J206

5 V for the Waveshare 8.8-DSI-TOUCH-A. Its power cable has a 3-pin plug and fits directly. The DSI cable still goes to the module.

| Pin | Print on the board | Wire |
| --- | --- | --- |
| 1 (left, square pad) | 5V RED | red |
| 2 | | not used |
| 3 (right) | GND BLACK | black |

- **Red has to be at pin 1.** If the plug is turned around, the display gets its 5 V with the wrong polarity, and that can destroy it.
- Waveshare only says "2.54 3PIN". On the photos, the plug looks like a JST XH plug (2.50 mm), and Waveshare puts it on the pins of a Raspberry Pi. The holes of J206 take both a JST XH socket (B3B-XH-A) and three pins of a normal 2.54 mm pin header.
- **The JST XH socket is better,** because the plug then only fits one way round. The socket itself fits into the board both ways, so put it on the plug first, then into the board with the red wire at pin 1, and solder it like this. With the cable of the photos, its two slots point to J205.
- If the plug does not fit into the socket, use three pins of a pin header.
- The cable is only about 11 cm long.
- The display needs 4.75 to 5.30 V and a supply of at least 0.43 A. It shares the 2 A of the converter U601 with the module and the sensors. According to the schematics, it also works with only the USB cable of the module.

## USB debug port J207

A USB-C socket at the upper edge, to the right of the module. It goes directly to the USB unit in the ESP32-P4 that is made for debugging: a debugger (JTAG) and a serial port. The firmware needs no changes for it, and must not use GPIO24 and GPIO25 for anything else.

- **It is not needed for knitting.** The AYAB app and firmware updates use the USB-C socket of the module.
- It does not supply the board, because its power pins are not connected. The board needs its own supply, or the USB cable of the module.
- Both USB cables can be connected at the same time.
- It has no extra protection against static electricity, only the one inside the chip.
- The same two signals are at J205 pins 7 and 8. Nothing may be connected there while the port is used.
- It has no function with a Luckfox Lyra.

## Headers, jumpers and test points

| Header | Pins |
| --- | --- |
| J701 `3v3` | 1 encoder A, 2 encoder B, 3 belt phase, 4 left sensor, 5 right sensor, 6 KH910 knit, 7 KH910 lace, 8 free channel. Signals as the module gets them, at most 3.3 V. |
| J702 `5V` | 1 encoder A, 2 encoder B, 3 belt phase, 4 left sensor, 5 right sensor, 6 KH910 knit, 7 KH910 lace, 8 free channel. Signals as they come from the machine. |
| J803 user I2C (JST SH, 1 mm) | 1 SCL, 2 SDA, 3 supply, 4 ground |
| J806 `MCP-I2C` | 1 SCL, 2 SDA, 3 supply, 4 ground. This is the bus of the solenoid expander. |
| J206 | 1 5 V, 2 not used, 3 ground, see [Display power](#display-power-j206) |
| J207 | USB-C, only for debugging, see [USB debug port](#usb-debug-port-j207) |
| J605 | + and -, 9 to 12 V, see [Input voltage](#input-voltage) |

| Jumper | As delivered | Changed |
| --- | --- | --- |
| JP601 | closed: 9 V from the charger | cut: 12 V |
| J802 | 3.3 V for J803 | 5 V |
| J804 | 3.3 V for J806 | 5 V |

To change J802 or J804, cut the connection between the closed pads first, then connect the other two. If both are closed, 3.3 V and 5 V are connected to each other.

| Test point | Signal |
| --- | --- |
| TP601 | +12V |
| TP602 | 5 V directly after the converter, before the ideal diode |
| TP701, TP702 | left and right sensor, before the divider |
| TP301, TP302 | interrupt outputs of the expander, not used |
| TP401, TP402 | J405 pins 9 and 10 |

## Lights, button, buzzer

| Part | Use |
| --- | --- |
| D602 | on when the +12V supply is there |
| D603 | on when the 5 V supply is there, also with only the USB cable of the module |
| D201 yellow, D202 green | controlled by the firmware, on when the GPIO is low |
| D203 red | connected in the same way, but not used by the firmware |
| SW201 | user button, not used by the firmware |
| BUZZER201 | controlled by the firmware through Q201. It is made for 2.5 to 4.5 V and runs on 5 V, so R212 (10 Ohm) is in series with it. That leaves about 3.1 V (calculated). |

## Parts that are not fitted

R701 to R706, R711 and R713 are in the schematic, but stay empty on the board. They are places for pull-up and pull-down resistors, in case a machine needs them.
