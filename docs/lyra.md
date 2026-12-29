# Luckfox Lyra instead of the ESP32-P4

The sockets J203 and J204 also take a [Luckfox Lyra](https://wiki.luckfox.com/Luckfox-Lyra/Pinout), a small Linux computer with the chip RK3506. No part of the board has to be changed for it.

**There is no firmware for the Lyra yet, and nobody has tried it on this board.** This document comes from the pinout pictures of Luckfox, the data sheet of the chip and the schematic of the Lyra Plus. There is no published schematic of the Lyra itself.

## Modules

| Module | Fits | Note |
| --- | --- | --- |
| Lyra, Lyra B | yes | the B version has flash memory, the other one needs a microSD card |
| Lyra Plus | yes | with Ethernet. It is 21 mm longer than the Lyra, the end with the Ethernet socket stands out over the board on the left. |
| Lyra Ultra, Lyra Zero W, Lyra Pi | no | other shape or other pins |

- The module needs pin headers, soldered so that the pins point down.
- The USB-C connector points to the right, like the one of the ESP32-P4 module.
- The holes for the pin headers were compared with the sockets in the 3D models of Luckfox: 2 x 20 holes with 2.54 mm, 17.78 mm between the rows. They match.
- **Lyra Plus:** at the end with the Ethernet socket, four pins reach 9 mm down. With the sockets J203 and J204 (8.5 mm) and usual pin headers (2.5 mm spacer), about 2 mm are left above the board. There are no parts below these pins, only tracks under the solder mask. Check the gap before switching on. If it is too small, shorten the pins.
- The pictures of the Lyra Plus number the pins in another way (1, 3, 5 on the left). The positions are the same.

## Pins

| Signal | Pin at J203/J204 | ESP32-P4 | Lyra |
| --- | --- | --- | --- |
| Encoder A | 25 | GPIO33 | GPIO1_C3 |
| Encoder B | 26 | GPIO32 | GPIO1_C2 |
| Belt phase | 27 | GPIO27 | GPIO1_B3 |
| KH910/950 right sensor, lace | 29 | GPIO26 | GPIO1_B2 |
| KH910/950 right sensor, knit | 34 | GPIO21 | GPIO1_B1 |
| Left sensor, analog | 31 | GPIO23 | SARADC_IN2 |
| Right sensor, analog | 32 | GPIO22 | SARADC_IN3 |
| Solenoid expander SDA / SCL | 14 / 15 | GPIO3 / GPIO2 | RM_IO7 / RM_IO6 |
| User I2C SDA / SCL (J803) | 11 / 12 | GPIO5 / GPIO4 | RM_IO9 / RM_IO8 |
| Buzzer (PWM) | 9 | GPIO50 | RM_IO11 |
| LED red / green / yellow | 4 / 5 / 10 | GPIO31 / 30 / 49 | RM_IO12 / 13 / 10 |
| User button | 35 | GPIO20 | not connected |

- All digital signals of the machine are in the same group of the Lyra (GPIO1), so one interrupt handler can read them together. The small Cortex-M0 core of the chip could do that, independent of Linux.
- I2C and PWM can be assigned to any RM_IO pin.
- The analog inputs of the Lyra only take **1.8 V**. The board delivers 1.72 V at most, with 5 V at the sensor.

## Expansion header J205

| Pin | ESP32-P4 | Lyra |
| --- | --- | --- |
| 7, 8 | GPIO24, 25 | RM_IO3, RM_IO2, also connected to J207 |
| 9, 10, 11 | GPIO46, 47, 48 | RM_IO29, 30, 31 |
| 12, 13 | GPIO29, 28 | RM_IO0, RM_IO1: **I2C of the touch screen, do not use** |
| 14, 15 | GPIO51, 52 | RX and TX of the serial console of Linux (3.3 V) |

The numbers on the board are the GPIO numbers of the ESP32-P4.

## What is different

- **The USB socket J207 has no function.** Leave it empty.
- **The user button does not work,** because the Lyra has nothing at this pin.
- **The display needs the power supply of the board.** With only the USB cable of the Lyra, there is a diode in the Lyra between USB and the 5 V of the board. That leaves about 4.6 to 4.7 V (estimated), and the display needs at least 4.75 V.
- USB cable and power supply at the same time are allowed according to the schematic of the Lyra Plus: the same diode keeps the 5 V of the board away from the USB connector.

## To be measured

- The 3.3 V of the Lyra under load. The board takes its 3.3 V from the module, but only for small loads: level shifter, port expander, LEDs and pull-up resistors. The buzzer runs on 5 V. Luckfox does not say how much the Lyra can deliver.
- The 5 V supply with the Lyra and the display (U601 delivers 2 A).
- The voltage at J701 pins 4 and 5 with a carriage in front of each sensor, **before the Lyra is plugged in**. It has to stay below 1.8 V.
