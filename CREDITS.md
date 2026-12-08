# Credits

PCEHero is built on the work of many people. Thank you all.

## The PC Engine core

- **Gregory Estrade (Torlus)**: [FPGAPCE](https://github.com/Torlus/FPGAPCE), the original PC Engine in an FPGA that all of this comes from.
- **The MiSTer TurboGrafx16 core** ([MiSTer-devel/TurboGrafx16_MiSTer](https://github.com/MiSTer-devel/TurboGrafx16_MiSTer)): Sorgelig (MiSTer port, Arcade Card), srg320 (the rewritten HuC6280 CPU, the CD-ROM² unit, the CD drive code), greyrogue, Kitrinx and dshadoff.
- **The MiST TurboGrafx16 core** ([mist-devel/TurboGrafx16_FPGA](https://github.com/mist-devel/TurboGrafx16_FPGA)): the MiST developers. Video chips and the top level.

## Borrowed parts

- **On-screen menu, SD card and USB input link**: Till Harbaum and the [MiSTle-Dev](https://github.com/MiSTle-Dev) project: [FPGA-Companion](https://github.com/MiSTle-Dev/FPGA-Companion).
- **HDMI video and sound**: Sameer Puri, [hdl-util/hdmi](https://github.com/hdl-util/hdmi). MIT / Apache 2.0.
- **SDRAM controller**: from MiSTle-Dev's [snescore](https://github.com/MiSTle-Dev/snescore) and [NanoMig](https://github.com/MiSTle-Dev/NanoMig) (Till Harbaum and Mateusz Nalewajski). GPL v3.

## RP2350 firmware

`fpga_companion_pcehero_rp2350.uf2` is [FPGA-Companion](https://github.com/MiSTle-Dev/FPGA-Companion) by Till Harbaum and MiSTle-Dev, built for the RP2350 with the CD-ROM² drive added. The drive code is the CD drive of MiSTer's TurboGrafx16 core (`support/pcecd` of [Main_MiSTer](https://github.com/MiSTer-devel/Main_MiSTer), GPL v3).

## Scanlines

The CRT-Lite scanline effect is our own (PCEHeroTN / CRTLiteTN), modelled on how a CRT beam spreads.

## Hardware

- The **Icepi Zero** and the **MiSTle carrier** by MiSTle-Dev and the Icepi Zero community.

## Licences

The full licence texts are in the `licenses` folder.
