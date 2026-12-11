# A/B/C Daily Report — 2026-12-10

Per `cowork_reports/2026-05-23_live_abc_fade_gate_test_directive.md`.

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

- log error: `no_log` (path: `/Users/duffy/warrior_bot_v2/logs/2026-12-10_move_strike_subbot_B.log`)

### Variant C — REENTRY-loss-gate

- MOVE_STRIKE entries: 0
- REGIME_SHIFT entries: 0
- Exits: 0
- Regime-shift partials fired: 0
- Fade-gate blocks: 0 (0 unique symbols)

## Data Quality Audit

- Audit lines parsed: 27807
- Symbols flagged HEURISTIC_SUSPECT: 12
- Symbols with DIRECT_QUERY_WEDGE events: 0

| Symbol | OK | Suspect | Wedge | Min obs/truth | Last obs vs truth |
|---|---:|---:|---:|---:|---|
| ANTD | 203 | 889 | 0 | n/a | n/a |
| AVGG | 203 | 889 | 0 | n/a | n/a |
| BEZ | 203 | 889 | 0 | n/a | n/a |
| BTCL | 203 | 889 | 0 | n/a | n/a |
| BTCZ | 36 | 889 | 0 | n/a | n/a |
| CORD | 4 | 889 | 0 | n/a | n/a |
| CRCD | 9 | 889 | 0 | n/a | n/a |
| DAMD | 9 | 889 | 0 | n/a | n/a |
| GDHG | 10 | 889 | 0 | n/a | n/a |
| SMDS | 9 | 889 | 0 | n/a | n/a |
| LICN | 0 | 875 | 0 | n/a | n/a |
| APUS | 167 | 783 | 0 | n/a | n/a |

## Running totals (cumulative)

| Variant | Days | Cumulative P&L |
|---|---:|---:|
| A | 108 | +$1,662.94 |
| B | 108 | -$4,183.34 |
| C | 108 | +$331.63 |
