# Troubleshooting

Start with `doctor` — it checks the afanctl binary and version, the daemon, state freshness, `pkexec`, the polkit rule, `applesmc`, `coretemp`, the hardware band, shell IPC and the keybindings, and names the fix for each `FAIL`.

```sh
OMAFAN_DIR=~/.config/omarchy/plugins/io.github.yadav-prakhar.omafan
"$OMAFAN_DIR/bin/omafan-ctl" doctor --human
```

| Symptom | Likely cause | Fix |
|---|---|---|
| No bar widget after install | plugin not enabled, or it landed in another section | `omarchy plugin enable io.github.yadav-prakhar.omafan --section right`, then `omarchy-shell shell rescanPlugins` |
| Bar shows nothing after a manual file update | the shell is still running the old QML | save any file under the plugin directory, or `omarchy-shell shell rescanPlugins`; `omarchy-restart-shell` is the reliable fallback |
| Bar shows the glyph but no temperature | daemon stopped, or state stale | `systemctl restart afanctl`, then re-run `doctor` |
| Banner "afanctl is missing" | afanctl not installed or not executable | install it from its `packaging/` — reads then report exit 4 |
| Banner "monitor-only" / degraded | repeated verified-write failures; the daemon went read-only on purpose | `systemctl restart afanctl`; writes stay disabled until it recovers |
| Write refused, exit 3 | polkit rule missing, or no active local session | check `/usr/share/polkit-1/rules.d/49-afanctl.rules` exists and that you are in `wheel` in a local session |
| Write refused, exit 8 | hot machine, requested hold below the airflow already running | pick a higher preset, or confirm deliberately (`--force-undercooling` on the CLI, a second `Enter` in the panel) |
| Panel blocked, stale status | the daemon's state file is older than the staleness limit | reduce `poll_seconds`, and check the daemon is polling: `afanctl status --json` |
| A chord does nothing | the installed block points at a helper that moved | `"$OMAFAN_DIR/bin/omafan-keybindings" status`, then re-run `install` |
| `omafan-keybindings install` exits 1 | one of the eight chords is already bound elsewhere | the message names the chord and its existing description; resolve it, then reinstall |
| `hw.json` stale or wrong band | the fan band changed (hardware or firmware) | `rm "$XDG_RUNTIME_DIR/omafan/hw.json"`, then run `status` again |
| Nothing writes and the temp reading looks wrong | the SMC's own sensors read hotter than `coretemp` | expected: omafan uses the `coretemp`-based `t_eff`, which is the responsive source on this hardware |

## Reading an exit code

| Code | Meaning |
|---|---|
| `0` | success |
| `1` | runtime failure |
| `2` | usage error |
| `3` | authorisation denied or cancelled |
| `4` | afanctl missing or not executable |
| `5` | daemon not running, runtime dir unreadable, or `state.json` absent |
| `6` | daemon degraded — `monitor_only` or `auto_restore_pending` (writes refused) |
| `7` | rpm outside `[fan_min_rpm, fan_max_rpm]` |
| `8` | refused as an undercooling risk |

`status` still prints its document when the daemon is down; it then exits `5` with `daemon.running: false`. Read the document, not just the code.

## Getting back to a known-good state

```sh
OMAFAN_DIR=~/.config/omarchy/plugins/io.github.yadav-prakhar.omafan
"$OMAFAN_DIR/bin/omafan-ctl" release        # fan back to firmware auto, verified
"$OMAFAN_DIR/bin/omafan-ctl" doctor         # re-check the whole chain
systemctl status afanctl                     # the daemon's own view
```

If the plugin itself is the suspect, `omarchy plugin remove io.github.yadav-prakhar.omafan` then re-add it; the fan is unaffected either way, because omafan never owned it.

See also [Safety](Safety) for the refusal model, and the repository's `docs/TROUBLESHOOTING.md` for the full table with causes.
