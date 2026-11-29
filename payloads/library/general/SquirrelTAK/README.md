# SquirrelTAK

<p align="center"><img src="../../../../docs/logo.png" width="260" alt="SquirrelTAK"></p>

Puts the **Hak5 Packet Squirrel Mark II** on **TAK** (ATAK, WinTAK, iTAK, WebTAK, CloudTAK) as an inline guard for one device.

Put the Squirrel between a critical device (a gate camera, NVR, door controller or kiosk) and its network jack. It shows up on the map as a sensor with the device's status in the marker. It raises TAK alerts when the device is unplugged, swapped for another one or starts acting strangely. You can cut the device off from the network from the web console or TAK chat.

> Use SquirrelTAK only on networks you own or are authorized to monitor. It is a community payload and is not supported by Hak5.

## Features

| Feature | What it does |
|---|---|
| **Sensor on TAK** | Every `SA_INTERVAL` seconds (default 60), sends a CoT marker (`a-f-G-E-S`, team color `TEAM`). Its remarks show the device, its link and MAC, when it was last seen, its traffic, the network port and uplink, VPN, location source and Squirrel health. If reports stop, the marker goes stale, so a dead or unplugged Squirrel shows on the map. |
| **Device guard** | Learns the device on the **Target** port (or set `DEVICE_MAC`). Alerts: **device unplugged / back**, **network cable pulled / restored**, **a different device on the port** (MAC swap), **an extra device behind the Squirrel** (a switch or second device added), **device IP changed**, and optionally **device silent** for `SILENT_MINUTES`. Link changes are read from the Squirrel's switch chip, so they are real cable events. |
| **Traffic watch** | For `LEARN_HOURS` (24) after the device is learned, records the ports and hosts it uses and the clients that connect to it. After that: **new outbound port**, **new outbound host** (off by default), **new client connecting to the device**, and **device scanning** (connections to `SCAN_THRESHOLD` new hosts or ports in 60 s). *Accept as normal now* and *Learn again* are in the Device tab. |
| **Packet capture** | On critical alerts (swap, extra device, scanning, odd port, new client) a 120 s capture of the Target port is saved to the USB stick under `captures/`, named after the alert. Old captures are deleted past `CAPTURE_MAX_MB`. No stick, no capture: the alert says so. |
| **Button** | **1 tap** = check-in to TAK. **3 quick taps** = panic: a TAK 911 alert at the Squirrel's position, repeated until cancelled. **3 more taps** = cancel. Do not hold the button: 5 seconds reboots the Squirrel. |
| **Quarantine** | Manual only. *Quarantine device* in the web console, or `jail` / `release` sent to the Squirrel in TAK chat from callsigns in `JAIL_FROM`. The Squirrel switches to `NETMODE JAIL`: the device is cut off, and the Squirrel stays on TAK. A quarantine survives a reboot until it's released. |
| **Where alerts go** | A marker next to the Squirrel, a line to All Chat Rooms (or `ALERT_TO`), optionally Cloud C² (`C2_NOTIFY`), and an LED flash. If TAK can't be reached, alerts and chat are **queued** and sent when it's back. |
| **Alert settings** | In the Alerts tab: turn each alert type on or off, choose the lowest level that gets a map marker and a chat line, who alerts go to (All Chat Rooms or one callsign), and set quiet hours (for example `22-06`). In quiet hours there are no chat lines or LED flashes, but critical alerts can still go out. |
| **Restart alert** | After a power cut or reboot, a *SQUIRREL-1 restarted* alert says whether power was lost or only the service restarted, and roughly how long it was down. |
| **GeoChat** | Send to All Chat Rooms or one person from the web console, and read incoming chat, with an unread count on the Chat tab. Click a sender's name or **Reply** to answer them directly; anyone who has messaged the Squirrel stays in the list, CloudTAK users too. Delete one message, or clear the chat. Anyone can direct-message the Squirrel `status`, `where`, `device`, `alerts` or `help` for a reply (`CHAT_COMMANDS_FROM` limits who). |
| **Certificate expiry** | Shows when the client certificate expires, and alerts `CERT_WARN_DAYS` (30) days before. |
| **Web console** | Status, Device, Map, Chat, Alerts, Settings and Setup on port **8484**, on every side: Target, Network and VPN, by hostname or IP. Password protected. The map shows TAK contacts and other items with range and bearing from the Squirrel. Map tiles (USGS Topo, Imagery, Imagery + Topo, or OpenStreetMap) come through the Squirrel and are kept on the USB stick, and *Save this area offline* stores an area ahead of time. |
| **Hostname** | The Squirrel gives the router's DHCP its name (`HOSTNAME`, set in Setup; blank keeps the Squirrel's current name), so `http://<name>:8484` works where the router registers DHCP names. |
| **Setup tools** | *Port check* (switch, links and a short capture on each side, saved to the Squirrel), *Test connection*, *Set clock now* (the Squirrel has no battery clock), the log, and the log from before the last restart. |

