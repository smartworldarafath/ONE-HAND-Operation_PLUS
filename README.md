<div align="center">

<img src="assets/app_icon.png" width="112" alt="One Hand Operation+" />

<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/badges/title-dark.svg" />
    <img src="assets/badges/title-light.svg" alt="One Hand Operation+" />
  </picture>
</h1>

<a href="#overview"><img src="assets/badges/badge-goodlock.svg" alt="Good Lock One UI" /></a>
<a href="#compatibility-and-limits"><img src="assets/badges/badge-android.svg" alt="Android 14 to 16+" /></a>
<a href="#setup-and-permissions"><img src="assets/badges/badge-noroot.svg" alt="Root Not Required" /></a>
<a href="#how-every-feature-works"><img src="assets/badges/badge-gestures.svg" alt="12+ Edge Gestures" /></a>
<a href="#how-every-feature-works"><img src="assets/badges/badge-tools.svg" alt="Quick Tools Panel" /></a>

<p align="center">
  <a href="https://github.com/smartworldarafath/ONE-HAND-Operation_PLUS/releases"><img src="https://img.shields.io/github/downloads/smartworldarafath/ONE-HAND-Operation_PLUS/total?style=for-the-badge&logo=github&color=0ea5e9&label=Downloads" alt="Total Downloads" /></a>
  <a href="https://github.com/smartworldarafath/ONE-HAND-Operation_PLUS/graphs/traffic"><img src="https://raw.githubusercontent.com/smartworldarafath/smartworldarafath/main/assets/visits/ONE-HAND-Operation_PLUS.svg" alt="Total Visits" /></a>
  <a href="https://github.com/smartworldarafath/ONE-HAND-Operation_PLUS/watchers"><img src="https://img.shields.io/github/watchers/smartworldarafath/ONE-HAND-Operation_PLUS?style=for-the-badge&logo=github&color=10b981&label=Watching" alt="Watching" /></a>
</p>

</div>

<br />

<img src="assets/banner-overview.png" alt="One Hand Operation+ dual edge gestures and Quick Tools showcase" width="100%" />

<br />

<div align="center">

### 🛠️ Languages & Tech Stack

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/smartworldarafath/smartworldarafath/main/assets/readme/dark/pill-java.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/smartworldarafath/smartworldarafath/main/assets/readme/light/pill-java.svg" />
    <img src="https://raw.githubusercontent.com/smartworldarafath/smartworldarafath/main/assets/readme/dark/pill-java.svg" alt="Java" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/smartworldarafath/smartworldarafath/main/assets/readme/dark/pill-python.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/smartworldarafath/smartworldarafath/main/assets/readme/light/pill-python.svg" />
    <img src="https://raw.githubusercontent.com/smartworldarafath/smartworldarafath/main/assets/readme/dark/pill-python.svg" alt="Python" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/smartworldarafath/smartworldarafath/main/assets/readme/dark/pill-powershell.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/smartworldarafath/smartworldarafath/main/assets/readme/light/pill-powershell.svg" />
    <img src="https://raw.githubusercontent.com/smartworldarafath/smartworldarafath/main/assets/readme/dark/pill-powershell.svg" alt="PowerShell" />
  </picture>
</p>

</div>

## Overview

**One Hand Operation+** (`v9.4.23.0`) is ported from **Samsung Good Lock / One UI** and engineered to run across **all non-Samsung Android 14–16+ devices** without requiring root access.

Samsung's original gesture utility relies on system-signed input injection permissions, One UI blur effects, and proprietary graphics sprites that fail on AOSP, Pixel, OriginOS, HyperOS, and ColorOS ROMs. This port replaces those missing platform layers with Accessibility-based edge overlays, **500ms deliberate-tap pass-through**, decoded vector icons, and full **Quick Tools** system controls.

---

## Highlights

<table>
<tr>
<td width="33%" valign="top">

### Dual Edge Gesture Handles
- Independent Left & Right handles with configurable height and width
- 6 gestures per side: short & long straight, diagonal up, diagonal down
- Runs in Accessibility overlay elevation above apps and system bars

</td>
<td width="33%" valign="top">

