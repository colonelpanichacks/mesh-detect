<div align="center">

<pre>
███╗   ███╗███████╗███████╗██╗  ██╗   ██████╗ ███████╗████████╗███████╗ ██████╗████████╗
████╗ ████║██╔════╝██╔════╝██║  ██║   ██╔══██╗██╔════╝╚══██╔══╝██╔════╝██╔════╝╚══██╔══╝
██╔████╔██║█████╗  ███████╗███████║   ██║  ██║█████╗     ██║   █████╗  ██║        ██║   
██║╚██╔╝██║██╔══╝  ╚════██║██╔══██║   ██║  ██║██╔══╝     ██║   ██╔══╝  ██║        ██║   
██║ ╚═╝ ██║███████╗███████║██║  ██║   ██████╔╝███████╗   ██║   ███████╗╚██████╗   ██║   
╚═╝     ╚═╝╚══════╝╚══════╝╚═╝  ╚═╝   ╚═════╝ ╚══════╝   ╚═╝   ╚══════╝ ╚═════╝   ╚═╝   

─────────────────────── l i s t e n   ·   r e l a y   ·   m a p ────────────────────────
</pre>

<img src="board.jpg" alt="The Mesh Detect board: a Heltec V3 and a XIAO ESP32 on one PCB" width="420" />

### Drone and surveillance detection, carried over Meshtastic LoRa

A XIAO ESP32 listens. A Heltec V3 carries what it hears across the mesh.

