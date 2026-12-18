# Portable MP3 player

I built an offline music player around an ESP32 and a VS1053B audio decoder. I designed the four-layer board in Altium, assembled it by hand, wrote the playback firmware and printed the two-piece enclosure.

[Watch the player](https://drive.google.com/file/d/1-BPB9EZshVwInmu3_R_qBqkqG8TPMAxt/view?usp=sharing) · [Schematic](Mp3.pdf) · [Design notes](docs/TECHNICAL_DOCS.md)

## Rev 1 hardware

- 60.72 × 86.85 mm PCB with dedicated ground and power planes
- SPI connections to the SD card and VS1053B decoder
- TFT display for track metadata and physical buttons for playback
- USB-C charging through a BQ24074 and a rechargeable lithium cell
- Fusion 360 enclosure with [base](Base.stl) and [lid](Lid.stl) models

## Rev 2 in development

I’m moving decoding and EQ to an STM32U3 and evaluating a separate DAC and headphone amplifier. I plan to compare playback current, frequency response and clipping into a known load. Battery runtime will be reported with the tested cell, screen setting and playback conditions.
