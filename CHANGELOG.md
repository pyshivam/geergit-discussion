# Geergit Changelog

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
