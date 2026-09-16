# Images — placeholders & what to capture

Every page references these as placeholders (`![desc](images/filename)`). Capture or draw each; file under `images/`.

| Filename | Used on | What it must show | Source / method |
|---|---|---|---|
| `preview.png` | Home, Overview | Full bar + panel together; temp + rpm + preset tint; actual UI at 1.0.0 | Copy from repo `/home/prakhar/Work/tries/2026-09-15-omafan/preview.png`; crop/scale for wiki |
| `bar-widget.png` | Overview | Bar widget alone — show=temp+rpm, tinted state when preset active | Screenshot of `BarWidget.qml` running in Omarchy bar |
| `panel-layout.png` | Overview, Installation | Full panel: 2×3 preset grid, RPM slider, status line, banners, `?` overlay | Screenshot of `Panel.qml` open |
| `preset-grid.png` | Design-Notes, Architecture | The 2×3 preset chip layout with cursor position (correction §6.2) | Screenshot or diagram; label Auto/Floor/Low/Medium/High/Full |
| `architecture-diagram.svg` | Architecture | Component boxes (BarWidget / Panel / Model / CLI / Keybindings / afanctl) + arrows | Draw (SVG) — shows zero `/sys` path, only `pkexec` to afanctl |
| `keybinding-map.png` | Keybindings, Installation | Chord table (SUPER+ALT+T/A/O/L/M/H/X/C) + in-panel cursor (j/k/h/l/1–6) | Table image + small panel crop |
| `safety-boundary.png` | Safety | Layer diagram: omafan → afanctl → polkit → `/sys` (shown crossed out at omafan layer) | Diagram; emphasizes no new privilege |
| `install-flow.png` | Installation | Step flow: clone afanctl → makepkg → systemctl → plugin add → verify | Flowchart / numbered steps |
| `keybinding-block.png` | Installation | `~/.config/hypr/bindings.lua` snippet with `-- BEGIN omafan` / `-- END omafan` block | Screenshot of bindings file |
| `cli-output.png` | CLI | Terminal showing `omafan-ctl status --json` and `doctor` output | Terminal screenshot with JSON + exit code |

## Not yet created; must be added

The folder `images/` does not exist yet in this wiki. Create it and populate with at least:
- `preview.png` (from repo, cropped to wiki size)
- `bar-widget.png`
- `panel-layout.png`
- `preset-grid.png`
- `architecture-diagram.svg`
- `keybinding-map.png`
- `safety-boundary.png`
- `install-flow.png`
- `keybinding-block.png`
- `cli-output.png`

If any image cannot be captured from a live run, draw a labeled diagram in place — the placeholder format accepts either.

## Additional placeholders from subagent exploration (exact files from /tmp/wiki_research.md)

| Filename | Context | Source / capture method |
|---|---|---|
| `bar-widget-live.png` | Bar at live temp+rpm state | BarWidget.qml screenshot |
| `bar-section-right.png` | Bar in right-hand default section | Omarchy bar layout |
| `panel-full.png` | Full open panel (synonym of panel-layout) | Panel.qml screenshot |
| `panel-presets-slider.png` | Presets + slider close-up | Panel crop |
| `panel-degraded.png` | Degraded-state banner visible | Panel with `monitor_only` |
| `panel-offline.png` | Offline-state banner visible | Panel with daemon missing |
| `keyboard-help-overlay.png` | `KeyboardHelp.qml` / `?` overlay | Panel `?` open |
| `install-verified.png` | Post-install `doctor` pass | Terminal after install |
| `state-schema.png` | Model state / preset derivation | DESIGN §6 / Model.js schema |
| `prior-art-comparison.png` | Optional: afanctl vs firmware | Reference only |

Total required: 14 (including existing `preview.png`). All paths under `wiki/images/`.
