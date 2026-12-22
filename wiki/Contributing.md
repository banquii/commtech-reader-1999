# Contributing

Help is welcome, and so are questions.

## Useful things to know
- **A chip that won't play.** [Open an issue](https://github.com/banquii/commtech-reader-1999/issues) with the character's name, your firmware version, and the last line of `apps_data/commtech_probe/reads.log`.
- **Other firmware.** Only Momentum mntm-012 is tested. Reports from other versions are useful.
- **Emulation.** Which characters and which spot on the reader worked for you?

## Please don't post
Saved chips (`.ctc`), WAV files or recordings of the voices. The characters' speech belongs to its owners, not to me.

## Building and testing
Set-up steps are at the top of [`tools/build.sh`](https://github.com/banquii/commtech-reader-1999/blob/main/tools/build.sh). Then:

```
sh tools/build.sh
cc -Iapp tools/chip_file_test.c app/chip_file.c app/d6.c -o chip_file_test
./chip_file_test README.md
```

The test covers the saved chip format. Changes to reading, emulating or sound need a try on a real Flipper, with a real chip or reader. Before changing the reading code, see [its rules](Reading-a-chip#rules-for-changing-this-code).

## Open questions
- What is in the shared header, about bits 109 to 300?
- What is the data before each phrase for?
- Does the reader check the ID?
- Why does the reader count the Flipper and a real chip separately?
- Does the app work with chip types that haven't been tried, such as the rare double-sided ones?

## Licenses
Code is GPL-3.0. Writing and pictures are CC BY 4.0. By contributing, you agree to share your work under the same terms.
