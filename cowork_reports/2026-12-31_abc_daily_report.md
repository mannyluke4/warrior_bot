# A/B/C Daily Report — 2026-12-31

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

- log error: `no_log` (path: `/Users/duffy/warrior_bot_v2/logs/2026-12-31_move_strike_subbot_B.log`)

### Variant C — REENTRY-loss-gate

- MOVE_STRIKE entries: 0
- REGIME_SHIFT entries: 0
- Exits: 0
- Regime-shift partials fired: 0
- Fade-gate blocks: 0 (0 unique symbols)

## Data Quality Audit

- Audit lines parsed: 15848
- Symbols flagged HEURISTIC_SUSPECT: 12
- Symbols with DIRECT_QUERY_WEDGE events: 0

| Symbol | OK | Suspect | Wedge | Min obs/truth | Last obs vs truth |
|---|---:|---:|---:|---:|---|
| ANTD | 217 | 879 | 0 | n/a | n/a |
| ASSX | 217 | 879 | 0 | n/a | n/a |
| BMNG | 217 | 879 | 0 | n/a | n/a |
| BMNU | 216 | 879 | 0 | n/a | n/a |
| CORD | 208 | 879 | 0 | n/a | n/a |
| CRMX | 26 | 879 | 0 | n/a | n/a |
| JEM | 22 | 879 | 0 | n/a | n/a |
| MSTP | 25 | 879 | 0 | n/a | n/a |
| VEEA | 26 | 879 | 0 | n/a | n/a |
| SOLT | 540 | 146 | 0 | n/a | n/a |
| GUNN | 540 | 46 | 0 | n/a | n/a |
| APVO | 549 | 41 | 0 | n/a | n/a |

## Running totals (cumulative)

| Variant | Days | Cumulative P&L |
|---|---:|---:|
| A | 123 | +$1,662.94 |
| B | 123 | -$4,183.34 |
| C | 123 | +$331.63 |
