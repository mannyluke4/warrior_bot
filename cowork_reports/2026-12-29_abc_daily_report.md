# A/B/C Daily Report — 2026-12-29

Per `cowork_reports/2026-05-23_live_abc_fade_gate_test_directive.md`.

## Account / log snapshot

| Variant | Label | Equity | Day P&L | Day orders (buy/total) | Log entries | Gate blocks | Regime triggers |
|---|---|---:|---:|---:|---:|---:|---:|
| A | FIRESTORM-gate | err: {"message": "unautho | err: {"message": "unautho | err: {"message": "unautho | 0 | 0 | 0 |
| B | FIRESTORM-gate + Track A | err: {"message": "unautho | err: {"message": "unautho | err: {"message": "unautho | — | — | — |
| C | REENTRY-loss-gate | err: {"message": "unautho | err: {"message": "unautho | err: {"message": "unautho | 0 | 0 | 0 |

### Variant A — FIRESTORM-gate

- MOVE_STRIKE entries: 0
- REGIME_SHIFT entries: 0
- Exits: 0
- Regime-shift partials fired: 0
- Fade-gate blocks: 0 (0 unique symbols)

### Variant B — FIRESTORM-gate + Track A

- log error: `no_log` (path: `/Users/duffy/warrior_bot_v2/logs/2026-12-29_move_strike_subbot_B.log`)

### Variant C — REENTRY-loss-gate

- MOVE_STRIKE entries: 0
- REGIME_SHIFT entries: 0
- Exits: 0
- Regime-shift partials fired: 0
- Fade-gate blocks: 0 (0 unique symbols)

## Data Quality Audit

- Audit lines parsed: 20478
- Symbols flagged HEURISTIC_SUSPECT: 16
- Symbols with DIRECT_QUERY_WEDGE events: 0

| Symbol | OK | Suspect | Wedge | Min obs/truth | Last obs vs truth |
|---|---:|---:|---:|---:|---|
| AAOX | 243 | 847 | 0 | n/a | n/a |
| ANDD | 243 | 847 | 0 | n/a | n/a |
| ANTD | 242 | 847 | 0 | n/a | n/a |
| BDAI | 233 | 847 | 0 | n/a | n/a |
| BEX | 242 | 847 | 0 | n/a | n/a |
| CBRZ | 63 | 847 | 0 | n/a | n/a |
| CRMX | 49 | 847 | 0 | n/a | n/a |
| EHGO | 58 | 847 | 0 | n/a | n/a |
| IONL | 58 | 847 | 0 | n/a | n/a |
| IONX | 58 | 847 | 0 | n/a | n/a |
| KORU | 58 | 847 | 0 | n/a | n/a |
| PPLT | 57 | 847 | 0 | n/a | n/a |
| XCUR | 0 | 722 | 0 | n/a | n/a |
| JEM | 0 | 665 | 0 | n/a | n/a |
| VAI | 0 | 493 | 0 | n/a | n/a |
| NCT | 0 | 237 | 0 | n/a | n/a |

## Running totals (cumulative)

| Variant | Days | Cumulative P&L |
|---|---:|---:|
| A | 121 | +$1,662.94 |
| B | 121 | -$4,183.34 |
| C | 121 | +$331.63 |
