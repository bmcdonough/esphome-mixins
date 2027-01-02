# ESPHome Mixins

Reusable ESPHome YAML packages for device configurations. Packages are loaded
from this repository with ESPHome's remote-package support; this repository is
not a Python library.

## Packages

| Package | Purpose |
|---|---|
| [`packages/diagnostics/hardware.yaml`](packages/diagnostics/hardware.yaml) | Device info, chip model and features, board, manufacturer and model, MAC and unique ID, CPU frequency, crystal frequency, chip package version, flash encryption and secure boot state. |
| [`packages/diagnostics/storage.yaml`](packages/diagnostics/storage.yaml) | Internal flash size, app partition size, NVS entry counts, partition table, flash chip ID, physical size, unique ID, mode and speed. |
| [`packages/diagnostics/firmware.yaml`](packages/diagnostics/firmware.yaml) | ESPHome and ESP-IDF versions, build time, config hash, firmware ELF SHA256, running partition label and slot number. |
| [`packages/diagnostics/memory.yaml`](packages/diagnostics/memory.yaml) | Heap total, free, largest free block, minimum free and fragmentation. |
| [`packages/diagnostics/additional.yaml`](packages/diagnostics/additional.yaml) | Loop time, uptime, internal temperature, reset reason, Bluetooth MAC, status, OTA image state, wakeup cause, task count. |
| [`packages/diagnostics/network.yaml`](packages/diagnostics/network.yaml) | Wi-Fi signal and channel, IP address, SSID, BSSID, Wi-Fi MAC, DNS address, power save mode, signal percent, PHY mode, TX power, country code, gateway, subnet mask. |
| [`packages/diagnostics/psram.yaml`](packages/diagnostics/psram.yaml) | PSRAM status, availability, size, free, largest free block and minimum free. Safe on chips without PSRAM. |

Each package can be included on its own, or all seven can be included together.
Consumers choose the files they want in `files:`. The `debug.yaml` package from
`v2027.1.0` has been removed; see the migration note in
[`CHANGELOG.md`](CHANGELOG.md).

The diagnostics packages are supported on ESP32 only. They fail configuration
on ESP8266. Only the ESP32-C3 (`seeed_xiao_esp32c3`) and ESP32-S3 (`esp32-s3-devkitc-1`)
are compiled in CI, both with ESP-IDF.

### Entities

All entities are `diagnostic` where the package sets `entity_category`
(see the packages for the exact settings).

**`hardware.yaml`**

| Entity | ESPHome type |
|---|---|
| CPU Frequency | Sensor |
| Device Info | Text sensor |
| Chip Model | Text sensor |
| Board | Text sensor |
| Manufacturer | Text sensor |
| Model | Text sensor |
| Chip Features | Text sensor |
| Base MAC | Text sensor |
| Chip Unique ID | Text sensor |
| Crystal Frequency | Sensor |
| Chip Package Version | Sensor |
| Flash Encryption | Binary sensor |
| Secure Boot | Binary sensor |

**`storage.yaml`**

| Entity | ESPHome type |
|---|---|
| Flash Size | Sensor |
| App Partition Size | Sensor |
| NVS Used Entries | Sensor |
| NVS Free Entries | Sensor |
| Partition Table | Text sensor |
| Flash Physical Size | Sensor |
| Flash Chip ID | Text sensor |
| Flash Unique ID | Text sensor |
| Flash Mode and Speed | Text sensor |

**Flash Mode and Speed** reports the build settings (`CONFIG_ESPTOOLPY_FLASHMODE`
and `CONFIG_ESPTOOLPY_FLASHFREQ`), not a measurement. ESP-IDF records `dio` for
QIO and QOUT builds, because the bootloader switches to quad mode later.

**`firmware.yaml`**

| Entity | ESPHome type |
|---|---|
| ESPHome Version | Text sensor |
| ESP-IDF Version | Text sensor |
| Build Time | Text sensor |
| Config Hash | Text sensor |
| Firmware ELF SHA256 | Text sensor |
| Running Partition | Text sensor |
| Running Partition Slot | Sensor |

**Running Partition Slot** reports the running app partition by its subtype:
`ota_0` is `0` and `ota_1` is `1`. For any other subtype (for example `factory`
or `test`) no value is published, so the state stays unknown.

