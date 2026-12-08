# Version 1.0

The first release of PCEHero, the Icepi Zero 45F version.

## What is in it

- The PC Engine / TurboGrafx-16 on the ECP5, with HDMI picture and sound
- HuCard games from the SD card
- **CD-ROM² and Super CD-ROM² games**, with CD music. The RP2350 reads the disc image from the SD card. Up to 99 tracks on a disc
- **Arcade Card** games
- **Saves** for CD games, in a `.sav` file next to the `.cue`
- **CRT scanlines** (the same CRT-Lite as in PCEHeroTN)
- A menu with three parts: **Screen** (scanlines, 4:3 bars, overscan, border, sprites per line), **Mixer** (main volume, PSG, CD audio, ADPCM) and **Controller** (2 Buttons / 2 Turbo / 6 Buttons, Turbo Tap)
- USB gamepads through the RP2350

## Fixed on the way

- The sound could disappear after loading a few games in a row
- The picture jumped one line down when you switched scanlines on
- The menu button did not work while the System Card was running

## Not in version 1.0

- SuperGrafx (needs a bigger FPGA)
- The "original" MiSTer colours
- More than two players, mouse
- The FPGA source code: it will be released this month, after some cleaning and fixes (the RP2350 firmware source is in the zip)
