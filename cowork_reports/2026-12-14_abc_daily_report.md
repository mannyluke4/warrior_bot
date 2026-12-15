# A/B/C Daily Report — 2026-12-14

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

- log error: `no_log` (path: `/Users/duffy/warrior_bot_v2/logs/2026-12-14_move_strike_subbot_B.log`)

### Variant C — REENTRY-loss-gate

- MOVE_STRIKE entries: 0
- REGIME_SHIFT entries: 0
- Exits: 0
- Regime-shift partials fired: 0
- Fade-gate blocks: 0 (0 unique symbols)

## Data Quality Audit

- Audit lines parsed: 20485
- Symbols flagged HEURISTIC_SUSPECT: 14
- Symbols with DIRECT_QUERY_WEDGE events: 0

| Symbol | OK | Suspect | Wedge | Min obs/truth | Last obs vs truth |
|---|---:|---:|---:|---:|---|
| AKAN | 208 | 922 | 0 | n/a | n/a |
| ANDD | 208 | 922 | 0 | n/a | n/a |
| ANTD | 207 | 922 | 0 | n/a | n/a |
| ANTZ | 208 | 922 | 0 | n/a | n/a |
| BMNU | 80 | 922 | 0 | n/a | n/a |
| SMX | 5 | 922 | 0 | n/a | n/a |
| XPON | 11 | 922 | 0 | n/a | n/a |
| YMAT | 17 | 922 | 0 | n/a | n/a |
| YSXT | 15 | 922 | 0 | n/a | n/a |
| PN | 0 | 854 | 0 | n/a | n/a |
| RBLU | 0 | 850 | 0 | n/a | n/a |
| QXL | 121 | 752 | 0 | n/a | n/a |
| AASE | 129 | 645 | 0 | n/a | n/a |
| ORCX | 873 | 44 | 0 | n/a | n/a |

## Running totals (cumulative)

| Variant | Days | Cumulative P&L |
|---|---:|---:|
| A | 110 | +$1,662.94 |
| B | 110 | -$4,183.34 |
| C | 110 | +$331.63 |
