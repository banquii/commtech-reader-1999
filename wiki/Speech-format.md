# Speech format

Marks: **M** measured, **D** documented, **C** choice, **I** inferred. See [Home](Home).

The speech is **D6**, a linear predictive coding (LPC) format from Texas Instruments' TSP50C0x/1x speech chips. TI's [design manual](https://www.ti.com/lit/ml/spss011d/spss011d.pdf) describes it (**D**). The reader's own 16-pin speech chip is marked `CSM04091N` and `DPRDR V1.32` (**M**), almost certainly a custom version of that family (**I**).

## Frames
A frame describes 20 ms of sound. Its first field decides how long it is.

| Kind | Bits | Fields |
|---|---|---|
| Silent | 4 | energy = 0 |
| Stop | 4 | energy = 15, the end of the phrase |
| Repeat | 12 | energy 4, repeat = 1, pitch 7; keeps the previous K values |
| Unvoiced | 34 | energy 4, repeat = 0, pitch = 0, K1 to K4 |
| Voiced | 55 | energy 4, repeat = 0, pitch 7, K1 to K10 |

K1 to K10 take 6, 6, 5, 5, 4, 4, 4, 3, 3 and 3 bits. Each field is sent with its highest bit first. The value in a field is a position in a table; the tables are in [`d6_tables.h`](https://github.com/banquii/commtech-reader-1999/blob/main/app/d6_tables.h).

## From frames to sound
1. **Source:** short pulses at the pitch period for voiced frames, noise for unvoiced ones.
2. **Volume:** multiplied by the energy.
3. **Mouth and throat:** a 10-stage lattice filter using K1 to K10.
4. **Smoothing:** values glide from one frame to the next.

TI's exact pulse shape is in a part of the chip that the manual doesn't publish (**D**). The app uses a simple falling ramp instead (**C**).

## Playback speed
**10,040 samples a second, 200 samples per frame** (**M**). The reader's speaker pin carries a 20.08 kHz pulse-width signal, with two pulses per sample. The pitch of one decoded phrase matched the reader's real output with a median error of 0.7%.

## Finding the phrases
No list of starting points was found, so the app searches bit by bit (**C**):

1. The first frame must be voiced.
2. The next seven pitch values must each change by 10 steps or less, with at least three different values. No silent or stop frame may come in between.
3. The phrase must then reach a stop frame, have at least 20 frames, and score under 35 for roughness.

The roughness score is the average jump in pitch, plus three times the jump in energy, between voiced frames. An early version of the search tried random, shuffled and non-inverted bits and found no phrases (**M**).

## Two ways to synthesize
**Settings → Synthesis** offers *Advanced*, which adjusts the values for every sample, and *Classic CommTech*, which follows the timing in TI's manual: once per pitch period. On the Flipper's speaker they sounded the same to me.
