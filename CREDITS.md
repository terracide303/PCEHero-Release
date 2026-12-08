# Credits

PCEHero is built on the work of many people. Thank you all.

## The PC Engine core

- **Gregory Estrade (Torlus)**: [FPGAPCE](https://github.com/Torlus/FPGAPCE), the original PC Engine in an FPGA that all of this comes from.
- **The MiSTer TurboGrafx16 core** ([MiSTer-devel/TurboGrafx16_MiSTer](https://github.com/MiSTer-devel/TurboGrafx16_MiSTer)): Sorgelig (MiSTer port, Arcade Card), srg320 (the rewritten HuC6280 CPU, the CD-ROM² unit, the CD drive code and more), greyrogue, Kitrinx and dshadoff. We use its CPU, sound chip, CD-ROM² unit, Arcade Card and clock logic.
- **The MiST TurboGrafx16 core** ([mist-devel/TurboGrafx16_FPGA](https://github.com/mist-devel/TurboGrafx16_FPGA)): the MiST developers. We use its video chips (VDC and VCE) and the top level.
- **Alastair M. Robinson ([robinsonb5](https://github.com/robinsonb5))**: his PC Engine SDRAM controller for MiST and his write-ups on [retroramblings.net](https://retroramblings.net/?p=1635) showed us how to feed the PC Engine fast enough from SDRAM on this kind of board.

## Borrowed parts

- **SDRAM controller**: nand2mario (2024) and m1nl (2026), from MiSTle-Dev's [snescore](https://github.com/MiSTle-Dev/snescore). GPL v3. It grew out of the controller of Till Harbaum and Mateusz Nalewajski in [NanoMig](https://github.com/MiSTle-Dev/NanoMig).
- **On-screen menu, SD card and USB input link**: Till Harbaum and the [MiSTle-Dev](https://github.com/MiSTle-Dev) project: [FPGA-Companion](https://github.com/MiSTle-Dev/FPGA-Companion) (Apache 2.0), the FPGA side from [snescore](https://github.com/MiSTle-Dev/snescore) (GPL v3), and the menu display from [MiSTeryNano](https://github.com/MiSTle-Dev/MiSTeryNano) (GPL v3).
- **SD card reader**: WangXuan95, [FPGA-SDcard-Reader](https://github.com/WangXuan95/FPGA-SDcard-Reader) (GPL v3), with writing added by lfantoniosi in [WonderTANG](https://github.com/lfantoniosi/WonderTANG) (BSD 2-Clause).
- **HDMI video and sound**: Sameer Puri, [hdl-util/hdmi](https://github.com/hdl-util/hdmi). MIT / Apache 2.0.

## RP2350 firmware

`fpga_companion_pcehero_rp2350.uf2` is [FPGA-Companion](https://github.com/MiSTle-Dev/FPGA-Companion) by Till Harbaum and MiSTle-Dev, built for the RP2350 with the CD-ROM² drive added. Apache 2.0. The drive code is the CD drive of MiSTer's TurboGrafx16 core (`support/pcecd` of [Main_MiSTer](https://github.com/MiSTer-devel/Main_MiSTer), GPL v3). The source of our firmware is in `PCEHero_RP2350_firmware_source.zip`.

## Scanlines

The CRT-Lite scanline effect is our own (PCEHeroTN / CRTLiteTN), modelled on how a CRT beam spreads.

## Hardware

- The **[Icepi Zero](https://github.com/cheyao/icepi-zero)** FPGA board (cheyao and the Icepi Zero community).
- The **[MiSTle carrier](https://github.com/MiSTle-Dev/Boards/tree/main/icepi_carrier)** board by [MiSTle-Dev](https://github.com/MiSTle-Dev).

## Licences

The full licence texts are in the `licenses` folder.