**`memory.yaml`**

| Entity | ESPHome type |
|---|---|
| Heap Free | Sensor |
| Heap Max Block | Sensor |
| Heap Min Free | Sensor |
| Heap Fragmentation | Sensor |
| Heap Total | Sensor |

**`additional.yaml`**

| Entity | ESPHome type |
|---|---|
| Loop Time | Sensor |
| Uptime | Sensor |
| Internal Temperature | Sensor |
| Reset Reason | Text sensor |
| Bluetooth MAC | Text sensor |
| Status | Binary sensor |
| OTA Image State | Text sensor |
| Wakeup Cause | Text sensor |
| Task Count | Sensor |

**`network.yaml`**

| Entity | ESPHome type |
|---|---|
| WiFi Signal | Sensor |
| WiFi Channel | Sensor |
| IP Address | Text sensor |
| SSID | Text sensor |
| BSSID | Text sensor |
| WiFi MAC | Text sensor |
| DNS Address | Text sensor |
| WiFi Power Save Mode | Text sensor |
| WiFi Signal Percent | Sensor |
| WiFi TX Power | Sensor |
| WiFi PHY Mode | Text sensor |
| WiFi Country Code | Text sensor |
| Gateway Address | Text sensor |
| Subnet Mask | Text sensor |

**`psram.yaml`**

| Entity | ESPHome type |
|---|---|
| PSRAM Status | Text sensor |
| PSRAM Available | Binary sensor |
| PSRAM Size | Sensor |
| PSRAM Free | Sensor |
| PSRAM Max Block | Sensor |
| PSRAM Min Free | Sensor |

**PSRAM Status** is one of `Ready`, `Not supported` (the chip cannot use PSRAM,
for example the ESP32-C3), `Not configured` (no `psram:` block) or
`Not detected` (configured, but none was initialised). The sizes are unknown
and **PSRAM Available** is off unless PSRAM is usable.

To enable PSRAM, add `psram:` to the device configuration, with the mode your
board needs. The package does not declare it, because `psram:` fails
configuration on chips without PSRAM support and the mode is board-specific:

```yaml
psram:
  mode: quad  # or octal, depending on the board
```

### Values that are not available

Entities are fixed at compile time, so a value a device cannot provide is still
listed. No package uses placeholder numbers such as `0` or `-1`:

- Numeric sensors show `unknown`. After a temporary read error they keep the
  last published value.
- The text sensors added with the PSRAM support say why, with `Not supported`,
  `Not configured`, `Not detected`, `Not connected` or `Unknown`. Older text
  sensors (**Bluetooth MAC**, **Chip Unique ID**) say `unavailable`.

The eight entities from the former `debug.yaml` keep their names
(`Heap Free`, `Heap Max Block`, `Heap Min Free`, `Heap Fragmentation`,
`Loop Time`, `CPU Frequency`, `Device Info`, `Reset Reason`), so their Home
Assistant entity IDs should not change. This has not been checked on a device.

### Substitutions

| Substitution | Default | Purpose |
|---|---|---|
| `debug_update_interval` | `60s` | Update interval for the ESPHome `debug` component (used by `hardware.yaml`, `memory.yaml` and `additional.yaml`). |
| `hw_manufacturer` | `"Unspecified"` | Value published by the **Manufacturer** text sensor (`hardware.yaml`). |
| `hw_model` | `"Unspecified"` | Value published by the **Model** text sensor (`hardware.yaml`). |

ESPHome reports the chip vendor (`Espressif`) and the board ID, not the board
vendor or marketing model. Set `hw_manufacturer` and `hw_model` in the
consuming configuration to publish the real board vendor and model.

### Duplicate entity names

ESPHome fails configuration if two entities on a device have the same name.
`network.yaml` publishes `WiFi Signal`, `WiFi Channel`, `IP Address`, `SSID`,
`BSSID`, `WiFi MAC`, `DNS Address`, `WiFi Power Save Mode`, `WiFi Signal Percent`,
`WiFi TX Power`, `WiFi PHY Mode`, `WiFi Country Code`, `Gateway Address` and
`Subnet Mask`. If the
consuming configuration already defines an entity with one of these names
(for example, a local `WiFi Signal` sensor), remove the local copy or leave
`network.yaml` out. Renaming an entity changes its Home Assistant entity ID.
The same applies to any other package file: check the names before adding it.
`additional.yaml` publishes `Status`, which many configurations already define.

