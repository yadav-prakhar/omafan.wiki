# Keybindings

Verified free against the live compositor (free-chord analysis — recon evidence, not a test — DESIGN §7 corrected).

## In-panel cursor (works without pointer)

Inside Panel (`?` for overlay):

| Key | Action |
|---|---|
| `j` / `↓` | Down (next preset in 2×3 grid; treats grid as one row per correction) |
| `k` / `↑` | Up |
| `h` / `←` | Left |
| `l` / `→` | Right |
| `1`–`6` | Direct preset: 1=Auto, 2=Floor, 3=Low, 4=Medium, 5=High, 6=Full |
| `c` | Cycle through presets |
| `r` | Refresh status from `afanctl` |
| `?` | Show / hide key-map overlay |
| `Enter` / `Space` | Confirm selected preset / slider value |

## Global chords (verified free)

`SUPER+ALT+{key}` — never shadowed by compositor bindings.

| Chord | Action |
|---|---|
| `SUPER+ALT+T` | Toggle bar temp display |
| `SUPER+ALT+A` | Auto (firmware) preset |
| `SUPER+ALT+O` | Observe / release (back to firmware curve) |
| `SUPER+ALT+L` | Low preset |
| `SUPER+ALT+M` | Medium preset |
| `SUPER+ALT+H` | High preset |
| `SUPER+ALT+X` | Full preset |
| `SUPER+ALT+C` | Cycle preset |

Verified in an active session; conflicts detected by `omafan-keybindings install`; restore is byte-identical.

![keybinding map — placeholder: chord table + in-panel cursor diagram](images/keybinding-map.png)