## Screenshots

Web console, with demo data.

| Status | Device |
|---|---|
| <img src="../../../../docs/web-status.jpg" width="420" alt="Status tab"> | <img src="../../../../docs/web-device.jpg" width="420" alt="Device tab"> |
| **Map** | **Alerts** |
| <img src="../../../../docs/web-map.jpg" width="420" alt="Map tab"> | <img src="../../../../docs/web-alerts.jpg" width="420" alt="Alerts tab"> |
| **Chat** | **Setup** |
| <img src="../../../../docs/web-chat.jpg" width="420" alt="Chat tab"> | <img src="../../../../docs/web-setup.jpg" width="420" alt="Setup tab"> |

## Setup

1. In Arming mode, copy `payload` to a switch folder, for example `/root/payloads/switch1/payload`.
2. Cable it inline: the **Network** port to the wall jack or switch, the **Target** port to the device. Move the switch to that position and power-cycle the Squirrel.
3. The first run creates `/root/squirreltak/` with `default.cfg` and `certs/`. The web console's **first password** is in `/root/squirreltak/web-password.txt` (and on the USB stick if one is attached). To choose your own, set `WEB_PASSWORD` in `default.cfg` before the first run; it is hashed and cleared from the file on start.
4. Open `http://<squirrel>:8484` from either side of the Squirrel or over a VPN, by its IP or its hostname, and sign in.
5. In **Setup > TAK Server connection**, pick one of three ways, the same as ATAK:
   - **Connection package**: the `.zip` from your TAK admin. The server, port, protocol and both certificates are imported, using the passwords stored in the package.
   - **Certificates**: the server address, port and protocol, then the **client certificate** (`.p12`) with **its password** and the **truststore** (`.p12`) with **its own password**. Both default to `atakatak`.
   - **Enroll**: your TAK username and password. The Squirrel makes its own key and gets a certificate from the server (port 8446).

   **No openssl needed.** SquirrelTAK reads `.p12` files itself and makes enrollment keys in Python. You can also copy a `.zip`, `.p12` or `client.pem` / `ca.pem` into `/root/squirreltak/certs/`.
6. Set the location (the Squirrel has no GPS) and name the device in the **Device** tab.

Running the payload again restarts the service with that version. The service and web page in `/root/squirreltak/app/` are rewritten from `payload` on every run, and your settings, certificates and the device baseline are kept.

**Network mode.** `NET_MODE: BRIDGE` (default) keeps the device on your network with its own address. `NAT` puts it behind the Squirrel on `172.16.32.x`. If the Status page says the device has an address from the wrong mode (for example a `172.16.32.x` address left over from Arming mode), renew its DHCP lease or power-cycle it.

**SSH.** The Squirrel normally has SSH only in Arming mode. Turn on *SSH while the payload runs* in Setup (`SSH_ACCESS: 1`) to keep it on from both sides.

