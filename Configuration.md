All settings are environment variables (put them in `.env`).

| Variable | Default | Description |
|---|---|---|
| `WIFI_INTERFACES` | *(empty)* | Comma-separated Wi-Fi adapters to capture on, e.g. `wlan1,wlan2`. Empty disables Wi-Fi. |
| `WIFI_CHANNELS` | `default` | Comma-separated presets and channels (see below). With several adapters the list is split between them, and each channel only goes to adapters that support it. |
| `WIFI_CHANNELS_<iface>` | – | Per-adapter channel list, e.g. `WIFI_CHANNELS_wlan1=1,6,11` or `WIFI_CHANNELS_wlan2=6ghz`. A single channel locks the adapter (no hopping). |
| `WIFI_REGDOMAIN` | – | Two-letter country code applied with `iw reg set` at startup (e.g. `NL`, `US`, `DE`). Usually required for 6 GHz. |
| `WIFI_HOP_INTERVAL` | `0.5` | Seconds spent on each channel. |
| `WIFI_SET_MONITOR` | `1` | Put interfaces in monitor mode automatically. |
| `BT_DEVICES` | *(empty)* | Bluetooth adapters, e.g. `hci0`. Empty disables Bluetooth. |
| `ETH_INTERFACES` | *(empty)* | Wired interfaces to capture on, e.g. `eth1` or `enp3s0`. Empty disables Ethernet capture. |
| `ZIGBEE_DEVICES` | *(empty)* | USB Zigbee sticks, ideally by stable path under `/dev/serial/by-id/`. Empty disables Zigbee / 802.15.4 monitoring. |
| `ZIGBEE_CHANNELS` | all (`11-26`) | Channels to listen on, e.g. `15,20-25`. One channel catches brief traffic best. |
| `ZIGBEE_HOP_INTERVAL` | `2` | Seconds spent on each channel when listening to more than one. |
| `ZIGBEE_SCAN_INTERVAL` | `600` | Seconds between network scans (minimum 30). |
| `ZIGBEE_SNIFF` | `1` | `0` turns passive listening off, leaving only network scans. |
| `LORA_DEVICES` | *(empty)* | Heltec V3 LoRa receivers flashed with `firmware/lora-sniffer`, by stable path under `/dev/serial/by-id/`. Empty disables LoRa monitoring. |
| `LORA_REGION` | `EU868` | `EU868`, `US915` or `ANZ`: picks the default listening profiles. |
| `LORA_PROFILES` | *(region default)* | Profiles to listen on, see [LoRa](LoRa). |
| `LORA_HOP_INTERVAL` | `5` | Seconds spent on each profile when there is more than one (minimum 0.5). |
| `LORA_DECODE_PUBLIC` | `1` | Read messages, positions, node names and telemetry on the public Meshtastic channel (`0` keeps addresses and signal only). Also a switch under **Settings → LoRa bands**. |
| `ETH_PROMISC` | `1` | Put the Ethernet interface in promiscuous mode (needed on a mirror/SPAN port). |
| `LAN_SESSION_TIMEOUT` | `900` | Seconds without traffic before a LAN device counts as offline. |
| `BT_ACTIVE_SCAN` | `1` | Active LE scanning (sends scan requests, which gets device names). `0` is fully passive. |
| `BT_EXTENDED_SCAN` | `1` | Use LE extended scanning (and the Coded PHY) when the adapter supports it, so Bluetooth 5 and 6 advertisements and LE Audio broadcasts are seen. `0` forces the legacy scan commands. |
| `BT_INQUIRY` | `1` | Periodic Bluetooth Classic inquiry (finds *discoverable* classic devices). |
| `BT_INQUIRY_INTERVAL` | `60` | Seconds between inquiries. |
| `BT_RESOLVE_NAMES` | `1` | Ask newly found classic devices for their name. |
| `WIFI_SEQ_LINK` | `0` | Opt-in. Lets the server guess that randomised Wi-Fi addresses whose frame counter carries on are one device (see [Wi-Fi details](Using-the-UI)). It is a heuristic and removes some of the privacy a randomised address gives. |
| `BT_ACTIVE_PROBE` | `1` | Allows the device page's *Read exact version…* button, which connects to a Bluetooth LE device for a few seconds to read its version (see [Bluetooth 5 and 6 adapters](Connecting-USB-adapters#bluetooth-5-and-6-adapters)). `0` removes it; everything else stays passive. |
| `WIFI_SESSION_TIMEOUT` | `300` | Seconds of silence before a Wi-Fi visit or connection is closed. |
| `BT_SESSION_TIMEOUT` | `180` | Same for Bluetooth. |
| `ACTIVE_WINDOW` | `300` | "Active now" window used by the overview cards. |
| `DB_CACHE_MB` | `16` | Page cache SQLite gives each database query (statistics and timeline pages are faster with more). `0` = SQLite's default of 2 MB. |
| `DB_MMAP_MB` | `256` | Size of the memory map over the database file. `0` disables it. Both can be switched off together at runtime in Settings → Performance (for low-memory machines). |
| `RETENTION_DAYS` | `30` | Samples, sessions, events and devices older than this are pruned hourly. Each kind can get its own limit under Settings → Privacy (see [Privacy and the law](Privacy-and-the-law)). |
| `HASH_MACS` | `0` | `1` forces privacy mode on: a full static MAC address is never stored, only a keyed pseudonym (see [Privacy and the law](Privacy-and-the-law)). The interface cannot switch it off. |
| `PRIVACY_KEY` | | The secret for those pseudonyms, instead of the key file `privacy.key` in the data directory. |
| `EVENTS_FOR_RANDOMIZED` | `0` | Also log arrive/leave/new-device events for randomized addresses. |
| `IGNORE_MACS` | – | Comma-separated addresses to ignore completely (the admin can also maintain an ignore list in the UI). |
| `WEB_PORT` | `8080` | HTTP port (on the host, because of host networking). |
| `WEB_HOST` | `0.0.0.0` | Bind address. Use `127.0.0.1` behind a reverse proxy. |
| `RESET_2FA_USER` | – | Remove this user's two-factor login at start (lost phone). Remove the variable afterwards. |
| `WEB_USER` / `WEB_PASSWORD` | – | Admin account created/reset on start. If unset, create it in the browser with the setup code from the log. |
| `AUTH_DISABLED` | `0` | `1` disables login completely (trusted networks only). |
| `ALLOWED_HOSTS` | – | Comma-separated host names/IPs the UI may be reached as (DNS-rebinding protection). Empty = any. |
| `TRUSTED_PROXIES` | `127.0.0.1` | Addresses whose `X-Forwarded-For`/`-Proto`/`-Host` headers are trusted (your reverse proxy); ignored from anyone else. |
| `SNIFFOWIRELESS_MODE` | `server` | `sensor` = capture only and forward to `SERVER_URL` (see [Multiple sensors](Multiple-sensors-and-the-map)). |
| `SERVER_URL` / `SENSOR_TOKEN` | – | Sensor mode: URL of the main sniffowireless server and the token from Settings → Sensors. |
| `DB_PATH` | `/data/sniffowireless.db` | SQLite database location. |
| `DATA_DIR` | folder of `DB_PATH` | Where uploaded files (floor plan) are kept. |
| `TZ` | `UTC` | Container time zone (logs). The UI always shows the viewer's local time. |
| `LOG_LEVEL` | `INFO` | `DEBUG` shows HCI command failures and parse errors. |
| `DEMO_MODE` | `0` | Generate synthetic devices. |
| `DEMO_BACKFILL_HOURS` | `72` | History generated on first demo start. |

