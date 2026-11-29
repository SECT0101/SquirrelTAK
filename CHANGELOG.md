# Changelog

SquirrelTAK versions (the payload in `payloads/library/general/SquirrelTAK`). Newest first.

## 1.0.0
- First release for the Packet Squirrel Mark II, as one `payload`: Bash for the Squirrel commands, with a Python 3 service and a web page written from it.
- Sensor on TAK: a position and status marker (`a-f-G-E-S`) every 60 s for the Squirrel and the device behind it, plus GeoChat send and receive. Chat commands `status`, `where`, `device`, `alerts` and `help`.
- Device guard on the Target port:
  - Device unplugged / back and network cable pulled / restored, read from the Squirrel's switch chip.
  - A different device on the port (MAC swap) and an extra device behind the Squirrel, from the bridge table.
  - Device IP changed, and device silent (optional).
- Traffic watch: learns the device's ports, hosts and clients for 24 hours, then alerts on a new outbound port, a new outbound host (optional), a new client and scanning.
- Packet capture of the Target port to the USB stick on critical alerts.
- Button: 1 tap check-in, 3 taps panic (TAK 911 alert, repeated until cancelled), 3 more taps cancel.
- Manual quarantine (`NETMODE JAIL`) from the web console or with `jail` / `release` in TAK chat from allowed callsigns. The Squirrel stays on TAK while the device is cut off.
- Alerts go to a TAK marker, chat, optional Cloud C² and the LED, with per-type settings, levels and quiet hours. Everything is queued while TAK is unreachable.
- A restart alert after a power cut or reboot, with the downtime.
- Connecting to TAK works like ATAK, in three ways: a connection package; the client certificate and truststore, each with its own password; or enrollment with a TAK username and password. No openssl needed.
- Client certificate expiry shown, with an alert 30 days before.
- Location from your ATAK, a saved site, a manual position or the public IP.
- `NET_MODE` `BRIDGE` (default) or `NAT`, with a warning when the device holds an address from the other mode.
- Web console on port 8484 on every side (Target, Network, VPN), by IP or by hostname (`HOSTNAME`, set in Setup and sent to the router's DHCP). It has a map of TAK contacts and other items, a port check, *Set clock now* and the log, including the log from before the last restart.
- Map tiles come through the Squirrel and are kept on the USB stick, with *Save this area offline* and *Clear saved maps* (the same as BunnyTAK).
- Chat in the web console: click a sender or **Reply** to answer them directly, anyone who has messaged the Squirrel can be messaged back, an unread count on the Chat tab, and delete one message or clear the chat.
- Optional SSH while the payload runs (`SSH_ACCESS`).
