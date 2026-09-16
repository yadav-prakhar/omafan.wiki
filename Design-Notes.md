# Design notes

Corrections from TRIAGE-R1 / R8 (documented in repo commit `b4365e7` and `ecbd798`):

- **§6.2 preset chips** — the cursor treats the 2×3 preset grid as one row (`j`/`k` navigate within, not between rows); digits jump direct.
- **§7 free-chord analysis** — recon evidence (verified against compositor bindings), not a test; used to confirm no chord shadows.
- **§2 statusStale** — runtime-fatal panel blocker when `interval_s > max(5, 3*interval)` and `interval_s > 1`; corrected R1-2 (implemented, not fully verified — no verifiable `interval_s>1` fixture yet).
- **§6 load_limits / write path** — `load_limits` added to write path (R1-3).
- Presets (`Low`/`Medium`/`High`) are derived from live `hw.json`, not hard-coded; `Floor` = `min_rpm`; `Full` = `max_rpm`; intermediate steps = `min_rpm + n*step_rpm` clamped to `max_rpm`.

See repo `DESIGN.md` for full contract + ruling history.
