# AYAB-ESP32 Release Changes

## Rev C (12/26)

Based on the unmerged `bringup` branch (rev B), which brought the adjustable regulators, wider regulator tracks, 3.2 mm mounting holes and the horizontal I2C connector.

- J411, J412, J413 (KH-900, 965, CK-35 sensors and encoder): pin order reversed to match the AYAB Interface and the Arduino shield. 5V was on the signal pin before
- Comparators U702 and U703 removed. Both Hall sensors go to the ESP32 as analog signals through 10k/15k dividers (ADC = 0.6 x sensor voltage) with a 10nF filter
- KH-910 right sensor signals reach the ESP32 without being overridden by the comparators (#43)
- 5V supply: Schottky diode D607 between regulator and 5V rail, so USB power no longer feeds the 12V rail. It replaces R611 and rev B's Q601/R601, whose gate was tied to its source
- Board outline: 279.4 mm long like the AYAB Interface (was 285.2 mm), same distance from the mounting holes to the edges. J604 and J409 moved inwards by 0.85 mm and 1.9 mm, J412 turned by 90 degrees
- D601: rectifier rated 2A instead of 1A, own symbol with the pin numbers of the real part
- 100n capacitors: part number was a 10nF part. 220u capacitors: part number was a 100uF part
- Part numbers and "do not fit" flags on the PCB match the schematic again
- Unused level shifter inputs (U701 A4, A5) are held by R708 and R710
- 3.3V header J701: pin 4 left sensor, pin 5 right sensor (both analog), pin 6 KH-910 knit, pin 7 KH-910 lace
- 5V header J702: pin 4 left sensor, pin 5 right sensor (both analog)

### ESP32 pins changed

| GPIO | Rev B | Rev C |
| --- | --- | --- |
| 1 | left sensor, comparator K | left sensor, analog |
| 2 | left sensor, comparator L | right sensor, analog |
| 3 | right sensor, comparator K | KH-910 right sensor, knit (low = detected) |
| 4 | right sensor, comparator L | KH-910 right sensor, lace (high = detected) |
