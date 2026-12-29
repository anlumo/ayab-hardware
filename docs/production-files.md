# Production files of the AYAB-ESP32-P4 board

How to create the files for JLCPCB again after a change of the board. How to order with them is in [Ordering at JLCPCB](../ayab-esp32p4/README.md#ordering-at-jlcpcb).

All commands run in the folder `ayab-esp32p4`. They were tested with KiCad 10.0.9 and give the same files as the ones in `assembly/`.

| File | Created by |
| --- | --- |
| `assembly/jlcpcb-gerbers.zip` | KiCad, not in Git |
| `assembly/jlcpcb-cpl.csv` | KiCad and the script below |
| `assembly/jlcpcb-bom.csv` | by hand |
| `assembly/mouser-bom.csv` | by hand |
| `assembly/placement-check.png` | by hand |

## 1. Check the board

```bash
mkdir -p Outputs/gerbers
kicad-cli sch erc --severity-all --exit-code-violations -o Outputs/erc.rpt ayab-esp32p4.kicad_sch
kicad-cli pcb drc --severity-all --schematic-parity --exit-code-violations -o Outputs/drc.rpt ayab-esp32p4.kicad_pcb
```

Both have to report 0 violations. The folder `Outputs` is not in Git.

## 2. Gerber and drill files

```bash
kicad-cli pcb export gerbers --check-zones --layers F.Cu,In1.Cu,In2.Cu,B.Cu,F.Paste,B.Paste,F.Silkscreen,B.Silkscreen,F.Mask,B.Mask,Edge.Cuts -o Outputs/gerbers/ ayab-esp32p4.kicad_pcb
kicad-cli pcb export drill --format excellon --excellon-units mm --excellon-separate-th --drill-origin absolute -o Outputs/gerbers/ ayab-esp32p4.kicad_pcb
python3 -m zipfile -c assembly/jlcpcb-gerbers.zip Outputs/gerbers/*
```

`--check-zones` fills the copper areas again. Without it, the export uses the areas as they were saved in the file, and they can be out of date.

## 3. Placement file

```bash
kicad-cli pcb export pos --format csv --units mm --side front --exclude-dnp -o Outputs/pos.csv ayab-esp32p4.kicad_pcb
```

JLCPCB's library has some packages in another orientation than KiCad. This script adds the corrections, and leaves out the parts that are soldered by hand:

```python
import csv

# Added to the rotation of KiCad, in degrees
ROTATION = {
    "CP_Elec_6.3x7.7": 180,
    "PinHeader_1x04_P2.54mm_Vertical_SMD_Pin1Right": 90,
    "PinHeader_2x04_P2.54mm_Vertical_SMD": 90,
    "SOIC-16_3.9x9.9mm_P1.27mm": 270,
    "SOIC-8_3.9x4.9mm_P1.27mm": 270,
    "SOT-23": 180,
    "SOT-363_SC-70-6": 270,
    "SSOP-10-1EP_3.9x4.9mm_P1mm_EP2.1x3.3mm": 270,
    "SSOP-28_5.3x10.2mm_P0.65mm": 270,
    "TSSOP-24_4.4x7.8mm_P0.65mm": 270,
}
# Added to the Y position of KiCad, in mm
MOVE_Y = {"J601": 1.571, "J207": -1.571}

with open("assembly/jlcpcb-bom.csv") as f:
    placed = {ref for row in csv.DictReader(f) for ref in row["Designator"].split(",")}
with open("Outputs/pos.csv") as f:
    parts = [row for row in csv.DictReader(f) if row["Ref"] in placed]

missing = placed - {row["Ref"] for row in parts}
if missing:
    raise SystemExit(f"In the parts list, but not on the board: {sorted(missing)}")

with open("assembly/jlcpcb-cpl.csv", "w", newline="") as f:
    out = csv.writer(f, lineterminator="\n")
    out.writerow(["Designator", "Mid X", "Mid Y", "Layer", "Rotation"])
    for row in parts:
        y = float(row["PosY"]) + MOVE_Y.get(row["Ref"], 0)
        rotation = (float(row["Rot"]) + ROTATION.get(row["Package"], 0)) % 360
        out.writerow([row["Ref"], f"{float(row['PosX']):.4f}", f"{y:.4f}", "Top", f"{rotation:g}"])
```

The corrections belong to the packages above. If a part gets another package or another JLCPCB part number, check its orientation in the placement preview and change the table.

## 4. Parts list

`jlcpcb-bom.csv` has one line for each JLCPCB part number. After a change:

1. Update the reference, value and part number by hand.
2. Look up the part number at JLCPCB: the value, the package and the stock. The value in the schematic is only a text.
3. Run the script again. It stops if the list has a part that is not on the board. It does **not** notice a new part that is missing in the list.

The parts for hand soldering are in `mouser-bom.csv`. J602, J604 and J605 are in neither list.

## 5. Check the order

Upload the files, and compare the placement preview with `placement-check.png`. The list of critical parts is in [Ordering at JLCPCB](../ayab-esp32p4/README.md#ordering-at-jlcpcb). Update the picture if parts were moved.
