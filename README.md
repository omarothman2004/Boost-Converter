# Boost (Step-Up) DC-DC Converter (LT1302)

A 2-layer switch-mode converter that steps 2.5 V DC up to 12 V at up to 120 mA. It is built around the Analog Devices LT1302 and based on the 2 V to 12 V, 120 mA example circuit in its datasheet.

**Status:** layout in final checks. Not yet built or tested, so the performance figures below are calculated, not measured.

> **Before ordering:** the gerbers in `Design Files/production/` match the board's copper, but a clean DRC report has not been recorded yet. See [Open items](#open-items).

## Specification

| Parameter | Value |
|---|---|
| Input voltage | 2.5 V DC nominal. The LT1302 is damaged above 10 V |
| Output voltage | 11.98 V (12 V nominal) |
| Output current | 120 mA (design target) |
| Test load | 240 Ω, 2 W, external (50 mA) |
| Switching frequency | About 220 kHz |
| Controller | Analog Devices LT1302, SOIC-8 |
| Board | 2 layers, 69 × 28 mm, 1.6 mm FR-4, 1 oz copper |

## Open items

1. Run DRC on the current board and confirm it shows no errors and no unconnected pads.
2. For assembled boards only: choose JLCPCB part numbers, using the ratings in [Manufacturing](Docs/manufacturing.md).

## How it works

1. **Switch on:** the LT1302 connects L1 across the input, and the inductor current rises.
2. **Switch off:** L1 pushes its stored energy through D1 into the output capacitors, at a higher voltage than the input.
3. **Regulation:** R1 and R2 divide the output down to 1.24 V at the `FB` pin. The LT1302 adjusts its switching to hold it there.

The input and output share one ground, so this converter is **not isolated**.

## Connections

Viewed from the top, with J1 on the left:

| Connector | Screw | Net |
|---|---|---|
| J1 (input) | Top | `VIN`, 2.5 V |
| J1 (input) | Bottom | `GND` |
| J2 (output) | Top | `GND` |
| J2 (output) | Bottom | `VOUT`, +12 V |

There is no reverse-polarity protection. The output is also not protected against a short circuit, because current can always flow from the input through L1 and D1.

Test points: TP1 `VIN`, TP2 `GND`, TP3 `SW`, TP4 `FB`, TP5 `VOUT`.

## Documentation

- [Design notes](Docs/design-notes.md): calculations, component choices and layout rules
- [Test plan](Docs/test-plan.md): first power-up using a bench supply and multimeter
- [Manufacturing](Docs/manufacturing.md): board settings, parts and checks
- [Simulation](Simulation/README.md): LTspice file, and how it differs from the current board
- [Changelog](Docs/changelog.md): what changed from the first version and why

## Repository structure

| Folder | Contents |
|---|---|
| `3D Renders/` | Board images. Made before the test points changed from pads to loops |
| `Design Files/` | KiCad project, schematic, PCB and BOM |
| `Design Files/production/` | Gerbers, BOM, placement file and netlist, exported 31 December 2026 |
| `Design Files/3D Models/` | Simple test-point loop models for the 3D viewer |
| `Design Files/Boost Converter-backups/` | KiCad backups of earlier versions, for reference only. Do not manufacture from them |
| `Docs/` | Design documentation |
| `Simulation/` | LTspice schematic |
| `Plugins/` | KiCad plugins used, by their own authors |

## Tools

Designed in KiCad 10. Open `Design Files/Boost Converter.kicad_pro`. Released under the [MIT License](LICENSE).
