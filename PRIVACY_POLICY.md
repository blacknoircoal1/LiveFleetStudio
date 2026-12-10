# Privacy Policy — LiveFleet Studio

**Effective Date:** December 10, 2026  
**Developer:** KayAyyFit  
**Application:** LiveFleet Studio (`com.livefleet.studio`)

## 1. Overview
LiveFleet Studio is a local-only fitness studio leaderboard and sensor bridge application. **We do not collect, store, sell, or transmit your personal data to any external server.**

## 2. Data Processed Locally on Your Device
All sensor telemetry and studio configuration remain strictly on your device:
- **Fitness Equipment Telemetry:** Real-time power (watts), cadence (RPM/SPM), heart rate, calories, distance, and resistance gear levels received via Bluetooth Low Energy (BLE) or USB ANT+ are processed in memory and displayed locally.
- **Studio Settings & Profiles:** Custom bike labels, rider names, FTP targets, and bike hardware locks are saved locally on your device using Android DataStore (`allowBackup` is disabled).
- **Fitness Watch Bridging:** When enabled, the app broadcasts live power, cadence, and speed locally over Bluetooth LE or USB ANT+ to nearby paired fitness watches.

## 3. Why Android Permissions Are Requested
- **Bluetooth (`BLUETOOTH_SCAN`, `BLUETOOTH_CONNECT`, `BLUETOOTH_ADVERTISE`):** Required to discover indoor bikes/ergs, read live GATT telemetry, and optionally bridge metrics to a fitness watch.
- **Location (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`):** Required by the Android operating system for unfiltered passive Bluetooth LE manufacturer-data scanning (such as Keiser M3i broadcasts). **LiveFleet Studio never reads, tracks, or transmits your GPS location.**
- **Foreground Service (`FOREGROUND_SERVICE_CONNECTED_DEVICE`, `FOREGROUND_SERVICE_LOCATION`, `POST_NOTIFICATIONS`):** Keeps active studio class scanning and workout timers running reliably if the screen dims.

## 4. Diagnostic Logs
Diagnostic logs are stored locally in the app's private cache (capped automatically) and are **only** exported or shared when you explicitly tap **Share Log** or **Download Log** in Settings.

## 5. Third-Party Services, Ads, & Analytics
LiveFleet Studio contains **no** third-party advertising SDKs, **no** crash/analytics trackers, and requires **no** user account or cloud login.

## 6. Contact
For privacy or support inquiries, please open an issue on the [LiveFleet Studio GitHub repository](https://github.com/blacknoircoal1/LiveFleetStudio).
