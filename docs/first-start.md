# First start of an AYAB-ESP32-P4 board

A test plan for a new board, before it is connected to a knitting machine. **Nobody has done this yet.** All expected values are calculated. If a value is different, stop and find the reason before the next step.

You need:

- a multimeter
- a resistor of about 1 kOhm, 0.25 W or more, with wires or clips
- the charger and two USB-C cables
- the module, the display, and a computer with the [firmware](https://github.com/anlumo/ayab-firmware/tree/ayab-esp32p4)

Pin numbers are in [Circuit](circuit.md). Pin 1 of the connectors has the square pad.

## 1. Module alone

The module is not on the board yet.

1. Unplug other development boards from the computer, so that the upload does not replace their program.
2. Connect the module with USB and upload the firmware:

   ```bash
   platformio run --environment ayab-esp32p4 --target upload
   ```

3. Read the chip revision in the output of the upload. It has to be **v3.1 or later**. The firmware does not support older ones.
4. Unplug the USB cable and connect the display to the module: the DSI cable to the DSI socket, and the plug of the power cable to the pins 38 to 40, with **red at pin 40 (VBUS) and black at pin 38 (GND)**. Plug the USB cable in again. The start screen appears.
5. Optional, only for WiFi later: run the [test for the WiFi chip](https://github.com/anlumo/ayab-firmware/blob/ayab-esp32p4/test/wifi_c5/README.md). Upload the firmware again afterwards.

## 2. Board without power

Nothing is connected, and the module is not in its sockets.

1. Compare the board with `placement-check.png`, see [Ordering at JLCPCB](../ayab-esp32p4/README.md#ordering-at-jlcpcb). Look at the electrolytic capacitors C606, C607, C609 and C612 first. **With the wrong polarity they can burst.**
2. Look for solder bridges at the parts that you soldered.
3. Measure the resistance to ground at these points. None of them may be a short circuit. The value can rise slowly while the capacitors charge.

   | Point | Supply |
   | --- | --- |
   | J605 + | input |
   | TP601 | +12V |
   | TP602 | 5 V converter |
   | J410 pin 1 | 5 V |
   | J806 pin 3 | 3.3 V |

## 3. Power without the module

1. Connect the charger to J601. Keep your face away from the capacitors for the first seconds.
2. D602 and D603 light up.
3. Measure against ground:

   | Point | Expected |
   | --- | --- |
   | J605 + | about 8.6 V (12 V charger setting: about 11.6 V) |
   | TP601 | nearly the same as J605 |
   | TP602 | 5.08 V |
   | J410 pin 1 | nearly the same as TP602, **between 4.75 and 5.30 V** |
   | J806 pin 3 | no 3.3 V, because this supply comes from the module |

4. If J205 is soldered, measure it as well: VIN (pin 1) like TP601, 5 V (pin 4) like J410 pin 1, and nothing at the GPIO pins 7 to 15.
5. Measure J206, before the display is connected for the first time: pin 1 (5V RED) like J410 pin 1, pin 2 nothing, pin 3 (GND BLACK) is ground.
6. Nothing may get hot.

No voltage at J605: the charger does not offer 9 V, or did not agree. Try another charger with USB PD. J605 can also be used as the input, see [Power](../ayab-esp32p4/README.md#power).

## 4. Power with the module

1. Unplug the charger and wait until D602 and D603 are off.
2. Put the module into its sockets. Its USB-C connector points to the right. Check that no pin is beside its socket.
3. Connect the display: the DSI cable to the module, the power cable to J206 with **red at 5V RED**.
4. Connect the charger. The start screen appears.
5. Measure again: J410 pin 1 between 4.75 and 5.30 V, J806 pin 3 about 3.3 V.
6. Optional: connect J207 to a computer. A device called *USB JTAG/serial debug unit* appears.
7. Leave the display on for a few minutes. Check the 5 V again, and the temperature of U601, L601, D601, Q601 and Q604.

## 5. Inputs without the machine

Open *Hardware test* on the start screen. Without a machine, it shows this:

| Signal | Nothing connected |
| --- | --- |
| Left sensor, Right sensor | about 250 |
| KH910 K, KH910 L | both light |
| Encoder A, Encoder B, Belt phase | undefined, they can flicker |

Now connect each signal to 5 V or ground **through the 1 kOhm resistor**. With the resistor, a wrong pin does no damage. All pins in this table are at J405, except for the sensors:

| Signal | Pin | To ground (J405 pin 2) | To 5 V (J405 pin 1) |
| --- | --- | --- | --- |
| Left sensor | J408 pin 3 | below 100 | above 900 |
| Right sensor | J409 pin 3 | below 100 | above 900 |
| Encoder A | 4 | dark | light |
| Encoder B | 5 | dark | light |
| Belt phase | 6 | dark | light |
| KH910 L | 7 | dark | light |
| KH910 K | 8 | dark | light |

## 6. Outputs without the machine

1. Connect the 1 kOhm resistor between J403 pin 9 (+12V) and J403 pin 8 (solenoid 0).
2. Measure pin 8 against ground: about the voltage of TP601.
3. Press button 0 in *Hardware test*: below 1 V. Press it again: the voltage returns.
4. Repeat this for all 16 outputs, with the table in [Circuit](circuit.md#solenoids). For J404, keep one end of the resistor at J403 pin 9.
5. Check that the buttons of the other solenoids do not change the output.

## 7. First connection to the machine

These steps are for a KH910.

1. Unplug the charger. Do not connect the machine to mains, and leave its power cable S1 disconnected.
2. Connect the cables as described in [KH910](../ayab-esp32p4/README.md#kh910). **Check S2 and S5 twice. They have the same number of pins, and S2 carries the solenoid supply.**
3. Connect the charger. Measure J410 pin 1 again: between 4.75 and 5.30 V. If it is lower, unplug the charger immediately and check the cables.
4. Open *Hardware test* and move the K carriage slowly over the whole needle bed:
   - The left sensor goes above 600 when the carriage is in front of it.
   - KH910 K goes dark when the carriage is in front of the right sensor.
   - Encoder A and B change with every needle, and the belt phase changes from time to time.
5. Press the buttons 0 to 15 one after the other. Each solenoid clicks. Switch each one off again.
6. Press *All on* only for a moment, and measure TP601 and J410 pin 1 while it is on. The current of all solenoids together was not measured yet.
7. Press *Exit*. This switches all solenoids off.

## 8. First pattern

1. Knit a few plain rows by hand with waste yarn.
2. Follow the [user guide](https://github.com/anlumo/ayab-firmware/blob/ayab-esp32p4/docs/user-guide.md) with a small pattern from the library, on about 20 needles.
3. Check the machine type before you start. For a KH910 it has to be *KH910/950*.
4. Compare the selected needles with the pattern in each row, in both directions.
5. Check that an asymmetric pattern, for example a letter, is not mirrored.

## Please write down

These values are not known yet, and would help everybody who builds the board:

- voltages at J605, TP601 and J410 pin 1, idle and with all solenoids on
- which parts get warm
- the numbers of the left sensor with and without the carriage
- what happens with a charger that does not have 9 V
