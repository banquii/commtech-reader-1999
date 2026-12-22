# CommTech technical reference

How Hasbro's 1999 CommTech chips work, and how the app reads and emulates them. For the friendly version, read [the story](https://banquii.github.io/commtech-reader-1999/).

## In short
1. The reader powers the chip with a 13.56 MHz radio field.
2. It cuts the field for 1.24 µs about 100,000 times a second. Each cut, or *dip*, asks for one bit.
3. The chip answers by loading the field a little more or a little less until the next dip.
4. After a short opening burst with the chip's ID, 16,216 bits follow.
5. Those bits hold spoken phrases in Texas Instruments' D6 speech format.

## How sure is it?
These pages mark each number or claim:

| Mark | Meaning |
|---|---|
| **M** | Measured on real hardware |
| **D** | Documented by someone else: a manual, a patent or firmware source code |
| **C** | A choice made in this app's code |
| **I** | Inferred: it fits everything seen so far, but isn't proven |

Most detailed measurements used Jar Jar's chip, one original reader and one Flipper Zero with Momentum mntm-012. Other chips could differ.

## Words used here
- **Dip:** a very short cut in the radio field.
- **Slot:** the time from one dip to the next. One slot carries one bit.
- **Sync slot:** a longer slot, once every 256.
- **Load modulation:** answering by changing how much of the field the chip absorbs.
- **ST25R3916:** the NFC radio chip inside the Flipper.
- **Frame:** 20 ms of speech.
