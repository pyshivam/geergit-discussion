# Geergit Changelog

## 5.0.1-6a5f90a — 2026-12-26

- Release build 50004 (`versionCode` 50004, `versionName` `5.0.1-6a5f90a`).
- Fixed target apps crashing or closing on launch on YukiSU with its built-in Zygisk provider; target apps now launch and stay open with spoofing active.
- Fixed module manager status line showing a false injection cross on YukiZygisk when memory names are hidden from maps; falls back to YukiZygisk's live module status.
- License-pause protection pauses spoofing without repeatedly stopping target apps (apps run with real device info), with top banner, Paused chip and status notification; clock-skew self-heal; Account version row always shows `Build <versionCode>`.
- Fully automatic profile sync on launch and foreground resume with silent background retries; removed manual sync rows, sync failure banners and global Settings Profiles card (`Import .json / .den` stays on each app's Profile tab and in Create Profile).

## 5.0.0-83454ad — 2026-12-25

- Release build 50002 (`versionCode` 50002, `versionName` `5.0.0-83454ad`).
- Much faster target app startup and smoother first launch.
- Instant local saves — profile and device settings save immediately and stay saved after closing Geergit from Recents.
- Automatic profile settings sync — changes queue offline and sync in the background with automatic retry once back online.
- Import profile settings from `.json` / `.den` files via **Import .json / .den** on the Profile tab or in Settings, with optional **Activate after import** (settings only, never wipes or restores app data).
- Persistent top issue banner (**Retry** / **Dismiss**) and live status in Settings → Profiles → Sync profiles replace easy-to-miss pop-up messages.
- Full randomized defaults on first app enable; Safe Mode toggle removed; cleaner sign-out and re-login.
- Updating from 50001: profiles pull fresh from the server on first launch; group-enabled apps stay enabled, standalone apps may need to be enabled once again. `/data/.<userId>/` backups are untouched.

## 5.0.0-8572ed6 — 2026-12-24

- Release build 50001 (`versionCode` 50001, `versionName` `5.0.0-8572ed6`).
- Device Simulation UX redesign; Build Host, Build User, Bootloader and Baseband spoofing fields removed; Incremental derived from fingerprint; Display and Bluetooth device-name spoofing kept.
- Device license expiry, heartbeat receipt and one-device session handling; anti-detection footprint hardening.
- Verified on Motorola Edge 70 Fusion (Android 16) and moto g06 power (Android 15) before publishing.

## 5.0.0-cfa0a59 — 2026-12-22

- Bumps release version to 5.0.0 (build 50000) with online module update checks.
- Adds online module update metadata for KernelSU/Magisk module managers.
- Surfaces device authorization and membership transfer states in the app.
- Hardens device license possession, heartbeat, expiry, and recovery flows.
- Recovers from corrupt local storage at startup instead of hanging before the first frame.
- Adds timezone and locale pickers backed by offline catalogs.
- Tightens shipped native payload string hygiene.
