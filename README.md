![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2026.12.0-41BDF5?style=for-the-badge&logo=home-assistant&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-0db7ed?style=for-the-badge&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Zigbee](https://img.shields.io/badge/Zigbee%20%2F%20Matter-EB0443?style=for-the-badge&logo=zigbee&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=for-the-badge&logo=tailscale&logoColor=white)

# Home Assistant Configuration

Personal smart home automation setup powered by [Home Assistant](https://www.home-assistant.io/) (`2026.12.0`), running on Ubuntu Server with Docker, PostgreSQL recorder, and local-first device integrations.

---

## Host & Infrastructure

- **Server:** MLLSE Mini PC (Intel Celeron N3350, 6 GB RAM, 64 GB storage, Wi-Fi, Bluetooth 4.2)
  - *Retired:* Raspberry Pi 4B + 120 GB USB SSD
- **OS & Container Stack:** Ubuntu Server, [CasaOS](https://www.casaos.io/), [Docker](https://www.docker.com/), [Portainer](https://www.portainer.io/)
- **Database:** [PostgreSQL](https://www.postgresql.org/) (`recorder` with 60-day retention and entity/domain exclusions)
- **Remote Access & File Sharing:** [Tailscale](https://tailscale.com/) VPN & Samba Share
- **Backups:** Automated backups to **Google Drive** and **Cloudflare R2**
- **Voice Assistant:** Google Home Nest Mini (2nd Gen) via [Google Assistant](https://www.home-assistant.io/integrations/google_assistant/) & Google Assistant SDK

---

## Devices & Hardware

### Switches, Plugs & Relays
- **Sonoff:** Mini DIY (3-way), RF R2, RF R3, TH16 (Si7016 temp/humidity), POW R2 (energy monitoring), Garage Door ([SonoffLAN](https://github.com/AlexxIT/SonoffLAN))
- **Tuya / BlitzWolf:** BlitzWolf BW-SS5 (2-gang), Tuya Basic Wi-Fi 10A, Tuya Mini Smatrul 10A (local control via `tuya_local`)

### Hubs & Protocols
- **Zigbee:** [ZHA](https://www.home-assistant.io/integrations/zha/) & SONOFF ZBBridge
- **Matter:** Native [Matter](https://www.home-assistant.io/integrations/matter/) integration
- **RF 433 MHz:** SONOFF RF Bridge 433 MHz
- **Bluetooth:** Native Bluetooth & [Xiaomi BLE](https://www.home-assistant.io/integrations/xiaomi_ble/) (LYWSD03MMC temp/humidity monitors)

### Sensors
- SONOFF PIR2 Wireless Infrared Motion Detector
- SONOFF SNZB-02 (Zigbee Temperature & Humidity)
- SONOFF SNZB-04 (Zigbee Door/Window Sensor)
- Xiaomi Mijia LYWSD03MMC (BLE Temperature & Humidity)

### IR Controllers & Lighting
- **Broadlink:** RM4C BestCon EU (2x) ([Broadlink](https://www.home-assistant.io/integrations/broadlink/))
- **Tuya Wi-Fi IR:** Universal IR Controller (`tuya_smart_ir_ac` & `smartir`)
- **LED Strip:** RGBWW 5050 15m HomeMagic ([Flux LED](https://www.home-assistant.io/integrations/flux_led/))

### Cameras, Media & Appliances
- **Cameras:** iCSee PTZ cameras (`icsee_ptz`) with low-latency streaming via **go2rtc (1.10.0)** & **WebRTC**
- **Media & TVs:** [Music Assistant](https://music-assistant.io/), Samsung TV (`samsungtv` & `dlna_dmr`), LG webOS TV (`webostv`), Google Cast (`cast`)
- **Appliances & Energy:** LG ThinQ (`lg_thinq`), Haier/Candy (`addhon`), Xiaomi Vacuum (`xiaomi_vacuum`), FusionSolar+ (`fusionsolarplus`)

---

## Key Integrations

- **[HACS](https://hacs.xyz/):** Community store for custom components & frontend cards
- **[tuya_local](https://github.com/make-all/tuya-local):** Local control for 29+ Tuya Wi-Fi devices without cloud dependency
- **[SonoffLAN](https://github.com/AlexxIT/SonoffLAN):** Local/LAN control for eWeLink/Sonoff devices
- **[WebRTC Camera](https://github.com/AlexxIT/WebRTC) & go2rtc:** Real-time camera streams
- **System Monitoring:** Ubuntu host CPU temperature, APT updates, and reboot-required checks via SSH (`command_line`)

---

## Repository Structure

```text
config/
├── configuration.yaml       # Core configuration and !include mappings
├── automations.yaml         # ~115 automations (modern triggers/actions syntax)
├── scripts.yaml             # 69 reusable scripts
├── secrets.yaml             # Sensitive credentials (git-ignored)
├── extras/                  # Modular configuration files
│   ├── command_line.yaml    # Host SSH monitoring & CPU temperature sensors
│   ├── google_assistant.yaml# Exposed entities for Google Assistant
│   ├── logger.yaml          # Log levels (warning default)
│   ├── notify.yaml          # Mobile app notification groups
│   ├── recorder.yaml        # PostgreSQL config & history exclusions
│   ├── rest.yaml            # REST sensors (e.g., FIPE vehicle data)
│   ├── scenes.yaml          # Scenes
│   ├── sensors.yaml         # Time/date sensors
│   ├── switches.yaml        # Wake-on-LAN & Broadlink IR switches
│   └── template.yaml        # Trigger-based template sensors
├── blueprints/              # Automation blueprints
├── themes/                  # Custom Lovelace themes (dark_teal, draculaish, ios-themes, material_rounded)
└── custom_components/       # HACS & custom integrations (git-ignored)
```

> **Note:** Dashboards are managed in **Storage mode** (`.storage/lovelace*`), and sensitive files (`secrets.yaml`, `extras/SERVICE_ACCOUNT.json`, `.ssh/`, databases, logs, and backups) are excluded via `.gitignore`.
