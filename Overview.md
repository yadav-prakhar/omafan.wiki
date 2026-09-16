# Overview

omafan is an Omarchy shell plugin (Quickshell / 4.0.0.alpha "Quattro") that renders fan control for a pre-T2 Intel Mac's `applesmc` single fan, without touching `/sys` itself.

## What it does

- **Bar widget** — live CPU temperature (`show=temp`), fan RPM (`show=rpm`), or both (`show=temp+rpm`). Tinted when the fan is held off the firmware curve (a manual preset is active). Default refresh: every 2 s (`poll_seconds`), configurable 1–10.
- **Panel** — six presets (`Auto · Floor (hardware floor) · Low · Medium · High · Full`) derived live from the hardware's fan range; an RPM slider; live status line; banners for degraded / offline daemon states; in-panel key-map overlay on `?`; release-after-minutes timer (default 0 = never).
- **Keyboard-first** — panel navigated with `j/k/h/l`; digits `1`–`6` jump directly to presets; `c` cycles; `r` refreshes; global chord overlay (`SUPER+ALT+T/A/O/L/M/H/X/C`) verified free against the compositor.
- **CLI** — `bin/omafan-ctl` exposes the same surface headlessly with JSON output (`status`, `presets`, `doctor`, `preset`, `rpm`, `cycle`, `release`) and documented exit codes (0 ok, 1 bad args, 2 daemon missing, 3 write refused, 4 undercooling, 5 stale, 8 undercooling guard).
- **Zero new privilege** — no udev rule, no sudoers entry, no root assistant, no `/sys` write. Only `pkexec /usr/bin/afanctl {hold <rpm>|observe}` through afanctl's existing polkit rule (`49-afanctl.rules`).

## Hardware scope

| Supported | Out of scope |
|---|---|
| Pre-T2 Intel Macs with `applesmc` (verified A1708 / MacBookPro14,1) | T2 Macs (`t2fanrd`), Apple Silicon |
| Single-fan notebooks (the `applesmc` fan) | Multi-fan / desktop MacBooks |

The plugin reads its fan band (`min_rpm`, `max_rpm`, `step_rpm`) from a cached `hw.json` (24 h TTL under `$XDG_RUNTIME_DIR/omafan/` or `/tmp/omafan-<uid>/`) learned via `afanctl status --json`. Presets are *computed* from that live band, not hard-coded.

## Prerequisites (before install)

| Requirement | Check |
|---|---|
| Omarchy `4.0.0.alpha` (Quattro) | `cat /usr/share/omarchy/version` |
| afanctl `>=0.1.0`, installed and running | `afanctl --version`; `systemctl status afanctl` |
| Pre-T2 Intel with `applesmc` | `ls /sys/devices/platform/applesmc.768` |
| User in group `wheel` | `id -nG` (polkit grants writes to `wheel` in local active session) |
| `git`, `makepkg`, Rust toolchain (afanctl build) | `command -v git makepkg cargo` |

**Important:** omafan does **not** bundle afanctl. Upgrade afanctl through its own packaging (`afanctl/packaging/`), never through omafan.

![bar widget — placeholder: full bar with temp + rpm + tint state](images/bar-widget.png)
![panel layout — placeholder: six preset chips + slider + status + key-map overlay](images/panel-layout.png)
