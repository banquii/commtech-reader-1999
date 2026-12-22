# Saved chip file (.ctc)

Everything here comes from [`chip_file.h`](https://github.com/banquii/commtech-reader-1999/blob/main/app/chip_file.h) and `chip_file.c`. Numbers are little-endian.

| Offset | Size | Content |
|---|---|---|
| 0 | 4 | `CTC2` with the chip's ID, `CTC1` without |
| 4 | 2 | Number of bits, at most 16,217 |
| 6 | 2 | Read quality in 0.1%; 1000 means every slot was clean |
| 8 | 4 | CRC-32 |
| 12 | 4 | 0, reserved |
| 16 | 7 | `CTC2` only: the ID, first bit in the highest bit of the first byte |
| 23 | 1 | `CTC2` only: 0 |
| 16 or 24 | the rest | The bits |

- **Bits:** eight to a byte, the first in the lowest bit. They are stored the way the speech decoder needs them, so 1 is the reader's *low* level. Bit 0 can't be read and is always 0.
- **CRC-32:** the usual one, as in zip files. It covers bytes 0 to 7, then everything from byte 16 on.
- **Size:** 2,052 bytes for a full `CTC2` file.
- A `CTC1` file plays and exports normally, but can't be emulated, because the reader needs the ID.

To decode one on a computer (Python 3 with NumPy), from the repository's folder:

```
python3 tools/commtech_decode.py CHIP.ctc OUTPUT
```

**Please don't post `.ctc` or WAV files** in issues or pull requests. They contain the characters' recorded speech.
