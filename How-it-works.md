```
 USB Wi-Fi (monitor mode) ──► scapy sniffer + channel hopper ─┐
 USB / onboard Bluetooth ───► raw HCI socket: LE scan + inquiry┤
 Wired interface ───────────► passive capture (ARP, DHCP, DNS…)┤
 USB Zigbee stick ──────────► serial: network scan + capture ──┼─► queue ─► store (SQLite, WAL) ◄── FastAPI ◄── browser UI
 Heltec V3 LoRa receiver ───► serial: packets per band/profile ┤
 Remote sensors ────────────► HTTPS upload of the same data ───┘
```

| Concept | Meaning |
|---|---|
| **Device** | One MAC / Bluetooth address. Types: `ap`, `wifi_client`, `ble`, `bt_classic`. |
| **Visit (presence session)** | A continuous period in which a device was heard. It closes after `WIFI_SESSION_TIMEOUT` / `BT_SESSION_TIMEOUT` seconds of silence. |
| **Connection (assoc session)** | A Wi-Fi client exchanging data with or associating to a specific BSSID. It closes on deauth/disassoc, on timeout, or when the client roams to another BSSID. For Bluetooth it means an ACL/LE link to the sensor's own adapter. |
| **Samples** | Per-device, per-minute frame count and RSSI min/avg/max. These drive the signal charts, the timelines and the heatmaps. |
| **Events** | `new_device`, `arrived`, `left`, `connected`, `disconnected`, `roamed`, `new_probe`, `deauth_broadcast`. |

Modern phones use **randomized MAC addresses** for probe requests and BLE advertising, so one phone can show up as many short-lived entries. These are flagged `rand` in the UI and can be hidden with one click. Presence events for them are suppressed by default (`EVENTS_FOR_RANDOMIZED=0`). When a phone actually connects to a network it normally keeps a stable per-network address, so **connection history stays meaningful**.

---
*This page is generated from [`README.md`](https://github.com/BANAANGA/sniffowireless/blob/main/README.md) in the repository. To change it, edit that file.*
