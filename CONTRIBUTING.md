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

A small, slow, single-purpose board: plan for it rather than for a phone. Figures are from one unit
on firmware 4.5.6_0181; [Hardware](docs/hardware.md) has the sensors and the boot.

| | |
|---|---|
| SoC | Rockchip PX30: four Cortex-A35 cores (in-order, the smallest ARMv8), Mali-G31 MP2 |
| RAM | 465 MB visible to Linux, no swap. Under open-cgs2 about 360 MB is available; the stock app leaves about 280 MB. |
| Storage | 4 GB eMMC (`mmcblk2`): `rootfs` 1.5 GB ext4 (about 365 MB used), `userdata` 1.9 GB ext2 with no journal, the rest boot partitions. |
| Screen | 720×720 MIPI DSI panel at 60 Hz, one XR24 plane, drawn by Qt 5.14.2 with EGLFS on the Mali. `/dev/fb0` is an empty fbdev emulation. |
| System | Buildroot 2018.02, kernel 4.19, glibc; device programs are static musl aarch64. |
| Sensors | I2C bus 1: SHT4x temperature and humidity (`0x44`), OPT3004 light (`0x45`), SGP40 VOC (`0x59`), SCD40 CO₂ (`0x62`). Bus 3: the particulate module (`0x12`), a replaceable GrandWay laser sensor. A microphone and a speaker. |
| Radios | 2.4 and 5 GHz Wi-Fi from a Seekwave chip (its driver logs as `SKWIFI`). The chip has Bluetooth, but no HCI is registered; no Thread or Zigbee. |
| Battery | 1800 mAh Li-ion, a few hours with the screen on: treat it as a UPS, not a battery device. USB-C, 5 V 1 A. |
| Watchdog | Hardware, 21 s timeout, fed by `sensord`. |
| ADB | Old adbd: `exec-out` and `shell -T` do not work (a PTY mangles binary output), so pull files with `adb pull`. About 5.5 MB/s over USB. |

What that means for code:

- **Keep work off the hot paths.** An A35 core is many times slower than a laptop's, and the
  screen, Wi-Fi and audio share the four of them. `sensord` takes under 0.2% of a core, and a new
  feature should keep it there: no polling faster than the data changes, no busy waits.
- **Heavy I/O or CPU can reboot the device.** Reading the eMMC flat out while checksumming it
  (`dd` plus `md5sum` over a 2 GB partition, even with `nice`) starved the stock app for long
  enough to miss the watchdog, twice. Long jobs belong in their own thread or process, away from
  whatever feeds the watchdog, and should be rate-limited.
- **Memory is finite and there is no swap.** Bound every buffer, queue and cache, and cap
  connections from the network. A process that grows is OOM-killed, and the supervisor's restarts
  then hide a leak.
- **The flash is slow and wears.** `userdata` is ext2: write state through a temporary file with
  fsync before the rename (`sensord`'s `persist`), append logs rather than rewrite them, and
  write on change, not on a timer, where you can.
- **QML is drawn by a small GPU.** Prefer plain `Rectangle`s, `Text` and images at their final
  size; avoid `layer.enabled`, shaders, large blurs and shadows, and animations that run when
  nothing changes. Try it on a device as well as in the emulator: the emulator runs on your
  computer's GPU and hides slow frames.
- **Boot to a healthy screen takes about 85 s** from power-on, a minute of it the supervisor
  waiting for `sensord` and the screen to stay up. Keep start-up short: three boots in a row that
  are not healthy fall back to the stock firmware.
- **The binaries should stay small.** `panel` is about 1.3 MB and `sensord` about 0.65 MB, release
  builds with LTO; check that a new dependency is worth its size.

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
