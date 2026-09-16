# Installation

Reversible at every step. The undo is written next to each step.

## Before you start

Run the checklist from [Overview](Overview.md). T2 Macs (`t2fanrd`) are out of scope.

## 1. Install afanctl (once)

afanctl is a separate project (`yadav-prakhar/afanctl`). Its packaging lives at `afanctl/packaging/`.

```sh
git clone https://github.com/yadav-prakhar/afanctl.git
cd afanctl/packaging
makepkg -si          # build as user, install via sudo; never run makepkg as root
sudo systemctl enable --now afanctl
systemctl status afanctl
afanctl status --json
```

Package installs:

| Path | Purpose |
|---|---|
| `/usr/bin/afanctl` | binary omafan drives |
| `/usr/lib/systemd/system/afanctl.service` | `Type=notify`, watchdog, restart-always |
| `/etc/afanctl/afanctl.toml` | config (pacman `backup=` protected) |
| `/usr/share/afanctl/afanctl.toml.default` | pristine default |
| `/usr/share/polkit-1/rules.d/49-afanctl.rules` | passwordless `pkexec` for `status`, `observe`, `curve`, `hold` to `wheel` in local session |

afanctl starts in `observe` (firmware curve); reads work immediately, writes require the polkit rule.

Undo: `sudo systemctl disable --now afanctl`; remove `afanctl` package.

![install flow — placeholder: step diagram from clone → makepkg → systemctl → verify](images/install-flow.png)

## 2. Install omafan plugin

```sh
omarchy plugin add https://github.com/yadav-prakhar/omafan.git --enable
```

Clones to `~/.config/omarchy/plugins/io.github.yadav-prakhar.omafan/`; enables the `bar-widget` defaulting to the right-hand section.

If it does not appear:

```sh
omarchy plugin enable io.github.yadav-prakhar.omafan --section right
```

Verify:

```sh
OMAFAN_DIR=~/.config/omarchy/plugins/io.github.yadav-prakhar.omafan
"$OMAFAN_DIR/bin/omafan-ctl" doctor
```

Undo: `omarchy plugin remove io.github.yadav-prakhar.omafan`.

## 3. (Optional) Global keyboard shortcuts

```sh
"$OMAFAN_DIR/bin/omafan-keybindings" install
```

Writes only a `-- BEGIN omafan` … `-- END omafan` block in `~/.config/hypr/bindings.lua`. Conflict-detected; restore is byte-identical when nothing else changed.

Undo: `bin/omafan-keybindings remove`; also delete backup `~/.local/state/omafan-keybindings/bindings.lua.<stamp>`.

![keybinding block — placeholder: hypr bindings snippet around omafan block](images/keybinding-block.png)

## Settings (after install)

Edit `~/.config/omarchy/shell.json` or use the panel / CLI. Key settings (from `manifest.json` schema):

| Key | Type | Range | Default | Meaning |
|---|---|---|---|---|
| `show` | enum | `icon`/`temp`/`rpm`/`temp+rpm` | `temp` | Bar display |
| `poll_seconds` | int | 1–10 | 2 | Refresh interval |
| `release_after_minutes` | int | 0–240 | 0 | Auto-return to firmware auto after N min (0 = never) |

## Updates

```sh
omarchy plugin update io.github.yadav-prakhar.omafan
# or refresh manually in the plugin directory and restart shell
```

The plugin reports the afanctl version it drives; they cannot silently drift.
