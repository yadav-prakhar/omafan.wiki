# Screenshots

Every image in this wiki is a **real capture** from the reference machine (MacBookPro14,1 "A1708", Omarchy `4.0.0.alpha`, afanctl `0.1.0`, omafan `1.0.0` at commit `5447587`), taken on 2026-09-16. Nothing here is a mock-up.

| Image | Used on | What it shows | How it was captured |
|---|---|---|---|
| `images/hero.png` | [Home](Home) | the desktop with the panel open, bar widget in the bar | full-screen `grim` while `omarchy-shell omafan open` was active, downscaled |
| `images/panel.png` | [Overview](Overview) | the panel: six chips, rpm per chip, legend, slider, uptime footer | `grim` with the panel open, cropped to the panel (the bar row is trimmed off) |
| `images/panel-keymap.png` | [Keybindings](Keybindings) | the `?` key-map overlay over the panel | `wtype '?'` into the focused panel, then `grim` and crop |
| `images/bar-widget.png` | [Overview](Overview) | the widget alone, default `show=temp` | `grim` of the bar, cropped to the widget's columns and zoomed 4× |
| `images/bar-widget-temprpm.png` | [Overview](Overview) | the same widget with `show=temp+rpm` | setting changed with `omarchy bar set … show temp+rpm`, captured, then restored |
| `images/cli-doctor.png` | [Installation](Installation), [CLI](CLI) | `omafan-ctl doctor --human`, twelve `PASS` lines | a fresh `foot` window, commands typed into it, `grim`, cropped to the text |
| `images/cli-state-presets.png` | [CLI](CLI) | `status --human` and `presets --human` in a real shell | same session, after `clear` |

The folder holds exactly those seven files; the wiki references no image that is not there.

## Not captured, and why

| Candidate | Why it is not in the wiki |
|---|---|
| The tinted bar widget (hold active) | the tint only exists while the fan is genuinely held off the firmware curve, which means writing to real hardware. Documented in text instead — [Overview](Overview). |
| Degraded / offline banner rows | they need a real daemon fault (`monitor_only`, a pending auto-restore, a stopped daemon) on a machine that is otherwise healthy. Described in [Safety](Safety) and [Troubleshooting](Troubleshooting). |
| The bar tooltip | a transient hover surface; it would mean synthesising a pointer hover for a screenshot. |
| The `bindings.lua` block | shown as a code block in [Keybindings](Keybindings) instead — the text is exact and copy-pasteable, which is more useful than a picture of it. |
| Component / privilege / state diagrams | drawn as **Mermaid** inside the pages ([Architecture](Architecture), [Safety](Safety), [Installation](Installation)) so they render natively in the wiki, stay readable on any screen, and can be edited as text instead of redrawn. |

## Re-capturing them

The captures are reproducible; nothing was staged.

```sh
export XDG_RUNTIME_DIR=/run/user/$(id -u)

# the panel and the key map
omarchy-shell omafan open
sleep 2 && grim /tmp/open.png                 # 2560x1600 on this display
wtype '?'                                     # panel must have focus
sleep 1 && grim /tmp/keymap.png

# the bar widget (cropped to the widget columns, zoomed 4x)
grim /tmp/bar.png
magick /tmp/bar.png -crop 134x48+1924+0 +repage -resize 400% bar-widget.png

# the CLI, in a real terminal
foot -w 104x24 -f "monospace:size=13" -e sh -c '
  OMAFAN_DIR=~/.config/omarchy/plugins/io.github.yadav-prakhar.omafan
  "$OMAFAN_DIR/bin/omafan-ctl" doctor --human | less -R'
```

Notes that save time: the panel is a layer surface, so `hyprctl clients` will not list it — find it by diffing a capture with the panel open against one with it closed (`magick a.png b.png -compose difference -composite -threshold 8% -format "%@" info:` returns its bounding box). And after replacing files in the plugin directory by hand, the running shell can keep the old QML in memory: `omarchy-shell shell rescanPlugins`, or `omarchy-restart-shell` when that is not enough.

> [!NOTE]
> The repository's `preview.png` (the README hero) and the images under
> `docs/images/` were refreshed from the same captures this wiki uses, so the repo
> and the wiki now show the current build. Both previously showed an older build
> whose second preset chip read `Off (floor)`.
