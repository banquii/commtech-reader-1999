# Inside the app

A native C app for Flipper Zero, built for Momentum mntm-012 (API 87.1). All paths are in [`app/`](https://github.com/banquii/commtech-reader-1999/tree/main/app).

## Files

| File | Job |
|---|---|
| `commtech_probe.c` | Screens, settings, scanning, saved chips |
| `cp_capture.c` | [Reads a chip](Reading-a-chip) and its ID |
| `cp_answer.c` | [Emulates a chip](Emulating-a-chip) |
| `d6.c`, `d6_tables.h` | Finds phrases and turns them into [speech](Speech-format) |
| `render.c` | Loudness and treble, a piece at a time |
| `cp_player.c` | Plays sound on the Flipper's speaker |
| `chip_file.c` | [Saved chip files](Saved-chip-file) |
| `wav_export.c` | WAV files |
| `ui_start.c` | Opening and start screen |
| `ui_page.c` | The page with three buttons |
| `ui_art.c`, `state_art.h` | [Animated screens](Animation-file) |
| `pod_decode.h`, `podracer_art.h` | The opening's animation |

`d6.c`, `render.c` and `chip_file.c` don't use any Flipper code, so they also build on a computer.

## On the SD card
Everything is in `apps_data/commtech_probe/`. The Flipper takes that name from the app's file name, so the release file is always called `commtech_probe.fap`.

| Name | Content |
|---|---|
| `saved/` | Saved chips |
| `wav/` | Exported phrases: 16-bit, 10,040 Hz, without the loudness and treble changes made for the Flipper's speaker |
| `settings.bin` | Settings |
| `reads.log` | One line per scan, with its quality |
| `emulate.log` | One line per use of Emulate |

The logs start over at 16 KB and stay on the card.

## Sound
Speech is made while it plays, through a 4 KB buffer, so long phrases need no extra memory. The speaker gets a 20.08 kHz pulse-width signal, the same rate the original reader uses. In tests, no sample was late, even with an animation running.

## Memory
Measured on one Flipper, in KB of 1,000 bytes. The app itself takes about 28 KB.

| Situation | Free |
|---|---|
| Saved chip's page | 97 |
| Playing, animated | 88 |
| Emulating, animated | 82 |

These vary by up to about 15 KB, depending on the Flipper's desktop animation. The app checks for room before loading a picture, and shows only text if there isn't enough.

## Starting it from a computer
For testing over USB, in the Flipper's command line:

```
loader open /ext/apps/NFC/commtech_probe.fap play
loader open /ext/apps/NFC/commtech_probe.fap "saved NAME"
```

`play` scans at once. `saved NAME` opens a saved chip.