### What cannot be detected

The firmware cannot report every hardware property. These are not provided by
any package:

- **Serial number:** no vendor serial number is available through these APIs.
  Use Base MAC or Chip Unique ID as identifiers. Whether the unique ID is
  non-zero on a given unit needs a device check.
- **Board specifications:** SRAM size, antenna, pin count and dimensions are
  not detectable in firmware. Take them from the vendor datasheet.
- **PSRAM without `psram:`:** PSRAM that is present but not configured is not
  initialised, so its size cannot be read.
- **Storage beyond internal flash:** `storage.yaml` covers internal flash,
  partitions and NVS. It does not cover SD cards or filesystems.
- **Static RAM and firmware size:** known only at build time, from the
  compiler output.

### Privacy

Diagnostics are published to Home Assistant and stored in its history. This
includes the SSID, BSSID, IP address, gateway address, subnet mask, DNS address,
Wi-Fi country code, MAC addresses, the chip unique ID and the flash unique ID. Leaving out `network.yaml` does not hide the MAC address:
**Base MAC** (`hardware.yaml`), **Bluetooth MAC** (`additional.yaml`) and
**Device Info** (`hardware.yaml`) also include chip MAC data.

Do not paste real values from these entities into this repository or into
issues. Use placeholders instead.

Home Assistant states are limited to 255 characters. Check **Device Info** and
**Partition Table** on the device if they are long.

## Use a package

The example [`examples/firstbuild.yaml`](examples/firstbuild.yaml) shows a
complete remote-package reference. For a released version, pin `mixins_ref` to
the release tag and use a bounded refresh interval:

```yaml
substitutions:
  mixins_ref: v2027.1.1
  mixins_refresh: 1d
  debug_update_interval: 60s
  hw_manufacturer: "Unspecified"
  hw_model: "Unspecified"

packages:
  diagnostics:
    url: https://github.com/bmcdonough/esphome-mixins
    ref: ${mixins_ref}
    refresh: ${mixins_refresh}
    files:
      - packages/diagnostics/hardware.yaml
      - packages/diagnostics/storage.yaml
      - packages/diagnostics/firmware.yaml
      - packages/diagnostics/memory.yaml
      - packages/diagnostics/additional.yaml
      - packages/diagnostics/network.yaml
      # Not in v2027.1.1. Enable with the next release or a branch ref.
      # - packages/diagnostics/psram.yaml
```

For branch testing, set `mixins_ref` to a branch such as `main` and
`mixins_refresh` to `always` so ESPHome fetches changes on each configuration
load. Use a release tag and a normal refresh interval for deployed devices.

Keep device-specific integrations and secrets in the consuming configuration.
Do not put `!secret` references in remote package files: those files are fetched
independently and should not depend on secrets defined by a consumer.

## Validate

The CI checks use Python 3.12 and ESPHome 2026.12.2. The compile harness
targets a Seeed XIAO ESP32-C3 and an ESP32-S3 with quad PSRAM, both with ESP-IDF. Run the same checks locally:

```bash
python -m pip install -r requirements-dev.txt
pre-commit run --all-files

python -m pip install esphome==2026.12.2
esphome config tests/diagnostics.yaml
esphome compile tests/diagnostics.yaml
esphome config tests/diagnostics_psram.yaml
esphome compile tests/diagnostics_psram.yaml
```

## Release

Prepare the version and changelog manually in a pull request. After that pull
request is merged to `main`, its CI passes, and the owner approves the release,
create the annotated release tag on the merged `main` commit and push only that
tag:

```bash
git fetch origin
git tag -a v2027.1.1 origin/main -m "Release v2027.1.1"
git push origin v2027.1.1
```

Then create the GitHub release from the matching `CHANGELOG.md` section and
include the tested ESPHome version and target. Do not use `cz bump` or
`git push --follow-tags`: the version and written release notes are prepared in
the pull request, and the tag must point to the merged `main` commit.
