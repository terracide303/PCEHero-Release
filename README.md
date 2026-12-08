# PCEHero — Version 1.0

[![Support me on Ko-fi](https://img.shields.io/badge/Support%20me%20on%20Ko--fi-%E2%98%95-FF5E5B?style=flat&logo=ko-fi&logoColor=white)](https://ko-fi.com/terracide)
*This is free and always will be: no paywall, no catch. I build it in my spare time and don't earn a cent from it. If it saved you an evening or brought your gear back to life, a coffee on [Ko-fi](https://ko-fi.com/terracide) helps me keep going.*

<p align="center">
  <img src="images/rondo_of_blood.jpg" width="49%" alt="Rondo of Blood from CD">
  <img src="images/fatal_fury_special_scanlines.jpg" width="49%" alt="Garou Densetsu Special with the Arcade Card and scanlines">
</p>
<p align="center"><i>Rondo of Blood from CD, with the CD music (left), and Garou Densetsu Special with the Arcade Card and scanlines (right). Photographed from the monitor.</i></p>

PC Engine / TurboGrafx-16 for the **Icepi Zero 45F**. It plays HuCard games, **CD-ROM² games with CD audio**, **Arcade Card** games, and it **saves** your CD games.
It is the big sister of [PCEHeroTN-Beta](https://github.com/terracide303/PCEHeroTN-Beta) (the Tang Nano 20K version).

This is version 1.0, the first release. It works on my board; I would like to know how it does on yours.
**The source code of the FPGA core will be released this month.** It needs some cleaning and a few fixes first. The source of the RP2350 firmware is already here, in the zip. What changed: [CHANGES.md](CHANGES.md).

**Everything is already compiled and ready to use.** You only need two files from this page, the core and the firmware, and you do not have to build anything. Follow *Install* below.

## What you need

- An Icepi Zero 45F on the MiSTle carrier board, with an RP2350 (Pico 2)
- A micro SD card (FAT32)
- A USB gamepad, or two
- A computer to put the two files on the board, with the free tool [openFPGALoader](https://github.com/trabucayre/openFPGALoader) (Windows, Mac or Linux)
- An HDMI screen
- For CD games: **your own System Card file** (see below, I can't give you one)

## Files

| File | What it is |
|---|---|
| `PCEHero_V1.0.bit` | The core, for the Icepi Zero 45F. **Compiled, ready to use** |
| `fpga_companion_pcehero_rp2350.uf2` | Firmware for the RP2350. **Compiled, ready to use. Use this one, not the standard FPGA-Companion** (see below) |
| `PCEHero_RP2350_firmware_source.zip` | The source code of that firmware, with how it is built |

## About the RP2350 firmware

The RP2350 runs [FPGA-Companion](https://github.com/MiSTle-Dev/FPGA-Companion): it reads the SD card and the USB gamepads and shows the menu. The standard FPGA-Companion has no CD-ROM support, so we had to change it: the RP2350 now plays the part of the CD drive and **streams the disc from the SD card to the core**, and it also keeps your saves. Because of that, **this firmware is made for PCEHero only**. If you flash the standard FPGA-Companion, CD games will not work. The source of our firmware is in the zip next to it.

## Install

**0. Download the two files.** Click `PCEHero_V1.0.bit` in the list above and press the download button, then do the same for `fpga_companion_pcehero_rp2350.uf2`. (Or press the green *Code* button → *Download ZIP* to get everything at once.)

**1. The RP2350 firmware (once).**
Unplug the carrier. Hold **SW1** and plug it in at **J2**. A drive called `RP2350` appears.
Copy `fpga_companion_pcehero_rp2350.uf2` onto it. The drive disappears by itself: done.

**2. The core.**
Plug the Icepi into your computer, in the USB-C port next to the HDMI socket, and run:

```
openFPGALoader -b icepi-zero --write-flash PCEHero_V1.0.bit
```

This writes it to the board's flash, so it is still there after you unplug.

**3. Games.**
Put your games on the SD card (see *The SD card* below).

## The SD card

Format the card as FAT32. The menu shows all folders of the card, so you can name them as you like. This is a layout that keeps things easy to find:

```
PCE/                                  <- HuCard games and the System Card
    Super CD-ROM System (Japan) (v3.0).pce
    Raiden.pce
    Aero Blasters.pce
PCE-CD/                               <- CD games, every disc in its own folder
    Rondo of Blood/
        Rondo of Blood.cue
        Rondo of Blood (Track 01).bin
        Rondo of Blood (Track 02).bin
        ...
        Rondo of Blood.sav            <- made by the core when the game saves
    Garou Densetsu 2/
        Garou Densetsu 2.cue
        Garou Densetsu 2.img
        Garou Densetsu 2.sub
```

- A **normal game** is one `.pce` file. A **zip is not read**: unzip it first.
- The **System Card** is also a `.pce` file. Keep it with the games.
- A **CD game** is a `.cue` file with the `.bin` (or `.img`) files it lists. Keep them together in one folder, with the names the `.cue` expects.
- The `.sav` file is made for you, next to the `.cue`. Copy it to keep a backup of your saves.

## Play

Power up: you see colour bars until you pick a game.

**You do not need a keyboard.** Take a USB gamepad (an SNES-style one is perfect) and press **Select and Start together** to open the menu.
Move with the d-pad and use the two main buttons to choose and to go back. The menu button on the carrier board does the same.

**A normal game:** menu → *HuCard / System Card* → pick the `.pce` file.

**A CD game** needs two files: the **System Card** and the game itself.

The System Card is the little program that sits in a real CD-ROM² unit. I can't include it, so you need your own copy.
The best one is the **Super CD-ROM² System Card v3.0 (Japan)**, a 256 KB `.pce` file. If it is in a `.zip`, unzip it first. Put it on the SD card next to your games.

1. Menu → *HuCard / System Card* → pick the System Card. You should see this:

<p align="center">
  <img src="images/super_cd_rom_system_card.jpg" width="60%" alt="The Super CD-ROM2 System Card v3.00 title screen">
</p>

2. Menu → *CD-ROM (.cue)* → pick the game's `.cue` file. The game starts. (If the System Card is still waiting, press Run.)

A disc is a `.cue` file plus the `.bin` or `.img` files it lists, all in one folder. For a CloneCD disc (`.ccd`, `.img`, `.sub`) you need to make a `.cue` first.

**Arcade Card games** (Garou Densetsu 2, Garou Densetsu Special, ...): switch **Arcade Card** on in the menu, then pick the disc. Without it the game shows a message in Japanese. You don't need an extra file for it.

## Saves

CD games can save. Your saves are in a small `.sav` file next to the `.cue`, one for every disc.
The core loads it when you pick the disc and writes it a second after the game changed something.

## The menu

- **Screen**: scanlines, 4:3 bars, overscan, border, sprites per line
- **Mixer**: main volume, PSG, CD audio, ADPCM. Pick one, press up or down. 16 is normal volume
- **Controller**: 2 Buttons, 2 Turbo or 6 Buttons, and Turbo Tap for a second player
- **Arcade Card**, **Reset**

## Gamepads

<p align="center">
  <img src="images/controllers.jpg" width="70%" alt="The original NEC PC Engine pad above and an 8BitDo 2.4G wireless pad below">
</p>
<p align="center"><i>Above: the original wired NEC pad. Below: the 8BitDo 2.4 GHz wireless pad.</i></p>

Any USB gamepad works. A good suggestion if you want one that feels right: the **2.4 GHz wireless pad from 8BitDo** (the one on the bottom of the photo). It is made like the original PC Engine pad and looks exactly the same, only with a few more buttons, and it works perfectly with PCEHero.

A cheap **SNES-style USB pad from AliExpress** works fine too. That is the pad on the picture below, in the turbo section.

## Turbo and 6 buttons

<p align="center">
  <img src="images/gamepad_turbo.png" width="90%" alt="SNES-style USB pad with the turbo buttons marked">
</p>

Menu → **Controller** → **Pad: 2 Turbo**. Then:

- **X**: turbo I (slow)
- **Y**: turbo II (slow)
- **L**: turbo I (fast)
- **R**: turbo II (fast)
- Your normal **I** and **II** buttons: no turbo

It works on both pads (the second one needs **Turbo Tap** switched on).

Menu → **Controller** → **Pad: 6 Buttons** is for the games that use a six-button pad (the Street Fighter II kind): **X, Y, L and R** are then buttons III, IV, V and VI.

## About MiSTle

PCEHero is part of the **[MiSTle-Dev](https://github.com/MiSTle-Dev)** family, the *FPGA Retro Computing Framework* ([wiki](https://github.com/MiSTle-Dev/.github/wiki)). A MiSTle core is an FPGA core plus a small microcontroller that takes care of the SD card, the USB gamepads and the on-screen menu. The same firmware and the same carrier boards are used for many machines. Here are the main places:

- **[MiSTle-Dev on GitHub](https://github.com/MiSTle-Dev)**: all the cores (Amiga, Atari ST, C64, SNES, ZX Spectrum and more)
- **[FPGA-Companion](https://github.com/MiSTle-Dev/FPGA-Companion)**: the microcontroller firmware. Ours is a changed version of it, see above
- **[Boards](https://github.com/MiSTle-Dev/Boards)**: the board designs, including the [Icepi Zero carrier](https://github.com/MiSTle-Dev/Boards/tree/main/icepi_carrier) this core runs on
- **[snescore](https://github.com/MiSTle-Dev/snescore)** and **[MiniMig](https://github.com/MiSTle-Dev/MiniMig)**: the SNES and Amiga cores for the Icepi Zero, our examples for the board
- The FPGA board itself is the **[Icepi Zero](https://github.com/cheyao/icepi-zero)**, an ECP5 board in the shape of a Pi Zero

## Thanks

Lots of people made this possible: see [CREDITS.md](CREDITS.md). Licences are in the `licenses` folder.