**Remote access.** The Squirrel's firmware includes WireGuard. With a tunnel up, SquirrelTAK shows its status on the Status page and in the marker, and the web console and the TAK connection work through it, with no ports opened at the site.

## Location

The Squirrel has no GPS. In `auto` mode SquirrelTAK uses the first of these that works:

1. **Anchor to my ATAK**: your phone's position from the TAK Server (`MY_ATAK`), while it's newer than 30 minutes.
2. A **saved site** (`SITE`). Set one in Setup or by clicking the web map.
3. A **manual** lat/lon.
4. **Public IP** location, city level only. The marker gets a 25 km CE so TAK shows it's rough.

Pick a **primary source** in Setup > Location to put it first; the rest stay as fallback in the same order.

## LED

| LED | Meaning |
|---|---|
| Magenta solid | Starting |
| Yellow double | Connecting to TAK |
| Green single | On TAK |
| Red slow | Setup needed: no server or certificate |
| Cyan inverse (60 s) | Warning alert |
| Red fast (60 s) | Critical alert |
| Magenta slow | Device quarantined |
| Red very fast | 911 alert on |

Set `LED: 0` to keep the LED dark.

## Settings

Every setting is in `/root/squirreltak/default.cfg` as `KEY: value`. Change them in the web console's **Settings** tab or over SSH.

