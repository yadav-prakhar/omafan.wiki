# Safety

The one-sentence version: **omafan never owns the fan.** It sends afanctl the same two commands a person would type (`observe`, `hold <rpm>`) and renders whatever the daemon reports afterwards.

## The privilege boundary

omafan adds **no** privileged surface at all.

```mermaid
flowchart TB
  P["omafan plugin — your session<br/>no /sys writes · no udev rule · no sudoers entry<br/>no setuid binary · no root-owned helper · never runs as root"]
  K["pkexec /usr/bin/afanctl hold rpm or observe<br/>the only write path · via afanctl's existing 49-afanctl.rules"]
  A["afanctl.service — root<br/>owns the fan, verifies and re-asserts every poll,<br/>async AUTO restore on death, systemd watchdog"]
  S["applesmc fan<br/>/sys/devices/platform/applesmc.768"]

  P -->|"reads: afanctl status --json, world-readable, no pkexec"| A
  P --> K --> A --> S
```

- The polkit rule it relies on (`/usr/share/polkit-1/rules.d/49-afanctl.rules`) belongs to afanctl and is the same rule any human `afanctl hold` call uses. It grants `status`, `observe`, `curve` and `hold <integer-rpm>` to `wheel` members in a local, active session.
- omafan uses only `status`, `hold` and `observe`. It never calls `curve` — the verb is not in its vocabulary.
- Read verbs (`status`, `presets`, `doctor`) run **without** `pkexec`.
- If the rule is missing, or the session is not local and active, the write fails cleanly: exit 3, one human line, and the JSON error envelope. There is no fallback and no escalation.

## What omafan writes outside its own directory

| Path | When | Undo |
|---|---|---|
| `~/.config/hypr/bindings.lua` — one managed block | `omafan-keybindings install` | `remove`, byte-identical restore |
| `~/.local/state/omafan-keybindings/bindings.lua.<stamp>` | first install; backup only | delete |
| `$XDG_RUNTIME_DIR/omafan/hw.json` (fallback `/tmp/omafan-<uid>/hw.json`) | while learning the fan band | 24 h TTL; delete any time |
| `~/.config/omarchy/shell.json` | `omarchy plugin enable` — written by the shell, not by omafan | `omarchy plugin remove …` |
| the plugin directory itself | the installer | `omarchy plugin remove …` |

It writes **nothing** into `/run/afanctl`; it only reads the daemon's `state.json`. The plugin never creates or edits a command file there.

## Refusals

The panel disables writes and shows a banner; the CLI exits with the matching code. Nothing here degrades silently into a write.

| Situation | What happens | Exit code |
|---|---|---|
| Daemon degraded — `monitor_only` or `auto_restore_pending` | every write refused; banner names the `systemctl` fix | `6` |
| Daemon offline / runtime state unreadable | reads only; `status` still prints a document with `daemon.running: false` | `5` |
| Undercooling risk — `t_eff_c ≥ 80 °C` and the target is below the current rpm | refused on the first attempt, with the temperature, current rpm, requested rpm and a safer alternative | `8` |
| rpm outside the hardware band | refused | `7` |
| Polkit / session refusal | refused, one human line, no escalation | `3` |
| afanctl missing or not executable | refused | `4` |
| Status too old to trust | reads still render; writes are refused until a fresh read | — |

`--force` overrides refusals 6, 7 and 8 on the CLI, where you are typing deliberately. The panel has no `--force`: an undercooling-risk preset needs a second `Enter` or click within 10 s, and the degraded latch cannot be bypassed at all.

## The undercooling guard

On a hot machine a preset can command *less* airflow than the firmware is already delivering, so the first attempt is refused rather than obeyed:

- **Trigger:** `t_eff_c ≥ 80 °C` **and** the requested rpm is below the fan's current rpm.
- **CLI:** exit 8, with the warning text naming the numbers. `--force-undercooling` overrides only this refusal; `--force` overrides it along with the degraded and out-of-band refusals.
- **Panel:** the same `--force-undercooling` path is used after a deliberate second `Enter` or click inside the 10 s window.
- **Unreadable sensors are treated as "not hot", never as "unsafe"** — a missing temperature cannot deadlock the panel, it only removes the guard.

## Key guarantees

- The fan is **never** changed by plugin startup; a preset applies only on an explicit chip, slider, chord or CLI action.
- `release_after_minutes` (default `0` = never) is opt-in and only starts counting after an explicit write.
- The hardware cache is a cache, never the source of truth: the source is afanctl, re-read on every poll.
- `Floor` means the hardware floor. The fan cannot be stopped through this interface, and no surface claims it can.
- There is always a keyboard-only way back to firmware auto — `SUPER + ALT + A`, or `omafan-ctl release`, both of which work even if `omarchy-shell` is dead.