### 500ms Tap Pass-Through
- Deliberate taps near screen edges pass cleanly to underlying apps
- Off-handle touches inside the overlay bounding box forward immediately
- Micro-vector gesture dispatch ensures Android 14–16+ tap reliability

</td>
<td width="33%" valign="top">

### Quick Tools & Virtual Pad
- Brightness slider, Volume controls, Auto-Rotate, and Screen Off
- Task Switcher, Split Screen, Screenshot, and floating Virtual Touch Pad
- Zero-jank One UI visual cards and per-app handle exception rules

</td>
</tr>
</table>

---

## Status Legend

| Badge | Meaning |
| :--- | :--- |
| <img src="assets/badges/status-working.svg" alt="Working" /> | Works reliably without root on non-Samsung Android 14–16+ devices. |
| <img src="assets/badges/status-os-blocked.svg" alt="OS Limited" /> | Requires optional ADB permissions or restricted by modern Android radio sandbox rules. |
| <img src="assets/badges/status-samsung-only.svg" alt="Samsung HW" /> | Tied exclusively to Samsung Galaxy firmware features unavailable on other OEM ROMs. |

---

## How Every Feature Works

| Feature | Status | How It Works on Non-Samsung Android |
| :--- | :---: | :--- |
| **Back, Home, Recents, Lock & Screenshot** | <img src="assets/badges/status-working.svg" alt="Working" /> | Dispatches standard Android Accessibility global actions immediately on swipe completion without needing Samsung system-signed input injection. |
| **500ms Normal Tap Pass-Through** | <img src="assets/badges/status-working.svg" alt="Working" /> | Extends the tap recognition window from 200ms to 500ms, temporarily yields window touchability, and dispatches the tap directly into the underlying app view. |
| **Quick Tools Floating Panel** | <img src="assets/badges/status-working.svg" alt="Working" /> | Opens an interactive popup panel controlling Flashlight, Screen Rotation, Brightness, Media Playback, Do Not Disturb, Notification Shade, and Quick Settings. |
| **Task Switcher & Virtual Touch Pad** | <img src="assets/badges/status-working.svg" alt="Working" /> | Tracks recent foreground apps (via Usage Access) and projects a thumb-reachable trackpad cursor overlay for large displays. |
| **App Exceptions & Haptics** | <img src="assets/badges/status-working.svg" alt="Working" /> | Detects foreground packages and toggles handles, keyboard avoidance, and custom vibration feedback automatically. |

---

## Compatibility and Limits

| Feature | Status | Why Modern Android / OEMs Limit It |
| :--- | :---: | :--- |
| **Silent Wi-Fi, Bluetooth & Mobile Data Toggles** | <img src="assets/badges/status-os-blocked.svg" alt="OS Limited" /> | Android 10+ and Android 13+ block third-party apps from silently toggling Wi-Fi, Bluetooth, or Mobile Data radios in Quick Tools without privileged system signatures. Settings shortcuts open cleanly instead. |
| **Secure System Settings & Screen Brightness** | <img src="assets/badges/status-os-blocked.svg" alt="OS Limited" /> | Writing system display/rotation flags requires granting **Modify system settings** (and optionally `WRITE_SECURE_SETTINGS` via ADB for advanced toggles). |
| **Samsung DeX / Finder / Bixby Triggers** | <img src="assets/badges/status-samsung-only.svg" alt="Samsung HW" /> | Launching Samsung Finder search, Galaxy DeX toggles, or Bixby Voice calls Samsung packages absent on non-Galaxy ROMs. |

---

## Setup and Permissions

1. Download **`OneHandOperationPlus-v9.4.23.0-universal-signed.apk`** from the [Latest Release](https://github.com/smartworldarafath/ONE-HAND-Operation_PLUS/releases/latest).
2. Enable **One Hand Operation+** under **Settings -> Accessibility -> Installed apps**.
3. Optional one-time ADB command to unlock Usage Stats, DND, Display overlay, and Secure Settings without root:
   ```bash
   PKG=com.samsung.android.sidegesturepad
   adb shell pm grant $PKG android.permission.WRITE_SECURE_SETTINGS
   adb shell appops set $PKG android:get_usage_stats allow
   adb shell appops set $PKG WRITE_SETTINGS allow
   adb shell cmd notification allow_dnd $PKG
   ```
