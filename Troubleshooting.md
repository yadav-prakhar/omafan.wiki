# Troubleshooting

Run `omafan-ctl doctor` first — it checks afanctl binary, daemon status, polkit rule, `wheel` membership, `hw.json`, plugin install.

| Symptom | Likely cause | Fix |
|---|---|---|
| Panel blank / no bar | Plugin not enabled or wrong section | `omarchy plugin enable ... --section right` |
| "Daemon offline" banner | `afanctl` not running / crashed | `systemctl status afanctl`; `sudo systemctl restart afanctl` |
| "Degraded" banner | `monitor_only` or `auto_restore_pending` | Wait / restart daemon; writes disabled intentionally |
| Write fails with exit 3 | Session not local/active; polkit missing | Confirm local session; check `/usr/share/polkit-1/rules.d/49-afanctl.rules` exists |
| Undercooling guard (exit 8 / confirm) | Preset < running RPM on hot machine | Confirm; or lower core temp first |
| Stale status (panel blocked) | `interval_s` too large (`> max(5, 3*interval)` with `interval_s>1`) | Reduce `poll_seconds`; R1-2 correction applies |
| Keybinding conflict | Compositor binding overlaps chord | `omafan-keybindings install` detects; resolve name in `bindings.lua`; `remove` + reinstall |
| `hw.json` stale / wrong band | Fan band changed (hardware / firmware) | Delete cache: `rm $XDG_RUNTIME_DIR/omafan/hw.json`; run `status` again |

See also [Safety](Safety.md) for privilege and refusal details.
