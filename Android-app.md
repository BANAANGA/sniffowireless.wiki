<a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/BANAANGA/sniffowireless-mobile"><img src="https://raw.githubusercontent.com/ImranR98/Obtainium/main/assets/graphics/badge_obtainium.png" height="50" alt="Get it on Obtainium"></a>

[sniffowireless-mobile](https://github.com/BANAANGA/sniffowireless-mobile) is the Android companion. On its own it is a Wi-Fi, Bluetooth, Zigbee and LAN scanner; it can also run as a **remote sensor** that sends everything to this server, where the phone shows up like any Raspberry Pi sensor: on the map, in the device history, in the alerts and on the Sensors page.

- **Install:** the button above opens [Obtainium](https://github.com/ImranR98/Obtainium) on your phone with the app filled in, so it installs and keeps itself updated from the [GitHub releases](https://github.com/BANAANGA/sniffowireless-mobile/releases). Without Obtainium, download the APK from the [latest release](https://github.com/BANAANGA/sniffowireless-mobile/releases/latest). The *Add remote sensor* dialog has the same two links.
- **Connect it:** on the server, **Settings → Sensors → Add remote sensor** and copy the command it shows. In the app, open **Sensor** and tap **Paste from clipboard**: it takes the server address and token from the command.
- **What it captures:** the phone's own Wi-Fi scan and Bluetooth, or more through USB adapters (an MT7921U in monitor mode, a USB Bluetooth dongle, a Zigbee stick). The phone's own radios see less than a USB adapter: Android filters Bluetooth adverts and only reports access points from Wi-Fi scans. See the [app's README](https://github.com/BANAANGA/sniffowireless-mobile#readme) for details.

---
*This page is generated from [`README.md`](https://github.com/BANAANGA/sniffowireless/blob/main/README.md) in the repository. To change it, edit that file.*
