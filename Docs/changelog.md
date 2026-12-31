# Changelog

## Current version (December 2026)

**Fixed**
- D1 was reversed, so no current could reach the output.
- Added the output connector, J2.
- Added input capacitors C10, C11 and C12. The first version had none.
- Replaced L1 with an 8 × 8 mm inductor that can carry the peak current.
- C2 is now an electrolytic in a 6.3 × 7.7 mm package. A 100 µF part at this voltage does not fit the original 0805.
- U1 now uses a plain SOIC-8. The LT1302 has no exposed pad.
- U1 pin 5 (`IT`) is now unconnected instead of grounded.
- Removed the 240 Ω load resistor, R4, from the board. It is now an external test load.

**Changed**
- Small parts moved from 0201 to 0805, so they can be soldered and reworked by hand.
- C1 is now 22 nF instead of 10 nF, close to the datasheet's 20 nF.
- Added C13 on `FB` and C14 on the output.
- Test points are now TP1 to TP5, with holes for Keystone 5000-series loops.
- New layout on a 69 × 28 mm board, with evenly placed mounting holes.

## First version (September 2026)

Original schematic and layout. Kept in `Design Files/Boost Converter-backups/` for reference only.
