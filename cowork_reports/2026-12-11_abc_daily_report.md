# A/B/C Daily Report — 2026-12-11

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

- log error: `no_log` (path: `/Users/duffy/warrior_bot_v2/logs/2026-12-11_move_strike_subbot_B.log`)

### Variant C — REENTRY-loss-gate

- MOVE_STRIKE entries: 0
- REGIME_SHIFT entries: 0
- Exits: 0
- Regime-shift partials fired: 0
- Fade-gate blocks: 0 (0 unique symbols)

## Data Quality Audit

- Audit lines parsed: 38910
- Symbols flagged HEURISTIC_SUSPECT: 16
- Symbols with DIRECT_QUERY_WEDGE events: 0

| Symbol | OK | Suspect | Wedge | Min obs/truth | Last obs vs truth |
|---|---:|---:|---:|---:|---|
| ANDD | 204 | 886 | 0 | n/a | n/a |
| ANTD | 204 | 886 | 0 | n/a | n/a |
| ANTZ | 204 | 886 | 0 | n/a | n/a |
| BEZ | 91 | 886 | 0 | n/a | n/a |
| BTCZ | 43 | 886 | 0 | n/a | n/a |
| CNEY | 10 | 886 | 0 | n/a | n/a |
| CORD | 10 | 886 | 0 | n/a | n/a |
| DAMD | 10 | 886 | 0 | n/a | n/a |
| SKDD | 6 | 886 | 0 | n/a | n/a |
| YSXT | 10 | 886 | 0 | n/a | n/a |
| CRCD | 0 | 882 | 0 | n/a | n/a |
| XHG | 34 | 852 | 0 | n/a | n/a |
| ARTV | 161 | 752 | 0 | n/a | n/a |
| CRWU | 0 | 685 | 0 | n/a | n/a |
| AALG | 113 | 527 | 0 | n/a | n/a |
| GIXI | 552 | 143 | 0 | n/a | n/a |

## Running totals (cumulative)

| Variant | Days | Cumulative P&L |
|---|---:|---:|
| A | 109 | +$1,662.94 |
| B | 109 | -$4,183.34 |
| C | 109 | +$331.63 |
