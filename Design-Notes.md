# Design notes

Why the pieces behave the way they do, and which review findings changed them. The frozen contracts live in the repository's `DESIGN.md`; this page is the operator's summary.

## How the presets are derived

Presets are **computed from the live hardware band**, never hard-coded, so the same code is correct on any pre-T2 Mac. The band (`fan_min_rpm`, `fan_max_rpm`) comes from `afanctl status --json` and is cached for 24 h (`CACHE_TTL_S = 86400`).

| id | Label | Kind | rpm |
|---|---|---|---|
| `auto` | Auto (firmware) | release | — → `afanctl observe` |
| `off` | Floor (hardware floor) | hold | `fan_min_rpm` |
| `low` | Low | hold | `round(min + 0.25 × (max − min))` |
| `med` | Medium | hold | `round(min + 0.50 × (max − min))` |
| `high` | High | hold | `round(min + 0.75 × (max − min))` |
| `full` | Full | hold | `fan_max_rpm` |

On the reference machine (`fan1_min = 1200`, `fan1_max = 7200`) that is `floor 1200 · low 2700 · med 4200 · high 5700 · full 7200`.

Three rules fall out of that model:

- **`floor` is not "fan off".** The SMC floor is `fan1_min`; sysfs cannot stop the fan. Every surface that renders the preset says `Floor (hardware floor)` and never claims the fan is stopped.
- **Presets are floors, not quiet modes.** The firmware idles near 1787 rpm here, so `low` (2700) is *louder* than auto. `auto` is the only quiet option, and the panel legend says so.
- **A hold that matches no preset renders as `custom`** — a slider position, for example. `cycle` treats `custom` as `off` and steps forward from there.

The slider covers `[fan_min_rpm, fan_max_rpm]` with `step_rpm = 100`: one step per key press, five steps (500 rpm) with `Shift`.

## When a status is too old to trust

`isStateStale(ageSeconds)` is true when the age exceeds the staleness limit, and **true for an unreadable or negative age** — refusing a write is safer than trusting a timestamp that could not be read.

- The CLI's limit is `max(5 s, 3 × interval_s)`, where `interval_s` is the daemon's own poll interval cached from `afanctl status --json`.
- When the interval is unknown, the flat **5 s** floor applies, which is the conservative direction here (`interval_s = 1` → 5 s).
- `Model.js` implements the 5 s floor for the panel's stale banner and its write block.

## Corrections that changed this design

| Finding | Correction |
|---|---|
| **R1-2** — a healthy but slow-polling daemon could be misread as stale | the CLI threshold became `max(5 s, 3 × interval_s)`, with the 5 s floor when the interval is unknown; the panel's own predicate keeps the flat 5 s floor. The implementation is in place; there is no fixture with a verifiable `interval_s > 1` yet. |
| **R1-3** — the write path skipped the hardware limits | `load_limits` runs in the write path, so an out-of-band rpm is refused (exit 7) rather than passed through. |
| **§6.2** — the preset chips' cursor model | the cursor treats the 2×3 chip grid as **one row** (`h`/`l` walk it, `k`/`j` leave it). The earlier "single horizontal row" wording never matched what shipped, and the grid is a width decision, not a cursor decision. |
| **§7** — free-chord analysis | reclassified as **reconnaissance evidence, not a test**. It was performed with `hyprctl binds -j` and a read of the Omarchy and user Lua sources; the automated keybinding test is a stub-based regression guard that never consults the compositor. |
| **§5.1** — the undercooling guard | added after a live finding: at `t_eff 97 °C` the firmware was already running the fan at 4128–4794 rpm, so three of the six presets would have commanded *less* airflow mid-workload. A preset below the current rpm at `t_eff_c ≥ 80 °C` is now refused until deliberately confirmed. |

## Deliberate design choices

- **The panel shows what the daemon reports, never what it asked for.** Every write is followed by a re-read, so a refused or reverted write cannot be mistaken for a successful one.
- **The status documents are versioned** (`omafan.status.v1`, `omafan.presets.v1`, `omafan.action.v1`, `omafan.doctor.v1`) and `status` prints a document even when the daemon is down, so scripts should read the document rather than rely on the exit code alone.
- **Writes fail closed.** Unknown ages, missing sensors, unreadable timestamps and degraded daemons all resolve toward *not writing*; the one exception is the undercooling guard, where an unreadable temperature is treated as "not hot" so a missing sensor cannot deadlock the panel.
- **No bundle, no version drift.** omafan drives the afanctl that is installed and renders the version it reports, so the two cannot be upgraded out of sync by accident.
