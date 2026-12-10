# A/B/C Daily Report — 2026-12-09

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

- log error: `no_log` (path: `/Users/duffy/warrior_bot_v2/logs/2026-12-09_move_strike_subbot_B.log`)

### Variant C — REENTRY-loss-gate

- MOVE_STRIKE entries: 0
- REGIME_SHIFT entries: 0
- Exits: 0
- Regime-shift partials fired: 0
- Fade-gate blocks: 0 (0 unique symbols)

## Data Quality Audit

- Audit lines parsed: 27783
- Symbols flagged HEURISTIC_SUSPECT: 16
- Symbols with DIRECT_QUERY_WEDGE events: 0

| Symbol | OK | Suspect | Wedge | Min obs/truth | Last obs vs truth |
|---|---:|---:|---:|---:|---|
| ANDD | 234 | 854 | 0 | n/a | n/a |
| ANTD | 233 | 854 | 0 | n/a | n/a |
| ANTQ | 233 | 854 | 0 | n/a | n/a |
| ANTZ | 233 | 854 | 0 | n/a | n/a |
| BEZ | 233 | 854 | 0 | n/a | n/a |
| CORD | 43 | 854 | 0 | n/a | n/a |
| GDHG | 47 | 854 | 0 | n/a | n/a |
| MSTP | 37 | 854 | 0 | n/a | n/a |
| OMSW | 48 | 854 | 0 | n/a | n/a |
| SMDS | 47 | 854 | 0 | n/a | n/a |
| SMX | 47 | 854 | 0 | n/a | n/a |
| GOVX | 0 | 748 | 0 | n/a | n/a |
| CHSN | 0 | 695 | 0 | n/a | n/a |
| XHG | 0 | 667 | 0 | n/a | n/a |
| TANH | 55 | 559 | 0 | n/a | n/a |
| RPGL | 0 | 312 | 0 | n/a | n/a |

## Running totals (cumulative)

| Variant | Days | Cumulative P&L |
|---|---:|---:|
| A | 107 | +$1,662.94 |
| B | 107 | -$4,183.34 |
| C | 107 | +$331.63 |
