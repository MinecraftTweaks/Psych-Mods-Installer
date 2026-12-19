# Psych Mods Installer

A **Material 3 (Material You)** mod manager and installer for **Friday Night Funkin': Plus Engine (Android)** with an adaptive tablet and phone interface.

## Features

- **GameBanana Mod Library:** Browse, search, filter, and install FNF mods directly from GameBanana with one tap.
- **6-Thread Parallel Downloader:** Automatically splits downloads over 2 MB into 4–6 concurrent HTTP `Range` chunks for faster speeds, supports automatic chunk resume on network hiccups, and displays live download speed (`MB/s`).
- **Background Foreground Service & Notifications:** Downloads and ZIP extraction run inside an Android `dataSync` Foreground Service. Use the **Arka Plana Al** button to minimize the app without closing it, track live progress in the notification shade, and launch Plus Engine directly from the completion notification.
- **Local ZIP Injector:** Inspects local `.zip` mod archives, detects mod folder layouts automatically, and injects them cleanly into the target `mods` directory.
- **Installed Mods & `modsList.txt` Manager:** Search installed mods, inspect disk usage, toggle individual mods on or off in `modsList.txt`, or delete mods directly.
- **Material 3 & Material You UI:** Supports Android 12+ Dynamic Color, System / Light / Dark / AMOLED theme modes, 5 custom accent palettes, custom Material 3 animated switches, native ripple feedback, M3 Expressive button corner morphing, and Shared Axis page transitions.
- **Adaptive Tablet & Phone Layout:** Uses a Material 3 Navigation Rail and 2-column grid on tablets, automatically switching to a compact single-column layout with a Bottom Navigation Bar on phones or when entering **Split-Screen / Floating Window** mode.
- **Flexible Storage Modes:** Supports `.PlusEngine/mods`, legacy `PlusEngine/mods`, and user-selected Android SAF (Storage Access Framework) folders.

## Supported Target Directories

- `/storage/emulated/0/.PlusEngine/mods` (Default)
- `/storage/emulated/0/PlusEngine/mods` (Legacy)
- Custom directory via Android SAF

## Installation

1. Download and install `PsychModsInstaller_v3.4.0.apk` on your Android device.
2. Grant **Notification permission** (Android 13+) and **All Files Access** for direct folder injection (or select a folder via SAF in Settings).
3. Install mods in one tap from the **Library** tab, or inject your own archives from the **Local ZIP** tab.

## Technical Details

| Property | Value |
| --- | --- |
| App Name | Psych Mods Installer |
| Package Name | `com.plusengine.modinstaller` |
| Target Game | FNF: Plus Engine (`com.leninasto.plusengine`) |
| Minimum Android | Android 8.0 (API 26) |
| Target SDK | Android 14 (API 34) |
| Version | `3.4.0` |

## Project Structure

- `MainActivity.java` — Adaptive Tablet/Phone shell, tabs, mod manager, and advanced settings
- `MaterialTheme.java` — Material 3 / Material You color roles, tonal surfaces, and M3 motion curves
- `MaterialYouSwitch.java` — Native custom Material 3 switch with thumb morphing and checkmark animation
- `SlidingSegmentedControl.java` — Sliding pill segmented filter and theme switcher
- `GameBananaApi.java` — GameBanana API v11 client and 6-thread parallel chunk downloader
- `ModInstallService.java` — `dataSync` Foreground Service for background downloads, extraction, and notifications
- `ModExtractor.java` — ZIP structure analyzer, direct/SAF extractor, and `modsList.txt` sync utilities

## Permissions

- `INTERNET` — Fetching GameBanana mod listings and downloading mod archives
- `POST_NOTIFICATIONS` — Live installation progress and completion alerts
- `FOREGROUND_SERVICE` & `FOREGROUND_SERVICE_DATA_SYNC` — Uninterrupted background downloads and extraction
- `MANAGE_EXTERNAL_STORAGE` / storage permissions — Writing mods and syncing `modsList.txt`
- 
