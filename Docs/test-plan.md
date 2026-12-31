# Test plan

For a single-channel bench supply and a multimeter. **No results have been recorded yet.**

Without an oscilloscope, this plan cannot check output ripple or the `SW` waveform.

> **Set the supply to 2.5 V before connecting it.** Above 10 V the LT1302 is damaged.

## 1. Before power

| Check | Expected | Result |
|---|---|---|
| Solder joints, and the direction of U1, D1, C2 and C12 | Matches the board markings | |
| Resistance, TP1 to TP2 (input) | Not a short once the capacitors charge | |
| Resistance, TP5 to TP2 (output) | Not a short once the capacitors charge | |

## 2. First power-up, no load

1. Set the supply to 2.5 V with a 300 mA current limit, output off.
2. Connect it to J1. `VIN` is the top screw. Check the polarity with the multimeter.
3. Switch on and watch the current. If anything gets hot, switch off at once.
4. If the supply stays at its limit and its voltage drops, the converter may only be short of start-up current. Switch off, repeat section 1, then try once at 1 A.
5. Measure from TP5 to TP2. Expect about 12 V.

If the output sits just below the input voltage, the LT1302 is not switching: current is only passing through L1 and D1.

## 3. Load test

Raise the supply's current limit to 2 A. Use resistors rated for at least twice the power shown. Measure the input at TP1, because the supply leads lose voltage at these currents.

| Load resistor | Load current | Load power | Expected input current | Input at TP1 | Output |
|---|---|---|---|---|---|
| 240 Ω | 50 mA | 0.6 W | About 0.3 A | | |
| 120 Ω | 100 mA | 1.2 W | About 0.6 A | | |
| 100 Ω | 120 mA | 1.4 W | About 0.7 A | | |

The expected currents assume 80% efficiency. Run each step for a few minutes and check that U1, L1 and D1 do not overheat before moving on.

**Efficiency** = (output voltage × output current) ÷ (input voltage × input current).
