# omafan

**Fan control for pre-T2 Intel Macs on Omarchy.** A Quickshell bar widget and panel over the [afanctl](https://github.com/yadav-prakhar/afanctl) daemon: live thermals, six presets, an RPM slider, and a keyboard-first interface.

omafan never writes `/sys` and never runs as root. It sends the already-installed `afanctl` daemon the same two commands a person would type, then renders whatever the daemon reports.

![omafan panel open on the Omarchy desktop](images/hero.png)

*Panel open on the reference machine (MacBookPro14,1 "A1708"), fan in firmware auto. The bar widget sits at the right of the bar.*

## At a glance

| | |
|---|---|
| **Version** | `1.0.0` |
| **Plugin id** | `io.github.yadav-prakhar.omafan` |
| **Needs** | Omarchy `4.0.0.alpha` (Quattro) · `afanctl` ≥ 0.1.0 installed *and running* · `applesmc` |
| **Hardware verified** | MacBookPro14,1 "A1708" — one `applesmc` fan, band 1200–7200 rpm |
| **License** | GPL-3.0-only |
| **Repository** | https://github.com/yadav-prakhar/omafan |

## What it gives you

| Surface | What it does |
|---|---|
| **Bar widget** | live CPU temperature and/or fan rpm, tinted whenever the fan is held off the firmware curve |
| **Panel** | six presets, an RPM slider, live status, and banner rows that name the exact fix when something is wrong |
| **Keyboard** | the whole panel works without a pointer, plus eight global chords for the panel and every preset |
| **CLI** | `bin/omafan-ctl` exposes the same surface headlessly, with JSON output and documented exit codes |
| **Zero new privilege** | no udev rule, no sudoers entry, no root helper, no `/sys` write — omafan reuses afanctl's own polkit rule |

> [!NOTE]
> Presets are **floors, not quiet modes.** The firmware idles near 1787 rpm on the reference machine, so the `low` preset (2700 rpm) is *louder* than firmware auto. `auto` is the only quiet option.

## Read next

| Page | What is in it |
|---|---|
| [Overview](Overview) | what it does, hardware scope, prerequisites, presets, settings |
| [Installation](Installation) | afanctl first, then the plugin, then the optional chords |
| [Architecture](Architecture) | the six components, the read and write paths, the daemon state machine |
| [Safety](Safety) | privilege boundary, what is written, every refusal case |
| [Keybindings](Keybindings) | in-panel cursor and the eight global chords |
| [CLI](CLI) | `omafan-ctl` verbs, flags, and exit codes |
| [Design notes](Design-Notes) | preset derivation, the staleness rule, the corrections behind them |
| [Troubleshooting](Troubleshooting) | symptom → cause → fix, starting with `doctor` |
| [Screenshots](Screenshots) | every image on this wiki, where it came from, how to re-capture it |

## The one rule that matters

**omafan never owns the fan.** Control is delegated to afanctl, whose model fails toward the firmware: per-poll verify and re-assert, an asynchronous AUTO restore if the daemon dies, a systemd watchdog, and sensor loss returning to AUTO. If any of that fails, the daemon reports `auto_restore_pending` and omafan shows the degraded state instead of claiming success.

There is always a keyboard-only way back to firmware control, even with `omarchy-shell` dead: `SUPER + ALT + A`, or `omafan-ctl release`.
