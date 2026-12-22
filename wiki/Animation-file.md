# Animation file (CTA1)

The animated screens are small files in `app/files/`: `scan.bin`, `failed.bin`, `play.bin` and `emulate.bin`. The decoder is [`state_art.h`](https://github.com/banquii/commtech-reader-1999/blob/main/app/state_art.h). Numbers are little-endian.

| Offset | Size | Content |
|---|---|---|
| 0 | 4 | `CTA1` |
| 4 | 1 | Width, 128 |
| 5 | 1 | Height, 64 |
| 6 | 1 | Frames per second, 1 to 12 |
| 7 | 1 | 1 = loop, 0 = stop on the last frame |
| 8 | 2 | Number of frames *n*, 1 to 255 |
| 10 | 2 | Length of the packed data |
| 12 | 2 × (*n* + 1) | Where each frame starts in the packed data, then where the last one ends |
| | *n* | How many pixels to shift the previous picture right first, 0 to 127 |
| | the rest | The packed data |

The whole file can be at most 16,000 bytes.

## Unpacking a frame
A picture is 1,024 bytes: 16 per row, one bit per pixel, with the leftmost pixel in the lowest bit. Each frame changes the one before it. First shift the old picture, then follow the codes until all 1,024 bytes are done. A frame with no data keeps the (shifted) picture.

| Code | Then | Meaning |
|---|---|---|
| 0 to 63 | code + 1 bytes | Use those bytes as they are |
| 64 to 127 | nothing | Keep code − 63 bytes of the old picture |
| 128 to 191 | 1 byte | Repeat that byte code − 126 times |
| 192 to 255 | 1 byte *d* | Copy code − 189 bytes from *d* bytes back in this picture |

The first frame can't keep or shift anything. Animations loop by starting again at frame 0.

## Limits that matter
- Only one animation is in memory at a time.
- 8 frames per second leaves plenty of processor time. 25 also played without gaps in a test, but left only 10% of the processor idle.
- Load the file before the sound starts. Nothing may hold up playback for more than about 0.1 s.

The opening uses the same packing, but its frame table is in `podracer_art.h` and only the packed data is in `files/splash.bin`.
