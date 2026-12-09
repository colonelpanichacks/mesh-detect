# Mesh Detect web flasher

The browser installer for a Mesh Detect board (XIAO ESP32-S3 plus a Heltec V3), served by GitHub Pages from this folder (`/flasher/`). It runs [ESP Web Tools](https://esphome.github.io/esp-web-tools/) in Chrome or Edge on a computer. The page looks like the OUI SPY flasher.

Four builds:

- **Mesh Detect**, the OUI SPY firmware for this board. Its images are in this folder.
- **Standard**, **Node Remote** and **Node Home** from [drone-mesh-mapper](https://github.com/colonelpanichacks/drone-mesh-mapper). Their manifests and images load from that repo's flasher on the same site.

## Layout

| Path | What it is |
|---|---|
| `index.html` | The page: get the app, pick a build, flash it, set up the Heltec, what comes after, troubleshooting. |
| `manifest.json` | The Mesh Detect build's ESP Web Tools manifest: chip `ESP32-S3`, its four parts and their offsets. |
| `bootloader.bin`, `partitions.bin`, `boot_app0.bin` | Bootloader, partition table (8 MB, two app slots), and the OTA data that boots the first slot. |
| `meshdetect.bin` | The Mesh Detect firmware. |
| `art/` | The header art, with the MESH DETECT title drawn in the same dot-matrix style as the OUI SPY RECON one; the animals; a Recon render. |
| `.nojekyll` | Pages serves the folder as is. |

## Parts (build Dec 9 2026)

| Offset | File | Bytes | sha256 |
|---|---|---|---|
| `0x0` | `bootloader.bin` | 15104 | `1776e4dd896a69d0a5c2e79957b0e2a88aa4129b1381d6478683515a1f6af343` |
| `0x8000` | `partitions.bin` | 3072 | `1d9cca96de0fe07ad7fc0648b9878ddecd9ce565e38b589ad20fea698ed4c80c` |
| `0xe000` | `boot_app0.bin` | 8192 | `f94c5d786a7a8fab06ac5d10e33bf37711a6697636dc037559ea19cc410a17f0` |
| `0x10000` | `meshdetect.bin` | 1854176 | `32fe77b8cb10da44e307b167feb2d5ecd6b05dd399d235f4b019c58127f5e535` |
