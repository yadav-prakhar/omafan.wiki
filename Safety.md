# Safety

One sentence: **omafan never owns the fan.** It sends `afanctl` the same two commands a person would type (`observe`, `hold <rpm>`), and renders what the daemon reports.

## 1. The privilege boundary

omafan adds **no** privileged surface:

- No udev rule, no polkit rule, no sudoers entry, no setuid binary, no root-owned helper.
- Never runs as root; never asks to.
- Never writes `/sys`, `/etc`, or installs a systemd unit.
- The only privileged operation is `pkexec /usr/bin/afanctl {hold <rpm>|observe}` through afanctl's **existing, auditable** `49-afanctl.rules`. That rule grants `status [--json]`, `observe`, `curve`, `hold <integer-rpm>` to `wheel` members in a local, active session. omafan uses only `status`, `hold`, `observe`; never `curve`.
- Read verbs (`status`, `presets`, `doctor`) run **without** `pkexec`; `afanctl status --json` is world-readable.

If the polkit rule is missing or the session is not local/active, the write fails cleanly with exit 3, a human line, and the JSON error envelope. No fallback.

![privilege boundary — placeholder: omafan layer vs afanctl layer vs /sys](images/safety-boundary.png)

## 2. What omafan writes (outside plugin dir)

| Path | When | Undo |
|---|---|---|
| `~/.config/hypr/bindings.lua` (single block) | `omafan-keybindings install` | `remove`; byte-identical restore |
| `~/.local/state/omafan-keybindings/bindings.lua.<stamp>` | first install, backup only | delete |
| `$XDG_RUNTIME_DIR/omafan/hw.json` (or `/tmp/omafan-<uid>/hw.json`) | `status` learning fan band | 24 h TTL; delete |
| `~/.config/omarchy/shell.json` | `omarchy plugin enable` (shell's command) | `omarchy plugin remove ...` |
| plugin directory itself | installer | `omarchy plugin remove ...` |

It writes **nothing** to `/run/afanctl`; it passes `AFANCTL_RUNTIME_DIR` as an env var, never creates/edits `cmd.json`.

## 3. Refusals (panel disables writes / banner shown)

- **Degraded daemon** (`monitor_only` or `auto_restore_pending`): writes disabled; banner with exact fix command.
- **Offline daemon**: reads only; banner.
- **Undercooling guard** (preset below current RPM on hot machine): exit 8 / panel confirmation; prevents setting fan lower than running when core temp is high.
- **Stale status** (`statusStale`, `interval_s > max(5, 3*interval)` with `interval_s > 1`): panel blocks until fresh read; corrected R1-2.
- **Write refused by polkit**: exit 3; no silent escalation.

## 4. Key guarantees (from DESIGN §8)

- Fan is never silently changed by plugin startup; preset only applies on explicit user action (chip or slider).
- `release_after_minutes` timer is opt-in (default 0) and only applies after an explicit write.
- `hw.json` is a cache, not the source of truth; source is `afanctl` directly.
