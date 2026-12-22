# Radio link

Marks: **M** measured, **D** documented, **I** inferred. See [Home](Home).

The carrier is 13.56 MHz (**D**, the reader's FCC filing). The chip has no battery. It doesn't answer the standard protocols the Flipper's NFC app tries: ISO 14443, ISO 15693 and FeliCa (**M**).

## What the reader sends
All times are from an oscilloscope on the reader's own drive pin (**M**).

| Step | Value |
|---|---|
| Wake dip | 53.08 µs without field |
| Carrier | 693.48 µs |
| Burst, part A | 44 dips; the last slot is 23.24 µs long |
| Burst, part B | 144 dips |
| Pause | 3,308.52 µs from the last burst dip to the first main dip |
| Main read | 16,216 slots |

| Detail | Value |
|---|---|
| Dip | 1.24 µs, close to a complete cut |
| Normal slot | 9.9596 µs (100.406 kHz) |
| Sync slot | 24.90 µs, when the slot number mod 256 is 87 |
| 256 slots | 2,564.6 µs |

With no chip, the reader sends only the wake dip and the burst, about every 131 ms. With a chip, the pause and the main read follow (**M**). So the reader decides from the chip's answer to the burst (**I**). How strict it is about that answer isn't known.

## What the chip answers
- One bit per slot, by load modulation. The level is held from about 1.6 µs after a dip until the next dip (**M**).
- The sync slot carries a bit too. Leaving it out breaks the speech (**M**).
- With the Flipper's field, one bit value lowers the field by about 18% compared with the other, seen from a nearby radio receiver (**M**). With the original reader the change at the same receiver was far smaller.
- Phase changed too, by about 11° per bit in one recording (**M**). In a later recording only the strength followed the bits, so the app uses strength.

On the reader's board, a comparator (LM311, pin 7) turns this into a clean logic signal on pin 13 of the speech chip. Sampled 6.0 to 8.5 µs after each dip, it had no unclear bits in the full recordings (**M**).

## How slowly can the chip be read?
The dips are the chip's clock, so a reader can go slower (**M**, Jar Jar's chip). The *match* column is the correlation with the known bits, where 1 is perfect.

| Slot | Match | Answer |
|---|---|---|
| 15 µs | 0.73 to 0.75 | Yes |
| 20 µs | 0.65 to 0.66 | Yes |
| 30 µs | 0.68 to 0.70 | Yes |
| 50 µs | 0.71 to 0.76 | Yes |
| 100 µs | 0.00 | None |
| 200 µs | 0.22 to 0.25 | Weak; none in a separate test |

The 10 µs part of this recording scored only 0.15 to 0.19, partly because it included the chip's start-up. Why 200 µs gave more than 100 µs is unexplained.

## The patent
[US 6,650,870](https://patents.google.com/patent/US6650870B2/en) by Innovision describes the same idea: a chip that detunes the reader's field for the whole length of a bit (**D**). Its prototype ran at 125 kHz and took its clock from the carrier. The toy runs at 13.56 MHz and is clocked by dips.
