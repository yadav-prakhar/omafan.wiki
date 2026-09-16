# Installation

Three steps, reversible at every one — the undo is written next to each.

```mermaid
flowchart TD
  A["1 · afanctl, once<br/>git clone → makepkg -si<br/>systemctl enable --now afanctl"]
  B["2 · the plugin<br/>omarchy plugin add … --enable"]
  C["3 · verify<br/>omafan-ctl doctor"]
  D["doctor names the failing check<br/>and the exact fix"]
  E["4 · optional<br/>omafan-keybindings install"]

  A --> B --> C
  C -->|any FAIL| D --> C
  C -->|no FAIL| E
```

## Before you start

Run the prerequisite checklist in [Overview](Overview). T2 Macs (`t2fanrd`) are out of scope.

## 1. Install afanctl (once)

afanctl is a separate project. Its packaging lives in `afanctl/packaging/`.

```sh
git clone https://github.com/yadav-prakhar/afanctl.git
cd afanctl/packaging
makepkg -si          # build as your user, install through sudo; never run makepkg as root
sudo systemctl enable --now afanctl
systemctl status afanctl
afanctl status --json
```

What the package installs:

| Path | Purpose |
|---|---|
| `/usr/bin/afanctl` | the binary omafan drives |
| `/usr/lib/systemd/system/afanctl.service` | `Type=notify` with a systemd watchdog and restart-always |
| `/etc/afanctl/afanctl.toml` | config, protected by pacman's `backup=` |
| `/usr/share/afanctl/afanctl.toml.default` | pristine default |
| `/usr/share/polkit-1/rules.d/49-afanctl.rules` | passwordless `pkexec` for `status`, `observe`, `curve` and `hold` to `wheel` in a local active session |

afanctl starts in `observe` (firmware curve). Reads work immediately; writes need that polkit rule.

**Undo:** `sudo systemctl disable --now afanctl`, then remove the `afanctl` package.

## 2. Install the omafan plugin

```sh
omarchy plugin add https://github.com/yadav-prakhar/omafan.git --enable
```

That clones to `~/.config/omarchy/plugins/io.github.yadav-prakhar.omafan/` and enables the `bar-widget`, which defaults to the right-hand bar section.

If nothing appears:

```sh
omarchy plugin enable io.github.yadav-prakhar.omafan --section right
```

> [!TIP]
> After replacing the plugin's files by hand (rsync, `git pull` into the plugin directory), the running shell may keep the old QML in memory. Saving a file under `~/.config/omarchy/plugins/` normally triggers a hot reload; `omarchy-shell shell rescanPlugins` forces one, and `omarchy-restart-shell` is the reliable fallback.

**Undo:** `omarchy plugin remove io.github.yadav-prakhar.omafan`.

## 3. Verify

```sh
OMAFAN_DIR=~/.config/omarchy/plugins/io.github.yadav-prakhar.omafan
"$OMAFAN_DIR/bin/omafan-ctl" doctor --human
```

`doctor` prints one line per check and names the fix for anything that fails. Exit code 0 means no `FAIL`.

![doctor output in a terminal: twelve PASS lines](images/cli-doctor.png)

## 4. Optional — global chords

```sh
"$OMAFAN_DIR/bin/omafan-keybindings" install
```

This writes exactly one managed block into `~/.config/hypr/bindings.lua`, between `-- BEGIN omafan` and `-- END omafan`, then reloads Hyprland and re-reads `hyprctl binds -j` to confirm each chord carries its description. If **any** of the eight chords is already bound to something else, `install` refuses (exit 1), writes nothing, and names the conflict.

```sh
"$OMAFAN_DIR/bin/omafan-keybindings" status    # installed | not-installed | conflict
"$OMAFAN_DIR/bin/omafan-keybindings" remove     # restores bindings.lua
"$OMAFAN_DIR/bin/omafan-keybindings" print      # print the block, touch nothing
```

**Undo:** `remove`, which restores the pre-install file byte-identically when nothing else changed. The backup kept on first install (`~/.local/state/omafan-keybindings/bindings.lua.<stamp>`) can then be deleted.

## Updates

```sh
omarchy plugin update io.github.yadav-prakhar.omafan
```

Update **afanctl** through its own packaging, never through omafan. The plugin renders the afanctl version it drives, so the two cannot silently drift.

## Uninstall

```sh
OMAFAN_DIR=~/.config/omarchy/plugins/io.github.yadav-prakhar.omafan
"$OMAFAN_DIR/bin/omafan-ctl" release                  # hand the fan back to firmware first
"$OMAFAN_DIR/bin/omafan-keybindings" remove           # exits 0 with nothing to do if never installed
omarchy plugin remove io.github.yadav-prakhar.omafan
```

`release` verifies the daemon returns to `mode: observe, manual: false`. The runtime cache under `$XDG_RUNTIME_DIR/omafan/` and the keybinding backup are copies, not state, and may be deleted afterwards. afanctl itself is untouched by the uninstall.
