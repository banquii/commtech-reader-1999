# Chip data and ID

Marks: **M** measured, **I** inferred. See [Home](Home).

These pages describe the layout only. They don't include any chip's bits, because the recordings on the chips aren't mine to publish.

## Main data
16,216 slots, or about 2 KB. Positions are bit numbers from the start of the main read.

| Bits | Content |
|---|---|
| 0 to about 12 | The chip settling after the pause (**M**) |
| about 13 to 108 | Alternating 0 and 1 (**M**) |
| about 109 to 300 | The same on the two chips compared, Jar Jar and Anakin (**M**). Probably a shared header (**I**); not decoded |
| from about 300 | Speech, one phrase after another |
| after the last phrase | Not decoded, possibly padding (**I**) |

- **Polarity:** on the reader's data pin, a low level is a 1 in the speech data (**M**).
- **Phrases:** the chips described in detail so far have 3 or 4 (**M**).
- **Repeatability:** three reads of one chip agreed on 99.96 to 99.99% of the bits, and differed only in the first part. Two different characters agree on about half (**M**).
- **Before each phrase** there is some data that parses as erratic sound. The real reader doesn't play it (**M**). What it is for isn't known.
- **No index was found** that says where phrases start. The app looks for them instead: see [Speech format](Speech-format).

## The ID
The chip also answers the 188-dip opening burst, one bit per dip (**M**). As the Flipper reads it:

| Dips | Content |
|---|---|
| 0 to 116 | Alternating bits |
| 117 to 172 | 56 bits that differ between characters: the ID |
| 173 to 187 | Alternating bits |

- Two copies of the Star Wars chip that came with the reader have the same ID (**M**). So it probably names the character, not the single chip (**I**).
- The ID doesn't appear anywhere in the main data (**M**).
- An emulator needs it, because the reader starts the main read only after the burst is answered.
- The app knows five IDs so far, in `commtech_probe.c`, and uses them only to show a name.

## Who counts the phrases?
The reader does. The Flipper sends the same bits every time, and the reader still goes through the phrases in order (**M**). It has to see the chip taken away before it reads it again. It also kept separate places for a real chip and for the Flipper emulating that chip (**M**); why isn't known.
