sniffowireless runs as one Docker container. Every release is published as a ready-made image, so there is nothing to build:

```
ghcr.io/banaanga/sniffowireless
```

The image is public (no login needed) and built for `linux/amd64`, `linux/arm64` and `linux/arm/v7`, so it also runs on a Raspberry Pi with a 64-bit or 32-bit OS.

## What you need

- A Linux host with Docker Engine 20.10 or newer and the compose plugin (`docker compose version` should print a version).
- The radios you want to use, see [Hardware](Hardware). None are needed to look around: [demo mode](#try-it-without-hardware) fills the UI with synthetic data.
- For Wi-Fi: a **dedicated** adapter that supports monitor mode. Monitor mode takes an adapter off its network, so never use the one the host is connected through. [Connecting USB adapters](Connecting-USB-adapters) covers NetworkManager and stable adapter names.

## Which tag

| Tag | What it is | Use it when |
|---|---|---|
| `latest` | The newest release, including point releases such as `32.4` | You want fixes and features as they come out |
| `stable` | The newest whole-number release, such as `32` | You prefer fewer, larger updates |
| `32`, `32.4`, … | One exact release | You want to choose yourself when to move |

The examples below use `latest`. Release notes are under [Releases](https://github.com/BANAANGA/sniffowireless/releases).

## Install with Docker Compose

### 1. Make a folder

```bash
mkdir sniffowireless && cd sniffowireless
```

### 2. Tell it which adapters to use

Find the names of your adapters:

```bash
iw dev                    # Wi-Fi adapters: the "Interface" lines, e.g. wlan1 or wlx00c0ca123456
```

```bash
ls /sys/class/bluetooth   # Bluetooth adapters: hci0, hci1 …
```

```bash
ip -br link               # wired interfaces, for Ethernet monitoring: eth1, enp3s0 …
```

Create a file called `.env` in the folder with the ones you want. Leave a line out, or empty, to switch that radio off:

```ini
WIFI_INTERFACES=wlan1
BT_DEVICES=hci0
TZ=Europe/Amsterdam
```

Do not pick the adapter with an IP address in `ip -br addr`: that is the host's own connection. All other settings are listed under [Configuration](Configuration).

### 3. Start it

Create `compose.yaml` in the same folder:

```yaml
services:
  sniffowireless:
    image: ghcr.io/banaanga/sniffowireless:latest
    container_name: sniffowireless
    restart: unless-stopped
    network_mode: host      # the adapters live in the host's network namespace
    privileged: true        # to switch adapters to monitor mode and open raw Bluetooth sockets
    env_file:
      - path: .env
        required: false
    volumes:
      - ./data:/data        # the database, floor plan and backups: keep this folder
    logging:
      driver: json-file
      options: {max-size: "10m", max-file: "3"}
```

```bash
docker compose up -d
```

```bash
docker compose logs -f
```

The log shows a line such as `Wi-Fi sensor on wlan1` for each adapter. Press Ctrl+C to stop following it; the container keeps running.

### 4. Create the admin account

Open `http://<host>:8080`. The first visit asks you to create the admin account and wants a one-time **setup code**, so that nobody else on your network can claim it first. The code is in the log:

```bash
docker compose logs sniffowireless | grep "setup code"
```

More about logins, roles and two-factor login: [Accounts & access](Accounts-and-access).

## Install with docker run

The same without compose:

```bash
docker run -d --name sniffowireless --restart unless-stopped \
  --network host --privileged \
  -v "$PWD/data:/data" \
  -e WIFI_INTERFACES=wlan1 -e BT_DEVICES=hci0 -e TZ=Europe/Amsterdam \
  ghcr.io/banaanga/sniffowireless:latest
```

```bash
docker logs sniffowireless | grep "setup code"
```

## Try it without hardware

Demo mode fills the UI with 72 hours of synthetic devices and keeps generating more:

```bash
docker run -d --name sniffowireless-demo --network host \
  -e DEMO_MODE=1 -v "$PWD/demo-data:/data" \
  ghcr.io/banaanga/sniffowireless:latest
```

Use a separate data folder for it, as above, so the synthetic devices do not end up in your real database.

## Zigbee sticks and LoRa boards

These are serial devices. Add them to `.env` by their stable path:

```ini
ZIGBEE_DEVICES=/dev/serial/by-id/usb-...
LORA_DEVICES=/dev/serial/by-id/usb-...
LORA_REGION=EU868
```

- With `privileged: true` the container sees the devices that were plugged in when it started. Restart it after plugging one in.
- If the log says the `by-id` path does not exist, use the plain name it points to (`ls -l /dev/serial/by-id/` shows it, for example `/dev/ttyUSB0`).

Details: [Zigbee & 802.15.4](Zigbee-and-802.15.4) and [LoRa](LoRa).

## A different port, or a reverse proxy

- `WEB_PORT=9000` in `.env` moves the web interface to another port.
- For access from outside your own network, put it behind a reverse proxy with HTTPS and set `ALLOWED_HOSTS` and `TRUSTED_PROXIES`; see [Hardening](Hardening) and [Accounts & access](Accounts-and-access).

## Updating

Take a backup first (*Settings → Backup*), then:

```bash
docker compose pull && docker compose up -d
```

With `docker run`: pull the image, remove the container and start it again with the same command. Your data stays in the `data` folder. More, including remote sensors: [Updating](Updating).

## Next steps

- [Using the UI](Using-the-UI): what each page shows.
- [Multiple sensors & the map](Multiple-sensors-and-the-map): add a Raspberry Pi in another room, with the same image.
- [Privacy and the law](Privacy-and-the-law): read this before you monitor anything that is not yours.
- [Other ways to deploy](Other-ways-to-deploy): building from source, Arcane, running with less privilege.
- [Troubleshooting](Troubleshooting) if an adapter does not show up.
