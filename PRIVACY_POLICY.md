# Privacy Policy — LiveFleet Studio

**Effective Date:** December 15, 2026  
**Developer:** KayAyyFit  
**Application:** LiveFleet Studio (`com.livefleet.studio`)  
**Public Web URL:** https://livefleet-feedback.adekunle19.workers.dev/privacy

## 1. Overview
LiveFleet Studio is a local-only fitness studio leaderboard and sensor bridge application. **We do not collect, store, sell, or transmit your personal data to any external server during normal studio operation.**

## 2. Data Processed Locally on Your Device
All sensor telemetry and studio configuration remain strictly on your device:
- **Fitness Equipment Telemetry:** Real-time power (watts), cadence (RPM/SPM), heart rate, calories, distance, and resistance gear levels received via Bluetooth Low Energy (BLE) or USB ANT+ are processed in memory and displayed locally.
- **Studio Settings & Profiles:** Custom bike labels, rider names, FTP targets, and bike hardware locks are saved locally on your device using Android DataStore (`allowBackup` is disabled).
- **Fitness Watch Bridging:** When enabled, the app broadcasts live power, cadence, and speed locally over Bluetooth LE or USB ANT+ to nearby paired fitness watches.

## 3. Why Android Permissions Are Requested
- **Bluetooth (`BLUETOOTH_SCAN`, `BLUETOOTH_CONNECT`, `BLUETOOTH_ADVERTISE`):** Required to discover indoor bikes/ergs, read live GATT telemetry, and optionally bridge metrics to a fitness watch.
- **Location (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`):** Required by the Android operating system for unfiltered passive Bluetooth LE manufacturer-data scanning (such as Keiser M3i broadcasts). **LiveFleet Studio never reads, tracks, or transmits your GPS location.**
- **Foreground Service (`FOREGROUND_SERVICE_CONNECTED_DEVICE`, `FOREGROUND_SERVICE_LOCATION`, `POST_NOTIFICATIONS`):** Keeps active studio class scanning and workout timers running reliably if the screen dims.
- **Internet (`INTERNET`):** Used **only** when you explicitly tap **Submit Feedback** inside **Settings › Support & About › Give Feedback**.

## 4. Optional Feedback, Diagnostic Logs & Security
Diagnostic logs are stored locally in the app's private cache (capped automatically) and are **only** exported, shared, or transmitted when you explicitly tap **Share Log**, **Download Log**, or choose to attach them in the in-app **Give Feedback** form. Any optional feedback or inquiry you submit is transmitted securely in transit over **HTTPS / TLS**.

## 5. Data Retention & Deletion Policy
All studio profiles, bike locks, and local diagnostic logs remain strictly on your device and are deleted immediately if you clear app storage or uninstall LiveFleet Studio. If you choose to submit an optional support or privacy inquiry, only the text and optional contact details you enter are retained in our private support tracker to respond to your request; you may request deletion at any time via our [Privacy & Support Inquiry Form](https://livefleet-feedback.adekunle19.workers.dev/support).

## 6. Third-Party Services, Ads, & Analytics
LiveFleet Studio contains **no** third-party advertising SDKs, **no** crash/analytics trackers, and requires **no** user account or cloud login. We never sell or share user data with third parties.

## 7. Privacy & Support Contact
For privacy questions, data deletion requests, or support inquiries, please use our [Privacy & Support Inquiry Form](https://livefleet-feedback.adekunle19.workers.dev/support) or **Settings › Support & About › Give Feedback** inside the app.
