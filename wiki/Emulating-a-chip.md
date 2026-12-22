# Emulating a chip

Marks: **M** measured, **D** documented, **C** choice, **I** inferred. See [Home](Home). The code is in [`cp_answer.c`](https://github.com/banquii/commtech-reader-1999/blob/main/app/cp_answer.c).

## The method
The original reader sets the pace, so the Flipper needs no clock of its own. The radio chip works as a passive target in transparent mode, set up by the firmware's own ISO 15693 listener.

1. The radio chip's gap detector reports each dip on the MISO pin.
2. That edge triggers a DMA transfer, without the processor.
3. The DMA puts the next bit on MOSI, which switches the load on or off.
4. A second DMA channel clears the edge's pending flag, or the next one wouldn't get through.

From edge to output takes about 0.3 µs (**M**, with a test signal). The reader's comparator settles about 3.5 µs after a dip, so there is time to spare.

The bits come from a buffer of 1,024 slots, refilled half at a time. A full answer is 188 + 16,216 = **16,404 slots**, about 168 ms.

## Hearing the reader
With the gap detector's register (0x0B) at 0x19, all 188 dips arrived in the listening tests (**M**). The field is on for only about 5 ms per attempt and goes off about 2.6 ms after the burst if nothing answers.

## Being heard
Position on the reader matters a lot. The app has 12 variants: 6 load strengths, each with the bits lined up in two ways. When the reader refuses one, the next attempt uses another. The one that works is kept for the next press.

| Order | Load | Resistance setting (register 0x29) |
|---|---|---|
| 1 | Driver and external | 0 |
| 2 | Driver only | 0 |
| 3 | External only | 0 |
| 4 to 6 | Driver only | 3, 6, 9 |

## One press, one phrase
The app answers until the reader has read the whole chip once, then goes silent, like lifting the chip away. It gives up after 30 seconds.

| Test on an original reader | Result |
|---|---|
| Flipper present but silent | 76 attempts by the reader, none accepted (**M**) |
| Ten presses in a row | 10 of 10 read completely (**M**) |
| Time from press to accepted answer | 0.39 to 0.47 s for 8 of the 10; 1.2 and 2.3 s for the others (**M**) |

Characters confirmed: Jar Jar, C-3PO and Captain Tarpals.

## Not known
- Whether the reader checks the ID, or accepts any answer.
- Why it counts the Flipper and the real chip separately.
