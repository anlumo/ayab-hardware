# AYAB-ESP32-P4 board: documentation

These documents describe the board in [ayab-esp32p4](../ayab-esp32p4/README.md). The other boards of this repository have their own READMEs.

| Document | Content |
| --- | --- |
| [Board README](../ayab-esp32p4/README.md) | what to buy, KH910 connectors, ordering, GPIO numbers |
| [Circuit](circuit.md) | how the board works, all connectors with their pins, jumpers, test points |
| [First start](first-start.md) | test plan for a new board, with the expected values |
| [Luckfox Lyra](lyra.md) | using a Linux module instead of the ESP32-P4 |
| [Production files](production-files.md) | creating the files for JLCPCB again after a change |
| [Firmware documentation](https://github.com/anlumo/ayab-firmware/blob/ayab-esp32p4/docs/README.md) | user guide, patterns, serial protocol, development |

## Status

**No board has been built yet.** The values in these documents come from the schematic, the layout and calculations. None of them was measured.

| Checked | Result |
| --- | --- |
| Electrical rules and layout rules of KiCad | no errors or warnings |
| Schematic and layout agree | yes |
| Gerber and drill files belong to the current layout | yes, exported again and compared |
| Board tested | no |
| Tried on a knitting machine | no |
