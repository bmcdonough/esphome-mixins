# ESPHome Mixins

Reusable ESPHome YAML packages for device configurations. Packages are loaded
from this repository with ESPHome's remote-package support; this repository is
not a Python library.

## Packages

| Package | Purpose |
|---|---|
| [`packages/diagnostics/debug.yaml`](packages/diagnostics/debug.yaml) | Heap, loop, CPU, device, and reset diagnostics using ESPHome's `debug` component. |

The debug package exposes these entities:

| Entity | ESPHome type |
|---|---|
| Heap Free | Sensor |
| Heap Max Block | Sensor |
| Heap Min Free | Sensor |
| Heap Fragmentation | Sensor |
| Loop Time | Sensor |
| CPU Frequency | Sensor |
| Device Info | Text sensor |
| Reset Reason | Text sensor |

`debug_update_interval` controls the debug component's update interval and
defaults to `60s`. Override it in the consuming device configuration when a
different cadence is needed.

## Use a package

The example [`examples/firstbuild.yaml`](examples/firstbuild.yaml) shows a
complete remote-package reference. For a released version, pin `mixins_ref` to
the release tag and use a bounded refresh interval:

```yaml
substitutions:
  mixins_ref: v2027.1.0
  mixins_refresh: 1d
  debug_update_interval: 60s

packages:
  diagnostics:
    url: https://github.com/bmcdonough/esphome-mixins
    ref: ${mixins_ref}
    refresh: ${mixins_refresh}
    files:
      - packages/diagnostics/debug.yaml
```

For branch testing, set `mixins_ref` to a branch such as `main` and
`mixins_refresh` to `always` so ESPHome fetches changes on each configuration
load. Use a release tag and a normal refresh interval for deployed devices.

Keep device-specific integrations and secrets in the consuming configuration.
Do not put `!secret` references in remote package files: those files are fetched
independently and should not depend on secrets defined by a consumer.

## Validate

The CI checks use Python 3.12 and ESPHome 2026.12.2. The compile harness
targets a Seeed XIAO ESP32-C3 with ESP-IDF. Run the same checks locally:

```bash
python -m pip install -r requirements-dev.txt
pre-commit run --all-files

python -m pip install esphome==2026.12.2
esphome config tests/debug.yaml
esphome compile tests/debug.yaml
```

## Release

Prepare the version and changelog manually in a pull request. After that pull
request is merged to `main`, its CI passes, and the owner approves the release,
create the annotated release tag on the merged `main` commit and push only that
tag:

```bash
git fetch origin
git tag -a v2027.1.0 origin/main -m "Release v2027.1.0"
git push origin v2027.1.0
```

Then create the GitHub release from the matching `CHANGELOG.md` section and
include the tested ESPHome version and target. Do not use `cz bump` or
`git push --follow-tags`: the version and written release notes are prepared in
the pull request, and the tag must point to the merged `main` commit.
