# Changelog

All notable changes to this project will be documented in this file.

Versioning follows [CalVer](https://calver.org/) (`YYYY.MM.MICRO`). Release
versions and notes are prepared manually in pull requests and tagged from the
merged `main` commit.

## [Unreleased]

### Added

- Add a `Running Partition Slot` sensor to `packages/diagnostics/firmware.yaml`. It reports `0` when running from `ota_0` and `1` from `ota_1`, and stays unknown for other app partition subtypes. The `Running Partition` text sensor is unchanged.
- Add `packages/diagnostics/psram.yaml` with PSRAM status, availability, size, free, max block and minimum free. It is safe on chips without PSRAM; `psram:` stays in the device configuration.
- Add flash chip ID, physical size, unique ID, and mode and speed to `storage.yaml`.
- Add crystal frequency, chip package version, flash encryption and secure boot to `hardware.yaml`.
- Add WiFi signal percent, PHY mode, TX power, country code, gateway address and subnet mask to `network.yaml`.
- Add status, OTA image state, wakeup cause and task count to `additional.yaml`. A device that already defines a `Status` binary sensor must remove its own copy.

### Changed

- Publish constant diagnostics (chip, board and model identity, MAC addresses, firmware build details, running partition and slot, partition table, flash, app partition and heap totals) every `1h` instead of every `60s`. Sensors whose values change at runtime stay at `60s`, and the first value still arrives shortly after boot.

## v2027.1.1 (2027-01-01)

### Breaking

- Remove `packages/diagnostics/debug.yaml`. Its entities now live in six packages (see Added). The `v2027.1.0` tag still includes it; consumers tracking `main` must list the new files in their `files:` and move to a release tag.

### Added

- Add `packages/diagnostics/hardware.yaml` for device info, chip model, board, manufacturer and model substitutions, chip features, base MAC, unique ID and CPU frequency.
- Add `packages/diagnostics/storage.yaml` for flash size, app partition size, NVS entry counts and partition table.
- Add `packages/diagnostics/firmware.yaml` for ESPHome and ESP-IDF versions, build time, config hash, firmware ELF SHA256 and running partition.
- Add `packages/diagnostics/memory.yaml` for heap total, free, max block, minimum free and fragmentation.
- Add `packages/diagnostics/additional.yaml` for loop time, uptime, internal temperature, reset reason and Bluetooth MAC.
- Add `packages/diagnostics/network.yaml` for Wi-Fi signal, channel, IP, SSID, BSSID, MAC, DNS and power save mode.

## v2027.1.0 (2027-01-01)

### Added

- Add a reusable ESPHome debug package for heap, loop, CPU, device, and reset diagnostics, with a sanitized consumer example.
- Add pre-commit and ESPHome configuration/compile validation in GitHub Actions.
