A self-hosted radio monitor that runs as a single Docker container: **Wi-Fi, Bluetooth, Ethernet, Zigbee and LoRa**. It works like a small Kismet, with one difference: it is built to track **how devices connect over time**. It records which Wi-Fi client was associated with which access point and when, and when phones, wearables and other Bluetooth devices come into and leave range. You drill into all of it from a dark, minimal web UI.

- **Wi-Fi:** passive monitor-mode capture with channel hopping over 2.4, 5 and **6 GHz (Wi-Fi 6E/7)**, on one or more USB adapters
- **Bluetooth:** BLE advertising (including Bluetooth 5/6 extended and LE Audio broadcasts) plus Classic inquiry, over a raw HCI socket
- **Ethernet / LAN:** passive capture; finds devices through ARP, DHCP, mDNS, SSDP and LLDP, and catches rogue DHCP servers and ARP spoofing
- **Zigbee / IEEE 802.15.4:** network scans and (with the right stick) passive listening, with channel interference
- **LoRa:** Meshtastic, MeshCore and LoRaWAN traffic from a receive-only Heltec V3, including the public Meshtastic channel's messages and positions
- **Connectivity history:** presence sessions, Wi-Fi client→AP connections (roaming, deauths) and Bluetooth links, for every device
- **Device identification:** brand, model, type, OS and age from passive evidence, each result with its confidence
- **Alerts and security monitoring:** watched or unknown devices, evil twins, deauth floods, KARMA access points, unknown trackers, interference and DFS radar, delivered via ntfy, Telegram, Discord, webhooks or email
- **Several sensors and a map:** remote Raspberry Pi sensors forward to one server; each device gets a room and a position on your floor plan. Channels and bands of every sensor are set from the web UI.
- **Operations:** login with admin/viewer roles, API tokens, backups and restore, a Prometheus endpoint with a Grafana dashboard, CSV export and a JSON API
- **Demo mode** to try the UI without any radios

![Overview](https://raw.githubusercontent.com/BANAANGA/sniffowireless/main/docs/screenshots/overview.png)

*The screenshot uses the built-in demo mode; all devices are synthetic.*

## Start here

| | |
|---|---|
| **[Installation](https://github.com/BANAANGA/sniffowireless/blob/main/Installation)** | Run the published image with Docker: adapters, first sign-in, demo mode |
| [Hardware](https://github.com/BANAANGA/sniffowireless/blob/main/Hardware) | Which Wi-Fi, Bluetooth, Zigbee and LoRa hardware works |
| [Connecting USB adapters](https://github.com/BANAANGA/sniffowireless/blob/main/Connecting-USB-adapters) | Monitor mode, NetworkManager, stable adapter names |
| [Configuration](https://github.com/BANAANGA/sniffowireless/blob/main/Configuration) | Every environment variable |
| [Updating](https://github.com/BANAANGA/sniffowireless/blob/main/Updating) | The server and the remote sensors |

## Using it

| | |
|---|---|
| [Using the UI](https://github.com/BANAANGA/sniffowireless/blob/main/Using-the-UI) | Pages, tables, appearance, networks, labels, groups and the watch list |
| [Device identification](https://github.com/BANAANGA/sniffowireless/blob/main/Device-identification) | How brand, model and type are worked out |
| [People nearby](https://github.com/BANAANGA/sniffowireless/blob/main/People-nearby) | The estimate of how many people are in range, and its limits |
| [Alerts & notifications](https://github.com/BANAANGA/sniffowireless/blob/main/Alerts-and-notifications) | Rules, channels, unusual-activity events, the scheduled report |
| [Security monitoring](https://github.com/BANAANGA/sniffowireless/blob/main/Security-monitoring) | Evil twins, deauth floods, trackers, interference, DFS radar |
| [Accounts & access](https://github.com/BANAANGA/sniffowireless/blob/main/Accounts-and-access) | Logins, roles, two-factor login, API tokens |

## Radios

| | |
|---|---|
| [Ethernet monitoring](https://github.com/BANAANGA/sniffowireless/blob/main/Ethernet-monitoring) | Where to plug it in and what it learns |
| [Zigbee & 802.15.4](https://github.com/BANAANGA/sniffowireless/blob/main/Zigbee-and-802.15.4) | Sticks, scanning, passive listening, Thread |
| [LoRa](https://github.com/BANAANGA/sniffowireless/blob/main/LoRa) | Meshtastic, MeshCore, LoRaWAN, the receiver firmware |
| [Multiple sensors & the map](https://github.com/BANAANGA/sniffowireless/blob/main/Multiple-sensors-and-the-map) | Remote sensors, floor plan, Wi-Fi channels from the UI |

## Running it

| | |
|---|---|
| [Other ways to deploy](https://github.com/BANAANGA/sniffowireless/blob/main/Other-ways-to-deploy) | Building from source, Arcane, running with less privilege |
| [Backup & restore](https://github.com/BANAANGA/sniffowireless/blob/main/Backup-and-restore) | Manual and scheduled backups, restoring |
| [Privacy and the law](https://github.com/BANAANGA/sniffowireless/blob/main/Privacy-and-the-law) | Hashed MAC storage, retention, good practice |
| [Hardening](https://github.com/BANAANGA/sniffowireless/blob/main/Hardening) | What protects the application and what to set on your side |
| [Prometheus & Grafana](https://github.com/BANAANGA/sniffowireless/blob/main/Prometheus-and-Grafana) | Metrics and the ready-made dashboard |
| [API](https://github.com/BANAANGA/sniffowireless/blob/main/API) | The JSON API and exports |
| [Frame recording & replay](https://github.com/BANAANGA/sniffowireless/blob/main/Frame-recording-and-replay) | Record what the radios hear and run it through the parsers |
| [How it works](https://github.com/BANAANGA/sniffowireless/blob/main/How-it-works) | The pieces and the terms used in the UI |
| [Troubleshooting](https://github.com/BANAANGA/sniffowireless/blob/main/Troubleshooting) | Symptoms and fixes |

---
*These pages are generated from the `README.md` and `docs/` of the [repository](https://github.com/BANAANGA/sniffowireless), which stay the source. Release notes are under [Releases](https://github.com/BANAANGA/sniffowireless/releases).*
