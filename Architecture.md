# Architecture

Six components, all under `io.github.yadav-prakhar.omafan`. Nothing writes `/sys`; the daemon owns the fan.

## Component map

```
BarWidget.qml  ──►  Panel.qml  ──►  Model.js  ◄──  bin/omafan-ctl  ◄──  afanctl (external daemon)
    │                   │                   │
    └─ live bar ────────┴─ full panel ────┘
         (show, poll)     (presets, slider, banners, ? overlay)
```

### 1. BarWidget.qml

Entry point (`manifest.json` `entryPoints.barWidget`). Renders live temperature / RPM with tint when a manual hold is active. Options: `show`, `poll_seconds`, `release_after_minutes`. Calls `Model` for reads; never writes directly.

### 2. Panel.qml

Full panel (opened via bar click or chord). Contains:
- **Preset grid** — six chips (Auto / Floor / Low / Medium / High / Full), 2×3 layout; cursor treats the whole grid as a single row (`j`/`k` navigate within, digits jump direct — DESIGN §6.2 correction). Each chip derives its RPM from the live `hw.json` band (`min_rpm` + `step_rpm` multiples, clamped to `max_rpm`).
- **RPM slider** — debounced write via `pkexec`; disabled while daemon is degraded (`monitor_only` / `auto_restore_pending`).
- **Status bar** — live daemon state, current preset, fan RPM, CPU temp, version of afanctl.
- **Banners** — degraded / offline / undercooling-guard / stale states, each with an exact fix command.
- **Key-map overlay** (`?`) — in-panel cursor help (j/k/h/l, 1–6, c/r/?, chord list).

### 3. Model.js

State machine + I/O. Reads `afanctl status --json`; writes via `pkexec /usr/bin/afanctl`. Handles:
- `statusStale` (runtime-fatal panel blocker when `interval_s > max(5, 3*interval)` and `interval_s > 1`; corrected in R1-2).
- Load limits (`load_limits` in write path; R1-3).
- Preset derivation from live fan band.
- Free-chord analysis (recon evidence, not a test — DESIGN §7 correction): every chord verified against compositor bindings; no false positives.

### 4. bin/omafan-ctl

Headless CLI (same verbs as panel). Returns machine-readable JSON; exit codes documented (0/1/2/3/4/5/8). Used in tests (`tests/ctl.test.sh`) with a fake `afanctl` stub.

### 5. bin/omafan-keybindings

Installer / remover for `~/.config/hypr/bindings.lua`. Conflict detection; byte-identical restore when nothing else changed. Writes a single block (`-- BEGIN omafan` … `-- END omafan`).

### 6. External: afanctl (`afanctl.service`)

Root-owned daemon (`/usr/bin/afanctl`). Omafan drives it only via documented commands: `status --json`, `observe`, `hold <integer-rpm>`. No direct `/sys` access; no `curve` used by omafan.

![architecture diagram — placeholder: component boxes + data flow to afanctl](images/architecture-diagram.svg)
