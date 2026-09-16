# Architecture

Six components, all under `io.github.yadav-prakhar.omafan`. Exactly one of them talks to afanctl, and none of them writes `/sys`.

## Component map

```mermaid
flowchart LR
  subgraph UI["Omarchy shell — plugin QML, user session"]
    BW["BarWidget.qml<br/>glyph and label, click, wheel, tooltip"]
    PN["Panel.qml<br/>presets, slider, banners, IpcHandler"]
    KH["KeyboardHelp.qml<br/>the ? overlay"]
    MD["Model.js<br/>pure functions, no imports, no I/O"]
  end
  subgraph BIN["plugin bin/ — POSIX sh, user session, no privilege"]
    CTL["omafan-ctl<br/>the only component that talks to afanctl"]
    KB["omafan-keybindings<br/>managed block in bindings.lua"]
  end
  AF["afanctl.service — root<br/>owns the fan, watchdog, auto-restore"]
  SMC["applesmc fan<br/>/sys/devices/platform/applesmc.768"]
  CH["Hyprland chords<br/>SUPER + ALT + T A O L M H X C"]

  BW --> MD
  PN --> MD
  BW -->|spawns| CTL
  PN -->|spawns| CTL
  PN -.->|"?"| KH
  MD -->|"parse, derive, guard"| PN
  CTL -->|"status --json, observe, hold rpm"| AF
  AF --> SMC
  KB --> CH -->|"omafan-ctl preset … / cycle"| CTL
```

**Reads and writes are the same channel.** `BarWidget.qml` and `Panel.qml` each own a Quickshell `Process` that spawns `bin/omafan-ctl`; `Model.js` never touches the outside world — it only parses status JSON and computes values. The CLI decides whether a verb needs `pkexec`.

| Path | What happens |
|---|---|
| **Read** | QML spawns `omafan-ctl status --json` every `poll_seconds`; the CLI reads `afanctl status --json` (world-readable, no `pkexec`) and returns an `omafan.status.v1` document |
| **Write** | A chip, slider or key calls a write verb; the CLI runs `pkexec /usr/bin/afanctl {hold <rpm>\|observe}` through afanctl's polkit rule, then the panel re-reads status |
| **Chords** | Preset and cycle chords call `omafan-ctl` directly, so they keep working while `omarchy-shell` restarts; only the panel toggle goes through shell IPC |

## The components

### `BarWidget.qml` — bar entry point

Declared as `entryPoints.barWidget` in `manifest.json`, default section `right`. Renders the label (`show`), polls on `poll_seconds`, shows the tooltip, and handles click / right-click / wheel. It owns no logic of its own: it reads through `Model` and spawns `omafan-ctl`.

### `Panel.qml` — the panel

`Panel { moduleName: "io.github.yadav-prakhar.omafan"; ipcTarget: "omafan" }`, opened by clicking the widget or through shell IPC. Contains the hero row (CPU temperature, fan rpm, mode), the preset grid, the RPM slider, banner rows, and the footer (`Uptime … · Polls …`). It holds the panel state — `status`, `lastError`, `busy`, `pendingRpm`, `focusSection`, `selectedIndex`, `cursorActive`, `helpOpen`, `pollSeconds` — and the only `IpcHandler` in the plugin:

| IPC method | Effect |
|---|---|
| `toggle` / `open` / `close` | show or hide the panel |
| `preset <name>` | apply a preset; returns `ok: med 4200 rpm` or `error: <message>` |
| `rpm <value>` | hold a specific rpm |
| `release` | back to firmware auto |
| `refresh` | re-read status now |
| `state` | the last `omafan.status.v1` document, verbatim |

Slider writes are debounced by roughly 300 ms; the undercooling confirmation self-disarms after 10 s; commands that do not answer within 20 s surface as a banner that names `omafan-ctl doctor` rather than hanging.

### `KeyboardHelp.qml` — the `?` overlay

A child item of `Panel.qml`, opened by `helpOpen`. It lists the in-panel keys; `Esc` closes the overlay first, then the panel.

### `Model.js` — pure logic

No QtQuick import, no QML types, no side effects, no I/O — so the same file is source-evaluated by the Node test harness. It provides the preset ladder, rpm↔slider conversions, status parsing, the staleness predicate (`isStateStale`), the undercooling guard (`isUndercoolingHot`, `undercoolingWarning`) and all formatting.

### `bin/omafan-ctl` — the only afanctl client

POSIX `sh`. Implements every verb the panel and the chords use, emits `omafan.status.v1` / `omafan.presets.v1` / `omafan.action.v1` / `omafan.doctor.v1` JSON, and owns the exit-code contract. See [CLI](CLI).

### `bin/omafan-keybindings` — chord installer

Writes, checks and removes one managed block in `~/.config/hypr/bindings.lua`, then reloads Hyprland. Conflict-detected, idempotent, byte-identical restore on removal. See [Keybindings](Keybindings).

### `afanctl` — external, root-owned

The daemon that actually owns the fan. omafan drives it only through `status --json`, `observe` and `hold <integer-rpm>`; `curve` exists in afanctl's polkit rule but omafan never uses it. The daemon itself provides per-poll verify and re-assert, an async AUTO restore on death, a systemd watchdog, and startup reconciliation to AUTO.

## Daemon states the panel renders

```mermaid
stateDiagram-v2
  [*] --> observe
  observe --> hold: preset or slider
  hold --> observe: release, SUPER+ALT+A, or release_after_minutes
  hold --> auto_restore_pending: the hold could not be re-verified
  auto_restore_pending --> observe: restore verified on the next poll
  observe --> monitor_only: repeated verified-write failures
  monitor_only --> observe: systemctl restart afanctl
  note right of monitor_only
    reads only — the panel disables
    every write and shows the fix
  end note
```

`observe` and `hold` are usable modes; `monitor_only` and `auto_restore_pending` mean **read-only** until the daemon recovers.

## File map

| Path | Role |
|---|---|
| `manifest.json` | plugin identity, `kinds: ["bar-widget"]`, the three settings |
| `BarWidget.qml` | bar entry point |
| `Panel.qml` | the panel, its polling and the single `IpcHandler` |
| `Model.js` | pure logic, shared with the tests |
| `KeyboardHelp.qml` | the `?` key-map overlay |
| `bin/omafan-ctl` | the only afanctl client |
| `bin/omafan-keybindings` | managed chord block installer |
| `docs/*.md` | architecture, keybindings, safety, install, troubleshooting, testing, publishing, prior art |
| `tests/*` | every automated test; none of them writes to hardware |
| `README.md`, `CHANGELOG.md`, `DESIGN.md`, `LICENSE` | operator docs and the frozen contracts |
