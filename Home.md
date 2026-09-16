# omafan Wiki

**omafan** — Fan control for pre-T2 Intel Macs on Omarchy (Quickshell / Omarchy 4.0.0.alpha "Quattro"). A bar-widget + panel over [afanctl](https://github.com/yadav-prakhar/afanctl) with live thermals, six presets, an RPM slider, and a keyboard-first cursor model.

![project preview — placeholder for full UI screenshot](images/preview.png)

---

## Quick links

- [Overview](Overview.md) — what it does, hardware scope, prerequisites
- [Installation](Installation.md) — afanctl first, then plugin, then keybindings
- [Architecture](Architecture.md) — BarWidget / Panel / Model / CLI / Keybindings
- [Safety](Safety.md) — privilege boundary, what is written, refusal cases
- [Keybindings](Keybindings.md) — in-panel cursor + global chords (verified free)
- [CLI](CLI.md) — `bin/omafan-ctl` verbs and JSON output
- [Design notes](Design-Notes.md) — preset derivation, free-chord analysis, staleness
- [Troubleshooting](Troubleshooting.md) — degraded daemon, offline, undercooling guard
- [Images & placeholders](Images.md) — complete list of images to add

---

## Status

- **Repo:** https://github.com/yadav-prakhar/omafan
- **Wiki:** https://github.com/yadav-prakhar/omafan.wiki
- **Version:** 1.0.0 (2026-09-15)
- **License:** GPL-3.0-only
- **Hardware verified:** MacBookPro14,1 (A1708), single `applesmc` fan

---

*This wiki is a documentation mirror of the repo's README, DESIGN.md, PRD.md, docs/, and test suite. Page images are placeholders — see [Images](Images.md) for exactly what needs to be captured or drawn.*