| Key | Default | |
|---|---|---|
| `TAK_HOST` / `TAK_PROTO` / `TAK_PORT` | `takserver.example.com` / `tls` / `8089` | Placeholder, set by the connection package. `tls` (client certificate), `tcp` or `udp` (send only) |
| `TAK_VERIFY_HOST` | `0` | `1` = also check the server name against its certificate |
| `CLIENT_PASSWORD` / `CA_PASSWORD` | `atakatak` | Client certificate and truststore passwords (set for you when you import) |
| `ENROLL_PORT` / `API_PORT` | `8446` / `8443` | Enrollment, and the API port used to read the time for *Set clock now* |
| `CALLSIGN` | `SQUIRREL-1` | Name on the map |
| `UID` | | Blank = made once from the device |
| `TEAM` / `ROLE` / `COT_TYPE` | `Cyan` / `Team Member` / `a-f-G-E-S` | Marker color, role and type |
| `SA_INTERVAL` | `60` | Seconds between reports |
| `DEVICE_NAME` | | What sits behind the Squirrel, used in alerts |
| `DEVICE_MAC` | | Blank = learn the first device seen on the Target port |
| `NET_MODE` | `BRIDGE` | `BRIDGE` (the device keeps its own IP) or `NAT` (the Squirrel hands out 172.16.32.x) |
| `TARGET_IFACE` / `NETWORK_IFACE` | `eth1` / `eth0` | Target port (device side) and Network port (wall side) |
| `SWITCH_PORT_ETH1` / `SWITCH_PORT_ETH0` | | Switch-chip ports of the two jacks (blank = worked out from the VLANs) |
| `LEARN_HOURS` | `24` | How long traffic is learned as normal |
| `WATCH_INBOUND` | `1` | Also learn and alert on new hosts connecting to the device |
| `SCAN_THRESHOLD` | `40` | New hosts or ports in 60 s that count as scanning |
| `SILENT_MINUTES` | `0` | Alert when the device sends nothing this long (0 = off) |
| `CAPTURE_ON_ALERT` / `CAPTURE_SECONDS` / `CAPTURE_MAX_MB` | `1` / `120` / `200` | Packet captures to USB on critical alerts (oldest deleted first) |
| `ALERTS_ON` | all types | Alert types that are raised: `unplug`, `netlink`, `mac_swap`, `extra`, `ip_change`, `odd_port`, `inbound`, `scan`, `silent`, `jail`, `button`, `restart`, `uplink`, `cert` |
| `ALERT_MARKER` / `MARKER_MIN_LEVEL` | `1` / `warning` | Alert markers on the map, and the lowest level that gets one |
| `ALERT_CHAT` / `CHAT_MIN_LEVEL` | `1` / `info` | Alert lines in chat, and the lowest level that gets one |
| `ALERT_TO` | | Blank = All Chat Rooms, or one callsign |
| `QUIET_HOURS` / `QUIET_CRITICAL` | / `1` | For example `22-06`: no chat lines or LED flashes then (still logged and marked); `1` = critical alerts still go out |
| `ALERT_STALE_HOURS` | `12` | How long alert markers stay on the map |
| `UPLINK_WATCH` / `UPLINK_GRACE` | `1` / `120` | Alert when the TAK link is down longer than this many seconds |
| `CERT_WARN_DAYS` | `30` | Days of warning before the certificate expires |
| `C2_NOTIFY` | `0` | Also send alerts as Cloud C² notifications |
| `BUTTON` / `CHECKIN_TEXT` | `1` / `Check-in: all OK` | Button check-in and panic |
| `LOC_MODE` | `auto` | Primary location source: `auto`, `atak`, `site`, `manual` or `ip` |
| `MY_ATAK` / `ANCHOR_MAX_AGE` | / `1800` | Your ATAK callsign, and how old (s) its position may be |
| `SITE`, `MANUAL_LAT`, `MANUAL_LON` | | Saved site and manual position |
| `IPGEO` / `IPGEO_URL` | `1` / `https://ipinfo.io/json` | Rough position from the public IP (last location source) |
| `PUBLIC_IP` | `1` | Look up the public IP and ISP for the Status page |
| `MAP_SOURCE` / `TILE_CACHE_MB` | `usgs_topo` / `300` | Web map and how much of it is kept on the USB stick (20 MB in RAM without one) |
| `TILE_MAX_DOWNLOAD` | `20000` | Most tiles one *Save this area offline* may fetch |
| `HOSTNAME` | | The Squirrel's name for the router's DHCP, used when the payload next starts (blank = keep the current name) |
| `CLOCK_SYNC` | `1` | *Set clock now* reads the time from the TAK Server or the web |
| `LED` | `1` | `0` keeps the LED dark |
| `SSH_ACCESS` | `0` | SSH while the payload runs |
| `CHAT_COMMANDS` / `CHAT_COMMANDS_FROM` | `1` / | Answer `status`, `where`, `device`, `alerts`, `help`; blank = anyone, or a comma list of callsigns |
| `JAIL_FROM` | | Callsigns allowed to send `jail` / `release` (blank = web console only) |
| `WEB` / `WEB_PORT` / `WEB_BIND` | `1` / `8484` / `0.0.0.0` | Web console on every side (Target, Network, VPN) |
| `WEB_PASSWORD` | | Set a web password here; it is hashed into `WEB_PASS_HASH` and cleared on the next start |

## Files

| Path | |
|---|---|
| `/root/squirreltak/default.cfg` | Settings |
| `/root/squirreltak/certs/` | TAK certificates and connection packages. Never share them. |
| `/root/squirreltak/baseline.json` | The device's MAC, IP, name and normal traffic |
| `/root/squirreltak/state.json` | Alerts, chat, quarantine and panic state |
| `/usb/squirreltak/` | `squirreltak.log`, the offline queue, `captures/` and saved maps (`tiles/`) when a USB stick is attached |
| `/tmp/squirreltak/` | The log without a USB stick. The last 100 lines are also kept in `/root/squirreltak/last-log.txt` through a reboot. |
| `/root/squirreltak/port-check.txt` | The last port check |
| `/root/squirreltak/app/` | The service and web page, rewritten on every run |

## Credits

The web map uses [Leaflet](https://leafletjs.com) (BSD-2-Clause), bundled in the payload. USGS map tiles are from The National Map.

## Requirements

- Packet Squirrel Mark II with Python 3. `openssl` is **not** needed.
- A network path to your TAK Server through the Network port, or a VPN.
- Optional: a USB stick for the log, the offline queue and packet captures.
