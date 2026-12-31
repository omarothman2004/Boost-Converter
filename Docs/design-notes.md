# Design notes

Calculated values only. Nothing here has been measured yet.

## Output voltage

VOUT = 1.24 V × (1 + R1 / R2) = 1.24 × (1 + 86.6 kΩ / 10 kΩ) = **11.98 V**

## Inductor current

Estimated for a lossless converter at 2.5 V in, 220 kHz and L1 = 3.3 µH. The current falls to zero in each cycle (discontinuous mode).

| Load | Peak inductor current | Switch on-time |
|---|---|---|
| 50 mA (240 Ω) | About 1.3 A | About 38% |
| 120 mA | About 2.0 A | About 59% |

Losses push the real figures higher. The LT1302's switch limit is typically 2.8 A, but only 2.0 A is guaranteed, so **120 mA has no margin with a worst-case chip**. The 50 mA test load has plenty.

## Component choices

| Part | Reason |
|---|---|
| L1, 3.3 µH | Datasheet example value. Needs at least 4 A saturation current and under 0.05 Ω resistance |
| D1, MBRS340 | Schottky diode, 40 V and 3 A, for low loss at 12 V out |
| C11, C12 | Supply the input current pulses close to L1 |
| C10, 100 nF | Decouples the LT1302 supply pin |
| C2, C14 | Hold up the output while the switch is on |
| R3, C1 | Loop compensation on `VC` |
| C13, 100 pF | Filters switching noise on `FB` |

U1 pin 5 (`IT`) is left unconnected, as in the datasheet example. Pin 3 (`SHDN`) is tied to ground, so the converter runs whenever it has power.

## Layout rules

| Net class | Nets | Clearance | Track | Via |
|---|---|---|---|---|
| PWR_IN | `VIN`, `GND` | 0.2 mm | 0.8 mm | 0.8 / 0.4 mm |
| PWR_OUT | `VOUT` | 0.2 mm | 1.2 mm | 0.8 / 0.4 mm |
| SW_NODE | `SW` | 0.2 mm | 1.0 mm | 0.8 / 0.4 mm |
| SENSE | `FB`, `VC`, `COMP` | 0.2 mm | 0.25 mm | 0.6 / 0.3 mm |
| Default | All others | 0.15 mm | 0.2 mm | 0.6 / 0.3 mm |

- Ground is poured on both layers.
- `SW` is kept short and wide because it switches quickly and radiates noise.
- `FB` is kept away from `SW`.
