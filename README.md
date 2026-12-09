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

## Flash it

Plug the board in, open a flasher in Chrome or Edge, and click Connect. No PlatformIO needed.

| Flasher | What it installs |
|---|---|
| [Mesh Detect Recon](https://colonelpanichacks.github.io/mesh-detect-recon/flasher/) | **Mesh Detect Recon**, the OUI SPY firmware for this board. The same page also offers the three drone mapper builds. |
| [Drone Mesh Mapper](https://colonelpanichacks.github.io/drone-mesh-mapper/flasher/) | **Standard Dualcore**, **Node Mode / Remote** and **Node Mode / Home**, for `mesh-mapper.py`. |

**Want field detections on the map over LoRa?** Flash Node Mode Remote on every scanner and Node Mode Home on the board plugged into the mapper. Standard sends readable chat alerts over the mesh (`Drone: <mac> RSSI:<n> <map link>`) and JSON over USB, so it is for phone alerts, or for a single board plugged straight into the mapper.

---

## Firmwares

### OUI SPY

| Firmware | Notes | Flash |
|---|---|---|
| [Mesh Detect Recon](https://github.com/colonelpanichacks/mesh-detect-recon) | The OUI SPY firmware for this board: every OUI SPY mode and drone Remote ID, on the fleet's ESP-NOW mesh and over the Heltec on Meshtastic. Linked by USB or Bluetooth to the [OUI SPY Recon app](https://github.com/colonelpanichacks/oui-spy-recon-app), or by USB to a Recon. Updates over the air. | [Web Flasher](https://colonelpanichacks.github.io/mesh-detect-recon/flasher/) |

### Drone Remote-ID to Mesh

| Firmware | Notes | Flash |
|---|---|---|
| [Drone Mesh Mapper](https://github.com/colonelpanichacks/drone-mesh-mapper) | Dual-core ESP32-S3 / ESP32-C5. BLE + WiFi Remote ID, mesh relay, dedup for multi-node deployments. Bundled with a Flask + Leaflet web app. | [Web Flasher](https://colonelpanichacks.github.io/drone-mesh-mapper/flasher/) or PlatformIO |
| [BLE RemoteID to Mesh](https://github.com/colonelpanichacks/BLE-RemoteID-to-mesh) | BLE-only variant, drone detections over Meshtastic. | PlatformIO |

### Surveillance Detection

| Firmware | Notes | Flash |
|---|---|---|
| [BLE/WiFi OUI Detection](https://github.com/colonelpanichacks/Esp32-oui-sniffer) | Configurable BLE + WiFi surveillance detection. Web UI config portal. Mesh alerts. | PlatformIO |
| [Deepwoods Device Detection](https://github.com/colonelpanichacks/deepwoods_device_detection) | Baselines local WiFi + BT, alerts on new devices. | Arduino IDE |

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

Put the Heltec's primary channel on a private channel of your own, with its own key. Never send detections on a public channel.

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
| Board not detected | Try another cable (charge-only cables show no port), then hold **BOOT** while plugging in. |
| Wrong board target | Check the firmware's `platformio.ini` for the exact ESP32 module. |
| Mesh shows chat alerts but nothing on the map | Scanner runs Standard, which sends text. Flash Node Mode Remote on the scanner and Node Mode Home on the base. |
| No mesh traffic | Verify Meshtastic serial settings above and that both nodes share the same channel + region. |
| Mesh Detect Recon sends nothing over LoRa | Type `mdetect` in the app's Console: `"uart":1` means the Heltec is heard. Sending also needs `mdetect lora on`. |

---

## Credits

Remote-ID firmware based on work by [cemaxecuter / alphafox02](https://github.com/alphafox02/T-Halow). Thanks to [Luke Switzer](https://github.com/lukeswitz/) for ongoing contributions.

Enclosures by Colonel Panic, [prestia](https://www.printables.com/model/1623378-modular-mesh-detect-case), and [Nitekry D Paul](https://www.printables.com/model/1294183-mesh-detect-board-sma-mount).

## License

MIT, see [LICENSE](LICENSE).
