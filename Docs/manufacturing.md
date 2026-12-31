# Manufacturing

> **Run DRC before ordering.** See the [open items](../README.md#open-items).

## Production files

| File in `Design Files/production/` | Use |
|---|---|
| `Boost_Converter.zip` | Gerbers and drill files. Upload this to JLCPCB |
| `bom.csv` | Parts list for assembly. The part number column is still empty |
| `positions.csv` | Part positions for assembly |
| `netlist.ipc` | Netlist for electrical testing |
| `designators.csv` | Count of each reference |

The gerbers were exported on 31 December 2026 and compared with the PCB file: the copper matches on both layers, with no shorts or breaks. The only known difference is the KiCad logo on the back, which has since been moved off TP4 in the PCB file.

## Board settings

| Setting | Value |
|---|---|
| Layers | 2 |
| Size | 69 × 28 mm |
| Thickness | 1.6 mm, FR-4 |
| Copper | 1 oz |
| Smallest via | 0.6 mm pad, 0.3 mm drill |
| Mounting holes | Four M2 (2.2 mm), centres 62 × 21 mm apart |

## Parts

The schematic gives values without voltage ratings, so use this table when choosing parts. JLCPCB part numbers have not been chosen yet.

| Reference | Value | Rating | Package |
|---|---|---|---|
| U1 | LT1302 (adjustable version) | – | SOIC-8 |
| L1 | 3.3 µH | 4 A or more | Sunlord SWPA8040S |
| D1 | MBRS340 | 40 V, 3 A | SMC |
| C2, C12 | 100 µF electrolytic | 25 V | 6.3 × 7.7 mm |
| C11, C14 | 22 µF ceramic | 25 V | 1210 |
| C10 | 100 nF ceramic | 50 V | 0805 |
| C1 | 22 nF ceramic | 50 V | 0805 |
| C13 | 100 pF ceramic | 50 V | 0805 |
| R1 | 86.6 kΩ, 1% | – | 0805 |
| R2 | 10 kΩ, 1% | – | 0805 |
| R3 | 20 kΩ | – | 0805 |
| J1, J2 | 2-way screw terminal, 5.08 mm | – | Phoenix MKDS 1.5 |
| TP1, TP2, TP5 | Keystone 5000 (red), 5001 (black), 5003 (orange) | – | Through-hole loop |

Leave TP3 (`SW`) and TP4 (`FB`) empty. A metal loop would radiate noise from `SW` and pick it up on `FB`. A multimeter probe can still touch the plated hole.

## Checks before ordering

- DRC shows no errors and no unconnected pads.
- Zones are refilled (press **B**) before the gerbers are exported.
- The preview shows `VIN` beside the top screw of J1 and `VOUT` beside the bottom screw of J2.
- In the assembly preview, pin 1 of U1 and the polarity of D1, C2 and C12 match the board markings.
