# Contributing

Issues and pull requests are welcome. Keep pull requests small and about one thing.

## Layout

| | |
|---|---|
| `sensord/` | The sensor daemon (Rust). |
| `panel/` | The screen's backend (Rust). |
| `device/open-cgs2/ui/` | The screen: `qml/` for the home page and shared items, `components/` for the rest. |
| `device/open-cgs2/*.sh`, `device/oem-start.sh` | Boot and supervision on the device. |
| `adbd-auth/` | The key check preloaded into the firmware's adbd. |
| `installer/` | `cgs2`, the installer. |
| `emulator/` | The screen on a computer against made-up state. |
| `docs/` | Installing, configuration, components and the hardware. |

## The hardware you are writing for

A small, slow board: four Cortex-A35 cores and 465 MB of RAM. Units differ in storage, root
filesystem and watchdog; [Hardware](docs/hardware.md#variants) lists the known variants.

- **Keep idle work low.** `sensord` takes under 0.2% of a core. Do not poll faster than the data
  changes, and do not busy-wait.
- **Keep long jobs away from the watchdog.** Where it is enabled, the device resets when `sensord`
  does not feed it for 21 seconds, so slow I/O belongs in another thread.
- **Bound memory.** There is no swap: limit every buffer, queue and cache, and connections from the
  network. The supervisor's restarts can hide a leak.
- **Write little to the flash.** `/userdata` can be as small as 146 MB, and it is ext2, with no
  journal. Replace state files with `sensord`'s `persist`, append to logs and cap their size, and
  write on change rather than on a timer where you can.
- **Do not write outside `/userdata` at run time.** The root filesystem can be read-only.
- **Keep QML simple.** Avoid `layer.enabled`, shaders, large blurs and animations that run when
  nothing changes. The emulator draws with your computer's GPU and hides slow frames.

To see what a change costs on a device:

```bash
adb shell 'top -b -n 1 | head -20'
```

```bash
adb shell 'for p in sensord panel qmlscene; do grep VmRSS /proc/$(pidof $p)/status; done; free -m'
```

## Checks

```bash
cargo test --workspace
```

```bash
python -m unittest discover -s tests
```

`sensord` and `panel` build and test on Linux and macOS (WSL on Windows); the installer and the
screen tests run anywhere. The screen tests need PyQt5. `scripts/bundle.sh` cross-builds the device
programs (see [Installing](docs/install.md#building-from-source)).

Try screen changes in the [emulator](docs/components.md#the-emulator) before a device, and on a
device before a pull request when they touch hardware, boot or the installer; say in the pull
request what you checked and where.

## Style

- Match the code around you; prefer fewer lines, and comments only where the code cannot say it.
- Commit subjects are short, capitalized and imperative, without a trailing period; the body says
  why.
- Every push to `main` makes a release named after the date (`v2026.10.09.02`).