**[Web Flasher](https://colonelpanichacks.github.io/mesh-detect-recon/flasher/)** &nbsp;&middot;&nbsp; **[Mesh Detect Recon](https://github.com/colonelpanichacks/mesh-detect-recon)** &nbsp;&middot;&nbsp; **[OUI SPY Recon app](https://github.com/colonelpanichacks/oui-spy-recon-app)** &nbsp;&middot;&nbsp; **[Get a board](https://colonelpanic.tech)**

</div>

---

## At a glance

| Part | Details |
|---|---|
| **Listener** | Seeed XIAO ESP32 (S3 or C3): BLE and Wi-Fi |
| **Radio** | Heltec V3 running Meshtastic: LoRa, with its own screen |
| **Link** | The PCB joins them by UART, no wires to add |
| **Detects** | Drone Remote ID, surveillance gear by vendor, new devices nearby |
| **Flash** | In the browser, no toolchain |

---

## Flash it

Plug the XIAO in, open a flasher in Chrome or Edge, and click Connect.

| Flasher | Installs |
|---|---|
| [Mesh Detect Recon](https://colonelpanichacks.github.io/mesh-detect-recon/flasher/) | **Mesh Detect Recon**, the OUI SPY firmware for this board, and the three drone mapper builds |
| [Drone Mesh Mapper](https://colonelpanichacks.github.io/drone-mesh-mapper/flasher/) | **Standard**, **Node Remote** and **Node Home**, for `mesh-mapper.py` |

> **Mesh Detect Recon was updated Jan 1 2027**: a Wi-Fi detector beside the Bluetooth one finds your signatures on 2.4 GHz Wi-Fi, long signature lists sent over the mesh arrive whole, and beeps always end on time. The update before it: its Bluetooth can be shown, hidden or off, set from the app or a home Recon, and a board set as a remote hides by itself unless a phone is paired with it. Before that: Deepwoods (it learns the devices around a quiet place, then says when a new one comes), a switch in the app for each board's wardriving, and one board now shows up as one node. Also steadier Bluetooth, and LoRa sending that works on a quiet mesh. Install it again from its flasher to get it.

> Mapping drones from the field? Flash **Node Remote** on every scanner and **Node Home** on the board plugged into the mapper.

---

## Firmwares

### OUI SPY

| Firmware | What it does | Flash |
|---|---|---|
| [Mesh Detect Recon](https://github.com/colonelpanichacks/mesh-detect-recon) | For the XIAO ESP32-S3. Every OUI SPY mode and drone Remote ID, on the fleet's ESP-NOW mesh and out over Meshtastic. Links to the [OUI SPY Recon app](https://github.com/colonelpanichacks/oui-spy-recon-app) by USB or Bluetooth, or to a Recon by USB. Updates over the air. | [Web](https://colonelpanichacks.github.io/mesh-detect-recon/flasher/) |

### Drone Remote ID

| Firmware | What it does | Flash |
|---|---|---|
| [Drone Mesh Mapper](https://github.com/colonelpanichacks/drone-mesh-mapper) | BLE and Wi-Fi Remote ID, mesh relay, dedup across nodes. Comes with a live map. | [Web](https://colonelpanichacks.github.io/drone-mesh-mapper/flasher/) / PlatformIO |
| [BLE RemoteID to Mesh](https://github.com/colonelpanichacks/BLE-RemoteID-to-mesh) | Bluetooth Remote ID only, over Meshtastic. | PlatformIO |

### Surveillance detection

| Firmware | What it does | Flash |
|---|---|---|
| [BLE/WiFi OUI Detection](https://github.com/colonelpanichacks/Esp32-oui-sniffer) | Watches for surveillance gear by vendor. Web config portal, mesh alerts. | PlatformIO |
| [Deepwoods Device Detection](https://github.com/colonelpanichacks/deepwoods_device_detection) | Learns what is normally around, then alerts on anything new. | Arduino IDE |

---

## Set up the Heltec

In the Meshtastic app, turn on the **Serial** module:

| Setting | Value |
|---|---|
| `serial.enabled` | true |
| `serial.mode` | TEXTMSG |
| `serial.baud` | BAUD_115200 |
| `serial.rxd` | 19 |
| `serial.txd` | 20 |

Then put the primary channel on a **private channel of your own**, with its own key. Every node that should hear it needs the same channel and region. Never send detections on a public channel.

[Meshtastic serial module docs](https://meshtastic.org/docs/configuration/module/serial/)

---

## Wiring

Already on the PCB. Every Mesh Detect firmware uses these pads:

| XIAO | Heltec V3 |
|---|---|
| D4 (GPIO5) TX | pin 19 (RX) |
| D5 (GPIO6) RX | pin 20 (TX) |

---

## Enclosures

| Model | Where | By |
|---|---|---|
| [Mesh Detect Case](https://makerworld.com/en/models/1795881-mesh-detect-case) | MakerWorld | Colonel Panic |
| [Mesh Detect Keychain](https://makerworld.com/en/models/1798841-mesh-detect-keychain) | MakerWorld | Colonel Panic |
| [Modular Mesh Detect Case](https://www.printables.com/model/1623378-modular-mesh-detect-case) | Printables | prestia |
| [SMA Mount](https://www.printables.com/model/1294183-mesh-detect-board-sma-mount) | Printables | Nitekry D Paul |

Made one? Open a PR to add it.

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| No port shows up | Try another cable (charge-only cables show none), then hold **BOOT** while plugging in. |
| Chat alerts on the mesh, nothing on the map | The scanner runs Standard. Flash Node Remote on the scanner and Node Home on the base. |
| Nothing on the mesh | Check the serial settings above, and that both nodes share a channel and region. |
| Mesh Detect Recon sends nothing over LoRa | Type `mdetect` in the app's Console: `"uart":1` means the Heltec is heard. Sending also needs `mdetect lora on`. |

---

<div align="center">

Build guide on [Hackster](https://www.hackster.io/colonelpanic/mesh-detect-549cbe) &nbsp;&middot;&nbsp; Kits and boards at [colonelpanic.tech](https://colonelpanic.tech)

Remote ID work builds on [cemaxecuter / alphafox02](https://github.com/alphafox02/T-Halow). Thanks to [Luke Switzer](https://github.com/lukeswitz/) for ongoing contributions.

For research purposes only. Follow your local laws.

MIT, see [LICENSE](LICENSE)

</div>
