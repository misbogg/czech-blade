# 🇨🇿 Czech Blade

**Czech Blade** is an open-source multifunctional utility tool (multitool) developed for **ESP32** development boards. It focuses on wireless network analysis, hardware diagnostics, and real-time control, built using the **PlatformIO** ecosystem.

Official Project Hub: [misbo8.cz/projects/czech-blade](https://misbo8.cz/projects/czech-blade)

---

## 🛠️ How to Get Started & Install (Via VS Code)
Currently, the project is in **active development** and can be compiled and uploaded **only using the developer environment.**

1. Clone or download this repository (or grab the latest source ZIP from **Releases**).
2. Open the project folder inside **Visual Studio Code** (make sure you have the **PlatformIO** extension installed).
3. PlatformIO will automatically fetch and configure all required dependencies (`ESPAsyncWebServer`, `ArduinoJson`, `ESP32Ping`) specified in `platformio.ini`.
4. Plug your ESP32 board into your computer using a USB data cable.
5. Click the **Upload** arrow icon in the bottom status bar of VS Code.

*Note for regular users: A simpler, one-click web installation method using binary files (.bin) is planned for future releases!*

---

## 🎛️ Key Features (v1.5 - Design & Language Update)

- 🎨 **Tactical Industrial Interface**
  - High-contrast dark UI with orange accents, subtly rounded cards, monospace technical metrics, and a segmented LED signal meter.
- 🌐 **Bilingual Support (ENG / CZ) & Persistent NVS**
  - English default with instant live Czech language switching via the settings modal.
  - Saves default language selection directly to Flash NVS memory (survives reboots and power cycles).
- 📶 **Network Mode & Connectivity (AP + STA)**
  - Broadcasts its own Access Point (`Czech Blade`, password `12345678`) at `192.168.4.1` while connecting to 2.4 GHz client networks.
  - Non-blocking background latency and online/offline status bar.
- 🔍 **Wi-Fi Scanner & Quick Actions**
  - Scans nearby 2.4 GHz networks with RSSI (dBm), channel, and BSSID details, plus instant **📡 Measure** radar shortcut.
- 🎯 **Geiger Signal Radar**
  - Acoustic and visual signal tracking simulating a radio Geiger counter (tracks target router or client phone signal).
- 📡 **Non-Blocking BLE Beacon Scanner**
  - 3-second active scan for Bluetooth Low Energy beacons, wearables, AirTags, and sensors.
- 🌐 **Ping Connectivity Tester**
  - 12-packet ICMP diagnostic test calculating packet loss and average latency with offline protection.
- ⚙️ **Hardware Indication & Settings**
  - Browser-based AP configuration and GPIO 2 boot LED version signaling (`1x long + 5x short` blinks for v1.5).

---

## 🗺️ Roadmap
- 💻 **v2.0 / v3.0:** Interactive Web Terminal, Telnet Server (Port 23), TAB Auto-Completion, and Power Management.
- 🚀 **v4.0:** Captive Portal, mDNS (`czechblade.local`), Auto-Connect, Deauth Watchdog, and `btop` System Monitor.

---

© 2026 Misbo 8 • Czech Blade Project • [misbo8.cz/projects/czech-blade](https://misbo8.cz/projects/czech-blade)