**Channel syntax** for `WIFI_CHANNELS` / `WIFI_CHANNELS_<iface>`:

| Token | Meaning |
|---|---|
| `default` | 2.4 GHz 1–13 + 5 GHz 36–48, 149–165 |
| `2.4ghz` (or `2.4`), `5ghz`, `5common` | The whole band / common 5 GHz channels |
| `6ghz` | 6 GHz Preferred Scanning Channels 5, 21, 37 … 229 (15 channels) |
| `6all` | All 59 20-MHz 6 GHz channels (1–233) |
| `all` | 2.4 GHz + all 5 GHz + 6 GHz PSCs |
| `1,6,11`, `36-48` | Channel numbers: 1–14 are 2.4 GHz, higher numbers 5 GHz; ranges keep valid channels only |
| `6g:37`, `6g:1-93` | 6 GHz channels (prefix needed, because 6 GHz reuses numbers 1, 5, 9 …) |

Tokens combine, e.g. `WIFI_CHANNELS=1,6,11,5common,6ghz`. A bare `5` or `6` on its own means the whole 5 / 6 GHz band.

More on the Zigbee and LoRa settings: see the [Zigbee](Zigbee-and-802.15.4) and [LoRa](LoRa) pages.

---
*This page is generated from [`README.md`](https://github.com/BANAANGA/sniffowireless/blob/main/README.md) in the repository. To change it, edit that file.*
