<div align="center">
  <img src="assets/feature-graphic.png" alt="LiveFleet Studio — Indoor Cycling & Erg Studio Leaderboard" width="100%" />

  <br /><br />

  <img src="assets/icon.png" alt="LiveFleet Studio Icon" width="84" />

  <h1>LiveFleet Studio</h1>
  <p><strong>Real-time indoor cycling &amp; erg studio leaderboard with Bluetooth LE, USB-C ANT+ (30+ bikes), and Fitness Watch Bridging.</strong></p>

  <p>
    <a href="https://play.google.com/store/apps/details?id=com.livefleet.studio">
      <img src="https://img.shields.io/badge/Get_it_on-Google_Play-0F9D58?style=for-the-badge&logo=google-play&logoColor=white" alt="Get it on Google Play" />
    </a>
    <a href="https://livefleet-feedback.adekunle19.workers.dev/privacy">
      <img src="https://img.shields.io/badge/Privacy-Local--Only-1E293B?style=for-the-badge" alt="Local-Only Privacy" />
    </a>
    <a href="https://livefleet-feedback.adekunle19.workers.dev/support">
      <img src="https://img.shields.io/badge/Support-Contact_Developer-0EA5E9?style=for-the-badge" alt="Contact Developer" />
    </a>
  </p>
</div>

---

## Overview

**LiveFleet Studio** (`com.livefleet.studio`) is a local-only Android leaderboard and sensor bridge built for indoor cycling instructors, fitness studios, and home-gym athletes. Connect directly to studio bikes and ergometers over built-in **Bluetooth Low Energy (BLE)** or plug in a **USB-C ANT+ dongle** to track **30+ machines simultaneously** — then project a crisp, zero-clutter leaderboard to any tablet or external big screen.

- **Download:** [Google Play Store (`com.livefleet.studio`)](https://play.google.com/store/apps/details?id=com.livefleet.studio)
- **Privacy Policy:** [PRIVACY_POLICY.md](PRIVACY_POLICY.md) • [Web Version](https://livefleet-feedback.adekunle19.workers.dev/privacy)
- **Terms of Use:** [TERMS_OF_USE.md](TERMS_OF_USE.md) • [Web Version](https://livefleet-feedback.adekunle19.workers.dev/terms)
- **Release Notes:** [CHANGELOG.md](CHANGELOG.md)
- **Support & Inquiries:** [Web Support & Privacy Form](https://livefleet-feedback.adekunle19.workers.dev/support)

---

## App Screenshots

| Live 12-Bike Studio Leaderboard | Supported Fleet Brands | Power Training & Zones |
| :---: | :---: | :---: |
| <img src="assets/screenshots/01-live-leaderboard.jpg" alt="Live 12-Bike Studio Leaderboard" width="240" /> | <img src="assets/screenshots/02-supported-brands.jpg" alt="Supported Fleet Brands" width="240" /> | <img src="assets/screenshots/03-power-zones.jpg" alt="Power Training and Zones" width="240" /> |
| *5-Zone & 7-Zone tiles, Class Average, Instructor VIP highlight* | *Auto-Detect All Brands + per-brand `?` setup guides* | *Default Studio FTP + 5-Zone Coach By Color & 7-Zone Keiser* |

| Bluetooth Scanner & Studio Lock | Multi-Brand Standby View |
| :---: | :---: |
| <img src="assets/screenshots/04-bluetooth-scanner.jpg" alt="Bluetooth Scanner and Studio Lock" width="240" /> | <img src="assets/screenshots/05-scanner-standby.jpg" alt="FTMS Smart Bikes Standby" width="240" /> |
| *Studio Lock (-75 dBm gate), USB ANT+ status & 12-Rider Demo* | *Clean status cards with brand-specific pairing tips* |

---

## Supported Bikes, Ergs & Power Meters

| Brand / Equipment | Wireless Transport | Capacity & Notes |
| :--- | :--- | :--- |
| **Keiser M3i / M3i Studio** | Passive BLE Broadcast | **30+ bikes** simultaneously with zero pairing; **72-gear** Studio colour display (`1–72`). |
| **Concept2 PM5** *(BikeErg, RowErg, SkiErg)* | BLE GATT + USB ANT+ FE-C | 1–6 ergs via BLE (`Connect`), or **10–30+ ergs** via USB ANT+ Group Classes with split pace (`/500m` or `/1000m`) and automatic coast-down/idle detection. |
| **Wattbike** *(Air-Pro, Pro/Trainer, Atom)* | BLE FTMS + USB ANT+ | Dedicated Wattbike console tile with pace (`/1km`), watts, average watts, and kcal/hr. |
| **Stages** *(SC3, SC2, SB20)* | BLE Cycling Power + USB ANT+ | 1–6 bikes via BLE; **30+ bikes** via USB-C ANT+ dongle. |
| **Schwinn** *(Carbon Blue, 4iiii, Echelon2)* | BLE Cycling Power + USB ANT+ | 4iiii cranks connect via BLE or ANT+; MPower Echelon2 consoles connect via USB-C ANT+ dongle. |
| **FTMS Smart Bikes** *(Life Fitness IC5–8, Technogym Skillbike, Matrix CXP/CXM, Body Bike)* | BLE FTMS + USB ANT+ | Matrix CXP requires tapping `FTMS Advertise Control › FTMS Start Advertising` (if unavailable, use a USB-C ANT+ dongle). Matrix CXM transmits group data over ANT+ when enabled in Manager Mode. |
| **Power Pedals & Cranks** *(Favero Assioma, Garmin Rally, Quarq, SRM, PowerTap)* | BLE Cycling Power + USB ANT+ | Direct watts & cadence telemetry in Gauge or Table view. |

---

## Key Studio Coaching Features

- **5-Zone & 7-Zone Power Models:** Classic 5-Zone **Coach By Color** and Keiser's 7-Zone model with customizable Default Studio FTP and per-bike rider overrides.
- **Group FTP Tests & Freestyle Intervals:** 5-minute (`85%`) and 20-minute (`95%`) Group FTP tests with full-screen countdowns, uniform 1-Hz sampling, and session summaries that never overwrite studio bike FTP profiles.
- **Studio Lock & Proximity Gate (`-75 dBm`):** Lock studio bikes to fixed Bike # positions and filter out bikes in adjacent rooms.
- **Instructor Mode:** Pin your bike tile to reserve priority connection slots and remain visible while coaching off the bike.
- **Experimental Fitness Watch Bridging:** Rebroadcast live Watts, Cadence, Speed, and Distance over BLE or USB-C ANT+ so compatible fitness watches can record indoor rides.
- **Privacy-First & Offline-Ready:** Zero user accounts, zero ads, and zero analytics trackers. All sensor data and studio profiles remain strictly on your device.

---

<p align="center">
  <sub>Developed by <strong>KayAyyFit</strong> • Independent application — not affiliated with or endorsed by Keiser, Concept2, Wattbike, Stages, Schwinn, Life Fitness, Technogym, Matrix, or Garmin.</sub>
</p>
