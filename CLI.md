# CLI — `bin/omafan-ctl`

Headless; same surface as the panel. Machine-readable JSON; documented exit codes.

## Verbs

| Verb | Example | Meaning |
|---|---|---|
| `status` | `omafan-ctl status` | Full daemon + fan state (JSON) |
| `presets` | `omafan-ctl presets` | Live preset table derived from `hw.json` |
| `doctor` | `omafan-ctl doctor` | Installation / dependency / permission check |
| `preset` | `omafan-ctl preset high` | Apply preset (writes via `pkexec`) |
| `rpm` | `omafan-ctl rpm 3200` | Hold a specific RPM |
| `cycle` | `omafan-ctl cycle` | Next preset |
| `release` | `omafan-ctl release` | Back to firmware auto (`observe`) |

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | Bad arguments |
| 2 | Daemon missing / not running |
| 3 | Write refused (polkit / session not local/active) |
| 4 | Undercooling guard (preset below current RPM on hot machine) |
| 5 | Stale status (`statusStale`; panel blocks) |
| 8 | Undercooling guard — panel confirmation required |

## JSON output (status)

Includes: `daemon_path`, `daemon_version`, `daemon_state` (`observe`/`monitor_only`/`auto_restore_pending`), `fan_rpm`, `cpu_temp`, `current_preset`, `hw_band` (`min_rpm`, `max_rpm`, `step_rpm`), `poll_interval`, `refresh_interval_s`.

![CLI output — placeholder: terminal screenshot of `status --json` + `doctor`](images/cli-output.png)
