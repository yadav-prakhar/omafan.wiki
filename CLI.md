# CLI — `bin/omafan-ctl`

Headless, same surface as the panel, JSON by default. It is the only component that talks to afanctl, which makes it the thing to reach for in scripts, tests and bug reports.

```sh
OMAFAN_DIR=~/.config/omarchy/plugins/io.github.yadav-prakhar.omafan
"$OMAFAN_DIR/bin/omafan-ctl" <verb> [options]
```

## Verbs

| Verb | Example | Meaning |
|---|---|---|
| `status` | `omafan-ctl status` | full daemon, fan and thermal state — `omafan.status.v1` |
| `presets` | `omafan-ctl presets --human` | the derived preset ladder and slider band — `omafan.presets.v1` |
| `doctor` | `omafan-ctl doctor` | install, dependency and permission check — `omafan.doctor.v1` |
| `preset` | `omafan-ctl preset med` | apply a preset (`auto`, `off`, `low`, `med`, `high`, `full`); writes via `pkexec` |
| `rpm` | `omafan-ctl rpm 3200` | hold a specific rpm inside the hardware band |
| `cycle` | `omafan-ctl cycle` | next preset in ladder order, wrapping |
| `release` | `omafan-ctl release` | alias of `preset auto` — hand the fan back to firmware |
| `version` | `omafan-ctl --version` | print the CLI version |

`status`, `presets` and `doctor` are read-only and never call `pkexec`. Everything else is a write verb, and every write verb re-reads nothing on its own — the panel does that.

## Options

| Option | Effect |
|---|---|
| `--json` / `--human` | output format (default `json`) |
| `--notify` / `--no-notify` | desktop notification on completion, via `notify-send` when present |
| `--force` | override the degraded (6), out-of-band (7) and undercooling (8) refusals |
| `--force-undercooling` | override **only** the undercooling refusal (8) — this is the path the panel's heat confirmation uses, so it cannot bypass the degraded latch or the hardware band |
| `--dry-run` | print the argv that would run, then exit 0 |
| `--afanctl <path>` | afanctl binary to drive (default `afanctl` on `PATH`) |
| `--runtime-dir <dir>` | directory holding the daemon's `state.json` (default `/run/afanctl`) |
| `--pkexec <path\|none>` | privilege runner for writes (`none` runs afanctl directly — tests and development only) |
| `--config <path>` | passed through to afanctl when supplied |

## Exit codes

| Code | Meaning |
|---|---|
| `0` | success |
| `1` | runtime failure |
| `2` | usage error |
| `3` | authorisation denied or cancelled |
| `4` | afanctl missing or not executable |
| `5` | daemon not running, runtime dir unreadable, or `state.json` absent |
| `6` | daemon degraded — `monitor_only` or `auto_restore_pending`; writes refused |
| `7` | rpm outside `[fan_min_rpm, fan_max_rpm]`; writes refused |
| `8` | refused as an undercooling risk |

> [!IMPORTANT]
> `status` still prints its document when the daemon is down — it exits `5` with `daemon.running: false` inside the document. Scripts should read the document rather than key off the exit code alone. A **write** verb exits `5` without writing anything when the daemon is down.

## Typical session

```sh
"$OMAFAN_DIR/bin/omafan-ctl" status --human         # what is the fan doing right now
"$OMAFAN_DIR/bin/omafan-ctl" presets --human        # the ladder, in rpm
"$OMAFAN_DIR/bin/omafan-ctl" preset med --notify    # hold 4200 rpm
"$OMAFAN_DIR/bin/omafan-ctl" rpm 3000 --notify      # hold 3000 rpm (renders as custom)
"$OMAFAN_DIR/bin/omafan-ctl" release                # back to firmware auto
"$OMAFAN_DIR/bin/omafan-ctl" preset med --dry-run   # show the argv, run nothing
```

## Real output

`doctor --human`, on a healthy machine (all twelve checks pass, exit 0):

![doctor output: twelve PASS lines in a terminal](images/cli-doctor.png)

```text
PASS	afanctl_present	/usr/bin/afanctl
PASS	afanctl_version	0.1.0
PASS	daemon_running	state.json present at /run/afanctl (mode observe)
PASS	state_fresh	state.json is 0s old
PASS	pkexec_present	/usr/bin/pkexec
PASS	polkit_rule	/usr/share/polkit-1/rules.d/49-afanctl.rules
PASS	pkexec_write_path	polkit authorises /usr/bin/afanctl status --json in 22 ms
PASS	applesmc	applesmc device present
PASS	coretemp	coretemp hwmon present
PASS	hw_limits	fan band 1200..7200
PASS	shell_ipc	/usr/share/omarchy/bin/omarchy-shell present; panel IPC target 'omafan' can work
PASS	keybindings	managed block present in /home/prakhar/.config/hypr/bindings.lua
```

`status --json`, trimmed to the stable fields (real output, numbers change per poll):

```json
{
  "schema": "omafan.status.v1",
  "ok": true,
  "afanctl": { "path": "/usr/bin/afanctl", "present": true, "version": "0.1.0" },
  "daemon": {
    "running": true, "mode": "observe",
    "monitor_only": false, "auto_restore_pending": false,
    "uptime_s": 9778, "polls": 9778, "state_age_s": 0, "state_stale": false
  },
  "hardware": { "fan_min_rpm": 1200, "fan_max_rpm": 7200 },
  "fan": { "rpm": 1200, "target_rpm": null, "manual": false },
  "thermal": { "t_eff_c": 59.0, "sensors": [] },
  "hold": { "active": false, "preset": null, "rpm": null }
}
```

`presets --json` — the ladder and the slider band, both derived from the live hardware:

```json
{
  "schema": "omafan.presets.v1",
  "fan_min_rpm": 1200,
  "fan_max_rpm": 7200,
  "presets": [
    { "id": "auto", "label": "Auto (firmware)", "rpm": null, "kind": "release" },
    { "id": "off",  "label": "Floor (hardware floor)", "rpm": 1200, "kind": "hold" },
    { "id": "low",  "label": "Low",    "rpm": 2700, "kind": "hold" },
    { "id": "med",  "label": "Medium", "rpm": 4200, "kind": "hold" },
    { "id": "high", "label": "High",   "rpm": 5700, "kind": "hold" },
    { "id": "full", "label": "Full",   "rpm": 7200, "kind": "hold" }
  ],
  "slider": { "min_rpm": 1200, "max_rpm": 7200, "step_rpm": 100 }
}
```

`status --human` and `presets --human` in a real terminal:

![status and presets human output in a terminal](images/cli-state-presets.png)

## Shell IPC — the same verbs without a shell

The panel exposes one IPC target, `omafan`, which mirrors the panel:

```sh
omarchy-shell omafan toggle          # open if closed, close if open
omarchy-shell omafan open
omarchy-shell omafan close
omarchy-shell omafan refresh
omarchy-shell omafan preset med
omarchy-shell omafan rpm 3000
omarchy-shell omafan release
omarchy-shell omafan state           # the last omafan.status.v1 document, verbatim
```

`preset` and `rpm` return a string — `ok: med 4200 rpm` on success, `error: <message>` otherwise — so a script can tell an applied write from a refused one.
