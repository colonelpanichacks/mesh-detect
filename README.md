<div align="center">

<pre>
   _____                .__      ________          __                 __
  /     \   ____   _____|  |__   \______ \   _____/  |_  ____   _____/  |_
 /  \ /  \_/ __ \ /  ___/  |  \   |    |  \_/ __ \   __\/ __ \_/ ___\   __\
/    Y    \  ___/ \___ \|   Y  \  |    `   \  ___/|  | \  ___/\  \___|  |
\____|__  /\___  >____  >___|  / /_______  /\___  >__|  \___  >\___  >__|
        \/     \/     \/     \/          \/     \/          \/     \/      </pre>

<img src="mesh.png" alt="Mesh-Detect" width="50%" />

### ESP32-S3 + Meshtastic LoRa detection platform

</div>

---

## Get the Hardware

| Where | What |
|---|---|
| [colonelpanic.tech](https://colonelpanic.tech) | Full kits, PCBs, pre-flashed boards |
| [Hackster.io build guide](https://www.hackster.io/colonelpanic/mesh-detect-549cbe) | DIY assembly |

---

## Web Flasher

Plug the board in, open the page in Chrome, Edge, or Opera, hit Connect. No PlatformIO needed.

[colonelpanichacks.github.io/mesh-detect-recon/flasher/](https://colonelpanichacks.github.io/mesh-detect-recon/flasher/)

Four builds in one page:

- **Mesh Detect Recon** - the OUI SPY firmware for this board, from [mesh-detect-recon](https://github.com/colonelpanichacks/mesh-detect-recon). See [Mesh Detect firmware](#mesh-detect-firmware) below.
- **Standard Dualcore** - single detector board, BLE + WiFi Remote-ID. Sends readable chat alerts over the mesh (`Drone: <mac> RSSI:<n> <map link>`, `Pilot: <map link>`) and JSON over USB. The mapper does not plot the mesh chat alerts.
- **Node Mode / Remote** - field detector. Sends JSON over the mesh, tagged with a per-board node_id
- **Node Mode / Home** - base bridge, dedups multi-node hits by drone MAC, forwards to `mesh-mapper.py`

The three drone mapper builds also install from [drone-mesh-mapper's own flasher](https://colonelpanichacks.github.io/drone-mesh-mapper/flasher/).

**Want field detections on the map over LoRa?** Flash Node Mode Remote on every scanner and Node Mode Home on the board plugged into the mapper. Standard is for phone alerts over the mesh, or a single board plugged straight into the mapper over USB.

---

## Mesh Detect firmware

Mesh Detect Recon ([mesh-detect-recon](https://github.com/colonelpanichacks/mesh-detect-recon)) is the OUI SPY firmware, built for this board. It does what an OUI SPY does, and sends it over the mesh.

- **Every OUI SPY mode**, switched from the [OUI SPY Recon app](https://github.com/colonelpanichacks/oui-spy-recon-app).
- **Drone Remote ID.** Bluetooth Remote ID is always on. Wi-Fi Remote ID is off by default (`mdetect wifi on`), because it takes radio time from the mesh.
- **The fleet's ESP-NOW mesh.** It relays every node's detections, with no duplicates and no storms, and adds its own.
- **Meshtastic over the Heltec.** Detections, drones and sensor readings go out over LoRa, and those from a far Recon, OUI SPY or Mesh Detect come back. Sending is off until `mdetect lora on`. Put the Heltec's primary channel on a private channel of your own first, never a public one.
- **Three links, all carrying the same feed:**
  - USB to the app, on a computer or an Android phone over USB-C;
  - USB to an OUI SPY Recon, after `usblink on` on the Recon (the Recon's port gives no power, so the Mesh Detect runs on its own battery or a powered USB-C OTG adapter);
  - Bluetooth to the app (PIN `123456`).

It uses the PCB's wiring: D4 (GPIO5) TX and D5 (GPIO6) RX to the Heltec at 115200, the user LED on GPIO21, and the NeoPixel, where fitted, on GPIO1. The Heltec setup is the same as for every build ([below](#configure-the-mesh-node)). After the first USB install, updates come over the air from the app.

---

## Firmwares

### Drone Remote-ID to Mesh

| Firmware | Notes | Toolchain |
|---|---|---|
| [Drone Mesh Mapper](https://github.com/colonelpanichacks/drone-mesh-mapper) | Dual-core ESP32-S3 / ESP32-C5. BLE + WiFi RID, mesh relay, dedup for multi-node deployments. Bundled with a Flask + Leaflet web app. | [Web Flasher](https://colonelpanichacks.github.io/drone-mesh-mapper/flasher/) or PlatformIO |
| [BLE RemoteID to Mesh](https://github.com/colonelpanichacks/BLE-RemoteID) | BLE-only variant, drone detections over Meshtastic. | PlatformIO |
| [WiFi RemoteID to Mesh](https://github.com/colonelpanichacks/WiFi-RemoteID) | ESP32-C6 dual-core firmwares, both BLE and WiFi RID. | PlatformIO |

### Surveillance Detection

| Firmware | Notes | Toolchain |
|---|---|---|
| [BLE/WiFi OUI Detection](https://github.com/colonelpanichacks/Esp32-oui-sniffer) | Configurable BLE + WiFi surveillance detection. Web UI config portal. Mesh alerts. | PlatformIO |
| [Deepwoods Device Detection](https://github.com/colonelpanichacks/deepwoods_device_detection) | Baselines local WiFi + BT, alerts on new devices. | Arduino IDE |
| [Privacy Version](https://github.com/lukeswitz/esp32-oui-sniffer/blob/Xiao-esp32-c3-serial/meshdetect__privacy.ino) | OUI sniffer with surveillance OUIs baked in, no config. | Arduino IDE |

---

## Configure the Mesh Node

The Heltec V3 (or any Meshtastic receiver) has to run its Serial Module in TEXTMSG mode so it can relay Remote-ID JSON over LoRa. Both ends must share the same Meshtastic channel and region.

The PCB wires XIAO pad **D4 (GPIO5) TX** to Heltec pin 19 (RX) and XIAO pad **D5 (GPIO6) RX** to Heltec pin 20 (TX). Every Mesh Detect firmware uses those pads.

| Setting | Value |
|---|---|
| `serial.enabled` | true |
| `serial.mode` | TEXTMSG |
| `serial.baud` | BAUD_115200 |
| `serial.rxd` | 19 |
| `serial.txd` | 20 |

Docs: [meshtastic.org/docs/configuration/module/serial](https://meshtastic.org/docs/configuration/module/serial/)

![Meshtastic Serial Config](https://github.com/user-attachments/assets/1fee0617-447a-454c-ac78-10243ec7da5c)

---

## 3D Printable Enclosures

| Model | Source | Designer |
|---|---|---|
| [Mesh-Detect Case](https://makerworld.com/en/models/1795881-mesh-detect-case) | MakerWorld | Colonel Panic |
| [Mesh-Detect Keychain](https://makerworld.com/en/models/1798841-mesh-detect-keychain) | MakerWorld | Colonel Panic |
| [Modular Mesh-Detect Case](https://www.printables.com/model/1623378-modular-mesh-detect-case) | Printables | prestia |
| [SMA Mount](https://www.printables.com/model/1294183-mesh-detect-board-sma-mount) | Printables | Nitekry D Paul |

Made an enclosure? PR to add it.

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| Board not detected | Hold **BOOT** while plugging in. |
| Wrong board target | Check the firmware's `platformio.ini` for the exact ESP32 module. |
| Mesh shows chat alerts but nothing on the map | Scanner runs Standard, which sends text. Flash Node Mode Remote on the scanner and Node Mode Home on the base. |
| No mesh traffic | Verify Meshtastic serial settings above and that both nodes share the same channel + region. |
| Mesh Detect sends nothing over LoRa | Type `mdetect` in the app's Console: `"uart":1` means the Heltec is heard. Sending also needs `mdetect lora on`. |

---

## Credits

Remote-ID firmware based on work by [cemaxecuter / alphafox02](https://github.com/alphafox02/T-Halow). Thanks to [Luke Switzer](https://github.com/lukeswitz/) for ongoing contributions.

Enclosures by Colonel Panic, [prestia](https://www.printables.com/model/1623378-modular-mesh-detect-case), and [Nitekry D Paul](https://www.printables.com/model/1294183-mesh-detect-board-sma-mount).

## License

MIT, see [LICENSE](LICENSE).
