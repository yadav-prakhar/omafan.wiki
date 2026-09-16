# Overview

omafan is an Omarchy shell plugin for the single fan of a pre-T2 Intel Mac (`applesmc`). The fan is owned by the **afanctl** daemon; omafan is a control surface over that daemon's documented command channel.

## The bar widget

Live thermals, always visible, nothing to configure.

| Gesture | Action |
|---|---|
| Left click | toggle the panel |
| Right click | release the fan to firmware auto if a hold is active, otherwise open the panel |
| Wheel up / down | hold ±100 rpm from the current target, or from Medium when nothing is held |
| Hover | tooltip: `Fan 4200 rpm · CPU 64 °C · hold` (state-appropriate) |

The label shows one of `icon`, `temp` (default), `rpm` or `temp+rpm`, and is **tinted while a hold is active**, so a forgotten manual setting is visible at a glance.

![omafan bar widget showing a lone temperature](images/bar-widget.png)

*Default `show=temp`: a lone CPU temperature, no fan glyph.*

![omafan bar widget with show=temp+rpm](images/bar-widget-temprpm.png)

*With `show=temp+rpm`: temperature and fan rpm in the same label.*

## The panel

Open it by clicking the widget, or with `omarchy-shell omafan toggle`.

![omafan panel: six preset chips, RPM slider, live status](images/panel.png)

- **Six preset chips** in a 2×3 grid — `Auto (firmware) · Floor · Low · Medium · High · Full` — each showing the rpm it will hold.
- **RPM slider** over `[fan_min_rpm, fan_max_rpm]` in 100 rpm steps (500 rpm with `Shift`), written through `pkexec` after a short debounce.
- **Live status line** — daemon mode, current preset, fan rpm, CPU temperature, afanctl version.
- **Banner rows** that appear only when something is wrong, each naming the exact fix command.
- **Key map overlay** on `?`, listing every in-panel key. See [Keybindings](Keybindings).

The panel polls every `poll_seconds` (default 2) and re-reads status after every write, so it shows what the daemon reports, never what it asked for.

## Presets

Presets are *derived* from the live hardware band `[fan_min_rpm, fan_max_rpm]`, not hard-coded, so they stay correct on other pre-T2 Macs. On the reference machine (`fan1_min=1200`, `fan1_max=7200`):

| Chip | Preset id | rpm | What is sent to afanctl |
|---|---|---|---|
| Auto (firmware) | `auto` | — | `observe` — hand the fan back to the SMC firmware |
| Floor | `off` | 1200 | `hold 1200` — the hardware floor, **not** a stopped fan |
| Low | `low` | 2700 | `hold 2700` |
| Medium | `med` | 4200 | `hold 4200` |
| High | `high` | 5700 | `hold 5700` |
| Full | `full` | 7200 | `hold 7200` |

A hold at an rpm that matches no preset renders as `custom`. The derivation formula is in [Design notes](Design-Notes).

> [!WARNING]
> Every preset except `auto` is a **floor**, not a quieter-than-firmware mode. `low` and `medium` can command *more* airflow than the firmware chose, and `floor` is the slowest the hardware physically allows — the fan cannot be stopped through this interface. The panel's legend says so, and the `Floor` chip never claims otherwise.

On a hot machine (`t_eff_c ≥ 80 °C`) a preset that would hold the fan **below its current speed** is refused on the first attempt. See [Safety](Safety).

## Settings

Three per-widget settings, editable from the bar layout dialog or on the command line:

```sh
omarchy bar set io.github.yadav-prakhar.omafan show temp+rpm
```

| Key | Values | Default | Meaning |
|---|---|---|---|
| `show` | `icon`, `temp`, `rpm`, `temp+rpm` | `temp` | what the bar label renders |
| `poll_seconds` | `1`–`10` | `2` | status refresh interval |
| `release_after_minutes` | `0`–`240` | `0` (never) | return the fan to firmware auto after N idle minutes |

## Hardware scope

| Supported | Out of scope |
|---|---|
| Pre-T2 Intel Macs with `applesmc` (verified: MacBookPro14,1 / A1708) | T2 Macs — they use `t2fanrd` |
| Single-fan notebooks — the `applesmc` fan | Apple Silicon |

## Prerequisites

| Requirement | How to check |
|---|---|
| Omarchy `4.0.0.alpha` (Quattro) | `cat /usr/share/omarchy/version` |
| `afanctl` ≥ 0.1.0, installed **and** running | `afanctl --version` · `systemctl status afanctl` |
| Pre-T2 Intel Mac with `applesmc` | `ls /sys/devices/platform/applesmc.768` |
| User in group `wheel` (for the polkit write rule) | `id -nG` |
| `git`, `makepkg` and a Rust toolchain, to build afanctl | `command -v git makepkg cargo` |

**omafan does not bundle afanctl and never upgrades it.** Install and update it from its own repository's `packaging/` — see [Installation](Installation).
