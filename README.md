# BattInfo

A modern Android app that surfaces Samsung battery health metrics — BSOH, ASOC, cycle counters, QR/model data, and live telemetry — using [Shizuku](https://github.com/RikkaApps/Shizuku) for privileged shell access. No root, no dumpstate generation, no PC after one-time Shizuku setup.

Built for Samsung Galaxy devices on One UI 6+ (S24/S25 series and newer). Developed and verified against a Galaxy S25 Ultra (SM-S938B, Android 16 / One UI 8).

## Features

- **Health metrics** — BSOH (Battery State of Health) and ASOC (Absolute State of Charge) in large side-by-side cards, with health classification (Excellent / Good / Fair / Poor).
- **Live telemetry** — battery level shown as a battery-shaped card (body + terminal nub, level% colored fill edge-to-edge), plus temperature, voltage, current now / average, remaining charge, and charging status.
- **Battery metadata** — first-use date, usage counter, full-status usage, battery model, and QR data, parsed from the Samsung `BattInfoLogBuffer`.
- **Two-tier realtime updates** — fast-moving fields (level, voltage, temp, current, charge counter, status) refresh from the platform `BatteryManager` API + `ACTION_BATTERY_CHANGED` broadcast roughly every 1s while charging / 2s while discharging (no shell, no permission); slow-moving vendor fields (BSOH, ASOC, usage, QR, model) refresh from `dumpsys battery` every ~30s. Pull-to-refresh forces an immediate full fetch.
- **Shizuku onboarding** — a guided 4-step setup screen when Shizuku isn't installed, isn't running, or permission hasn't been granted.

## Requirements

- Samsung Galaxy device running **One UI 6+** (Android 14 / API 34+). Samsung-specific `dumpsys battery` fields are required.
- **Shizuku** installed and started (via Wireless Debugging or ADB). Non-rooted devices are supported.
- BattInfo permission granted inside Shizuku.

## How it works

BattInfo uses a **two-tier** producer model, both gated by the host lifecycle (active only while the app is visible):

**Fast tier (~1s, no shell):** `BatteryPropertySource` reads the fast-moving fields straight from the platform `BatteryManager` API + the sticky `ACTION_BATTERY_CHANGED` broadcast — no Shizuku, no permission. Level, voltage, temperature, status, and plug state arrive as pushes (seeded instantly from the sticky intent); `current_now`, `current_average`, and `charge_counter` are polled via `BatteryManager.getIntProperty` since they aren't broadcast. The poll interval adapts: 1s while charging, 2s while discharging, doubled under power-save mode.

**Slow tier (~30s, Shizuku):** `GetVendorInfoUseCase` runs `dumpsys battery` through a Shizuku **UserService** — an AIDL service bound via `Shizuku.bindUserService` that runs at shell UID 2000 (*not* the deprecated `Shizuku.newProcess`) — for the Samsung/vendor fields: BSOH, ASOC, usage, first-use date, QR data, model, full-status usage. This loop is delay-first so it never fires right after a seed.

## Getting started

### Install & run

1. On the device, install [Shizuku](https://shizuku.rikka.app/) and start it (Wireless Debugging is the simplest path — see Shizuku's in-app instructions).
2. Install BattInfo
3. Launch BattInfo. The first run shows the **onboarding** screen — follow the steps, then tap **Check Permission** and grant BattInfo access in Shizuku.
4. The **home screen** shows live battery health data: fast fields update ~1s, vendor fields every ~30s. Pull down to force a full refresh. Tap the heart icon (top-right) to open the donate dialog.

## Tech stack

- **Kotlin** 2.4.0, **Jetpack Compose**, **Material 3** 1.4.0 (Compose BOM 2026.06.00)
- **Android Gradle Plugin** 8.13.2, **Gradle** 8.14.5
- **Shizuku API** 13.1.5 (`dev.rikka.shizuku:api` + `:provider`)
- **Kotlin Coroutines** 1.11.0, **StateFlow** + `combine` / `flatMapLatest`
- `compileSdk`/`targetSdk` 36, `minSdk` 34, JDK 21 toolchain

## Privacy

BattInfo is fully on-device. It reads battery data via local shell commands and the platform battery API, makes **no network requests** (the donate dialog's PayPal button opens the browser — BattInfo itself doesn't transmit anything), collects **no telemetry**, and stores **nothing**. There is no background service — data is read only while the app is visible.

## Acknowledgements

- [Shizuku](https://github.com/RikkaApps/Shizuku) by RikkaApps — privileged shell access for non-rooted devices.
- The Samsung-specific `dumpsys battery` fields (`mSavedBatteryBsoh`, `[SS][BattInfo]QrData efsValue`, etc.) that make this app possible.
