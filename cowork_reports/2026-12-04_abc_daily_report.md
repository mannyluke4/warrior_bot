# A/B/C Daily Report — 2026-12-04

Per `cowork_reports/2026-05-23_live_abc_fade_gate_test_directive.md`.

⚠️ **DATA QUALITY DEGRADED** — one or more symbols had `DIRECT_QUERY_WEDGE` audit events today. Variant comparison below reflects partial data. See Data Quality Audit section.

## Account / log snapshot

| Variant | Label | Equity | Day P&L | Day orders (buy/total) | Log entries | Gate blocks | Regime triggers |
|---|---|---:|---:|---:|---:|---:|---:|
| A | FIRESTORM-gate | err: {"message": "unautho | err: {"message": "unautho | err: {"message": "unautho | 0 | 0 | 0 |
| B | FIRESTORM-gate + Track A | err: {"message": "unautho | err: {"message": "unautho | err: {"message": "unautho | — | — | — |
| C | REENTRY-loss-gate | +$1,817.41 | +$0.00 | 0 / 0 | 0 | 0 | 0 |

### Variant A — FIRESTORM-gate

- MOVE_STRIKE entries: 0
- REGIME_SHIFT entries: 0
- Exits: 0
- Regime-shift partials fired: 0
- Fade-gate blocks: 0 (0 unique symbols)

### Variant B — FIRESTORM-gate + Track A

- log error: `no_log` (path: `/Users/duffy/warrior_bot_v2/logs/2026-12-04_move_strike_subbot_B.log`)

### Variant C — REENTRY-loss-gate

- MOVE_STRIKE entries: 0
- REGIME_SHIFT entries: 0
- Exits: 0
- Regime-shift partials fired: 0
- Fade-gate blocks: 0 (0 unique symbols)

## Data Quality Audit

- Audit lines parsed: 19071
- Symbols flagged HEURISTIC_SUSPECT: 13
- Symbols with DIRECT_QUERY_WEDGE events: 1

| Symbol | OK | Suspect | Wedge | Min obs/truth | Last obs vs truth |
|---|---:|---:|---:|---:|---|
| ANDD | 228 | 847 | 1 | 0.000 | 0 / 22129 |
| BEZ | 222 | 847 | 0 | n/a | n/a |
| CBRZ | 222 | 847 | 0 | n/a | n/a |
| CORD | 217 | 847 | 0 | n/a | n/a |
| JEM | 56 | 847 | 0 | n/a | n/a |
| QXL | 38 | 847 | 0 | n/a | n/a |
| SXTC | 38 | 847 | 0 | n/a | n/a |
| RAMZ | 0 | 810 | 0 | n/a | n/a |
| FCDH | 57 | 756 | 0 | n/a | n/a |
| OFAL | 0 | 653 | 0 | n/a | n/a |
| EZGO | 373 | 490 | 0 | n/a | n/a |
| VBIO | 186 | 490 | 0 | n/a | n/a |
| EHGO | 799 | 8 | 0 | n/a | n/a |

## Running totals (cumulative)

| Variant | Days | Cumulative P&L |
|---|---:|---:|
| A | 104 | +$1,662.94 |
| B | 104 | -$4,183.34 |
| C | 104 | +$331.63 |
