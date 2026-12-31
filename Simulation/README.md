# LTspice simulation

`2.5-12_Boost Converter.asc` is the simulation the first version of the board was designed from. Open it in LTspice and press Run. It simulates a 10 ms start-up from 2.5 V into a 240 Ω load.

No saved results are included yet.

## Differences from the current board

| Item | Simulation | Current board |
|---|---|---|
| C1 | 10 nF | 22 nF |
| `IT` pin | Grounded | Unconnected |
| C13, `FB` to ground | Not fitted | 100 pF |
| Input capacitors | None | C10 100 nF, C11 22 µF, C12 100 µF |
| Output capacitors | C2 100 µF | C2 100 µF, C14 22 µF |
| Load | R4, 240 Ω | External |
