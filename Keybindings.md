# Keybindings

Everything the pointer can do, a key can do. The panel is navigable without a mouse; the eight global chords work from anywhere.

## In the panel

The `?` overlay lists these inside the panel itself.

![The ? key-map overlay over the presets](images/panel-keymap.png)

| Key | Action |
|---|---|
| `j` / `↓` | move the cursor down a section (presets → slider) |
| `k` / `↑` | move the cursor up a section |
| `h` / `←` | presets: previous preset · slider: −1 step (100 rpm) |
| `l` / `→` | presets: next preset · slider: +1 step |
| `Shift` + `h` / `l` | slider: ±500 rpm |
| `Enter` / `Space` | presets: apply the focused preset (a second press confirms an undercooling-risk preset) · slider: apply the current value |
| `1` … `6` | apply `auto`, `floor`, `low`, `med`, `high`, `full` directly |
| `c` | cycle presets forward — `auto → floor → low → med → high → full → auto` |
| `r` | refresh status now |
| `?` | toggle this key map |
| `Esc` | close the key map if open, otherwise close the panel |
| `Tab` / `Shift+Tab` | switch to the next / previous bar panel |
| mouse | hover sets the cursor, click applies, wheel on the slider steps ±1 |

The six preset chips are laid out as a 2×3 grid that the cursor treats as **one row**: `h`/`l` walk the chips, `k`/`j` leave the row. The grid shape is a rendering decision — the panel is wide enough for three columns but not for six.

## Global chords

Eight chords, all `SUPER + ALT + …`, installed by `bin/omafan-keybindings` into `~/.config/hypr/bindings.lua`.

| Chord | Action | What it runs |
|---|---|---|
| `SUPER + ALT + T` | toggle the fan panel | `omarchy-shell omafan toggle` |
| `SUPER + ALT + A` | fans auto (firmware) — the escape hatch | `omafan-ctl preset auto --notify` |
| `SUPER + ALT + O` | fans floor | `omafan-ctl preset off --notify` |
| `SUPER + ALT + L` | fans low | `omafan-ctl preset low --notify` |
| `SUPER + ALT + M` | fans medium | `omafan-ctl preset med --notify` |
| `SUPER + ALT + H` | fans high | `omafan-ctl preset high --notify` |
| `SUPER + ALT + X` | fans full | `omafan-ctl preset full --notify` |
| `SUPER + ALT + C` | cycle presets | `omafan-ctl cycle --notify` |

The preset and cycle chords call `omafan-ctl` **directly**, so they keep working while `omarchy-shell` restarts; only the panel toggle goes through shell IPC. Every chord that writes also sends a desktop notification, so a chord pressed by accident is visible.

Note the ids: `O` is the **floor** preset (id `off`, label `Floor (hardware floor)`); the preset that returns the fan to the firmware is `A` (`auto`).

## The managed block

`install` writes exactly one block into `~/.config/hypr/bindings.lua` and touches nothing else — this is the real block from the reference machine, abridged only in that each `o.bind` line is shown once:

```lua
-- BEGIN omafan
-- omafan fan keybindings (plugin io.github.yadav-prakhar.omafan, helper: …/bin/omafan-ctl)
-- Remove with: …/bin/omafan-keybindings remove
-- Managed by bin/omafan-keybindings; edits inside this block are overwritten.
o.bind("SUPER + ALT + T", "omafan: toggle fan panel", "omarchy-shell omafan toggle")
o.bind("SUPER + ALT + A", "omafan: fans auto (firmware)", "…/bin/omafan-ctl preset auto --notify")
o.bind("SUPER + ALT + O", "omafan: fans floor", "…/bin/omafan-ctl preset off --notify")
o.bind("SUPER + ALT + L", "omafan: fans low", "…/bin/omafan-ctl preset low --notify")
o.bind("SUPER + ALT + M", "omafan: fans medium", "…/bin/omafan-ctl preset med --notify")
o.bind("SUPER + ALT + H", "omafan: fans high", "…/bin/omafan-ctl preset high --notify")
o.bind("SUPER + ALT + X", "omafan: fans full", "…/bin/omafan-ctl preset full --notify")
o.bind("SUPER + ALT + C", "omafan: cycle fan presets", "…/bin/omafan-ctl cycle --notify")
-- END omafan
```

The `…` above stands for the absolute plugin path (`~/.config/omarchy/plugins/io.github.yadav-prakhar.omafan`); the file itself always contains the full path.

```sh
omafan-keybindings status    # installed | not-installed | conflict, plus a per-chord verdict
omafan-keybindings install   # refuses with exit 1 if any chord is already bound elsewhere
omafan-keybindings remove    # byte-identical restore when nothing else changed
omafan-keybindings print     # print the block, touch nothing
```

After a change it runs `hyprctl reload` and re-reads `hyprctl binds -j` to confirm each chord carries its omafan description. The first install keeps a timestamped backup of `bindings.lua` under `~/.local/state/omafan-keybindings/`.

## How "verified free" was established

All eight chords were checked against the live compositor (`hyprctl binds -j` — 175 bound chords at the time) **and** against the Omarchy default and user Lua sources. Every `SUPER + digit` combination is already taken, which is why omafan avoids digits entirely for its global chords.

> [!NOTE]
> That free-chord analysis is **reconnaissance evidence, not a test**. The repository's automated keybinding test uses a stub helper; it cannot and does not consult the live compositor. `install` re-checks for conflicts at run time and refuses rather than shadowing an existing binding.
