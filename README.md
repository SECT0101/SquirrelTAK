# SquirrelTAK – TAK payload for the Hak5 [Packet Squirrel Mark II](https://hak5.org/products/packet-squirrel-mark-ii)

<p align="center"><img src="docs/logo.png" width="260" alt="SquirrelTAK: the tactical squirrel operator with a Packet Squirrel in his paws and a Pager on his plate carrier"></p>

[![Buy Me a Coffee](https://img.shields.io/badge/Buy_me_a_coffee-support-FFDD00?logo=buymeacoffee&logoColor=black)](https://www.buymeacoffee.com/sect0101)

A community payload that connects the **Hak5 Packet Squirrel Mark II** to the **TAK** ecosystem (ATAK, WinTAK, iTAK, WebTAK, CloudTAK) over Cursor-on-Target. The Squirrel sits inline in front of one critical device (a camera, NVR, door controller or kiosk), shows it on the TAK map, and raises TAK alerts when the device is unplugged, swapped or starts acting strangely.

**The payload is written in Bash + Python for the Packet Squirrel Mark II. It is a community payload and is not supported or guaranteed by Hak5.** See [Legal](#legal).

Also see [PlunderTAK](https://github.com/SECT0101/PlunderTAK) for the Plunder Bug, [CoconutTAK](https://github.com/SECT0101/CoconutTAK) for the WiFi Coconut, [BunnyTAK](https://github.com/SECT0101/BunnyTAK) for the Bash Bunny, [TurtleTAK](https://github.com/SECT0101/TurtleTAK) for the LAN Turtle, [SharkTAKDisplay](https://github.com/SECT0101/SharkTAKDisplay) for the Shark Jack Display, [PineappleTAK](https://github.com/SECT0101/PineappleTAK-MK7) for the WiFi Pineapple and [PagerTAK](https://github.com/SECT0101/PagerTAK) for the WiFi Pineapple Pager. All projects: [tak5.org](https://tak5.org).

---

## On the TAK map

<p align="center"><img src="docs/atak-squirrel.jpg" width="49%" alt="ATAK: SQUIRREL-1 as a sensor marker with alert markers around it, and the alerts in GeoChat (demo data)"> <img src="docs/wintak-squirrel.jpg" width="49%" alt="WinTAK: SQUIRREL-1 with its alert markers and the alerts in chat (demo data)"></p>

ATAK (left) and WinTAK (right): SQUIRREL-1 as a sensor marker, its alert markers around it and the same alerts in GeoChat, ending with a remote quarantine from chat. Real ATAK and WinTAK with demo data.

## Web console

<p align="center"><img src="docs/web-status.jpg" width="49%" alt="SquirrelTAK web console Status tab: TAK connected, the guarded device, the network, the button and quarantine, and the marker remarks (demo data)"> <img src="docs/web-device.jpg" width="49%" alt="SquirrelTAK web console Device tab: the guarded device, its learned normal traffic and other devices seen on the Target port (demo data)"></p>

## Payload

| Payload | Device | Version | Description |
|---|---|---|---|
| [SquirrelTAK](payloads/library/general/SquirrelTAK/) | Packet Squirrel Mark II | 1.0.0 | An inline guard for one device on TAK: a sensor marker with the device's status; alerts when it is unplugged, the network cable is pulled, a different or extra device appears, its IP changes, it uses new ports or hosts, or it starts scanning; packet captures of critical alerts to USB; the button as check-in and 911 panic; manual quarantine from the web console or TAK chat; TAK setup like ATAK (connection package, certificates with their own passwords, or enrollment) with no openssl needed; and a web console on port 8484 on every side. |

## Repository layout

```
payloads/
└── library/
    └── general/
        └── SquirrelTAK/
            ├── payload         # the whole payload: Bash for the Squirrel, with the Python service and web console inside
            └── README.md       # setup, features, alerts, button, LED, settings, files
docs/
├── logo.png                    # SquirrelTAK shield
├── logo-tab.png, patch.png     # the shield with the TAK THE PLANET! tab, and the round patch
├── mascot.png                  # the squirrel on his own
├── web-*.jpg                   # web console screenshots (demo data)
├── atak-squirrel.jpg           # what ATAK users see (demo data)
└── wintak-squirrel.jpg         # what WinTAK users see (demo data)
.github/
├── FUNDING.yml                 # Buy Me a Coffee (Sponsor button)
└── workflows/                  # shellcheck on every push; SquirrelTAK-vX.Y.Z.zip attached to every release
```

Your settings, certificates and the device baseline live on the Squirrel under `/root/squirreltak/`, outside the payload, so updating the payload never touches them.

## Requirements

- Packet Squirrel Mark II (firmware with Python 3; no openssl needed)
- A TAK Server, plus a client certificate for TLS (or enroll on the Squirrel with a TAK username)
- Optional: a USB stick for the log, the offline queue and packet captures

## Legal

Use this payload only on networks you own or are explicitly authorized to monitor. You are responsible for complying with all applicable laws and policies. This project is not affiliated with or endorsed by Hak5 or the TAK Product Center.

## License

[GPL-3.0](LICENSE). Leaflet is bundled under BSD-2-Clause; see [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt).
