# Reading a chip with the ST25R3916

Marks: **M** measured, **D** documented, **C** choice, **I** inferred. See [Home](Home). The code is in [`cp_capture.c`](https://github.com/banquii/commtech-reader-1999/blob/main/app/cp_capture.c) and `commtech_probe.c`.

## The method
The Flipper's radio chip never passes the CommTech reply through its normal receiver. The app measures the strength of the Flipper's own field instead, once per bit.

1. **Warm-up.** Field on for 2 seconds by default. The reading drifts for a while after the field comes on (**M**).
2. **Wake sequence.** The [reader's own timing](Radio-link), played by a timer and DMA, so the processor can't disturb it.
3. **Main read.** 16,216 slots of 50 µs each. Sync slots are 125 µs.
4. **ID read.** After a read with speech in it, a second, short read gets the [ID](Chip-data-and-ID).

## One slot

| Step | What happens |
|---|---|
| 1 | Send the *transparent mode* command and switch the SPI pins to plain outputs |
| 2 | Raise MOSI for 1.24 µs: the dip |
| 3 | Switch the pins back to SPI |
| 4 | At least 2 µs after the dip began, send *measure amplitude* and wait 25 µs |
| 5 | Read the result |

All of this takes about 48 µs (**M**). The measurement can't be hurried: with a 15 µs wait the values were garbage, and with 10 µs they were 0 (**M**).

The firmware's own pin switching took more than 70 µs per slot. The app records the two pin states once and then writes only the register bits that differ, which takes under 1 µs (**M**).

## From readings to bits
- The two bit values differ by one step, for example 126 and 127, sometimes two (**M**). The lower one is a 1.
- The reading in slot *k* is bit *k* + 1 (**M**).
- The app cuts halfway between the two most common readings, separately for each block of 512 slots when that block's levels are clear (**C**).
- **Quality** is the share of slots at the two most common readings. Below 99.5%, the app reads again, up to three times, and keeps the best (**C**).

In the first complete read of Jar Jar's chip, 6 of 16,215 bits differed from the oscilloscope recording, all in the first 13 (**M**).

## What didn't work
- **The normal NFC receiver.** Its default filter blocks signals below 600 kHz (**D**), and this reply changes at about 100 kHz.
- **Other receiver settings.** 76 settings in 14 runs, 1,064 tests: the best match was 0.059, where chance is about 0.05 (**M**).
- **Slots of 200 µs or more.** Too slow for the chip.
- **Dips made with the radio chip's AM command.** It only dented the field, so the chip wasn't clocked (**M**).

## Rules for changing this code
- **Don't draw on the screen during a read.** The screen and the radio share GPIO ports. A clash once froze the Flipper, and a redraw can upset the slot timing. This is why the scan animation pauses.
- **Keep pin switching inside a critical section,** for the same reason.
- **Don't lock the SPI bus again.** The firmware's NFC layer already holds it, and a second lock hangs the app.
- **Keep the 2 second warm-up as the default.** With 200 ms, some chips didn't read.

For a scope, header pin 2 (PA7) carries a copy of the wake sequence's dips and the main read's: low means dip.
