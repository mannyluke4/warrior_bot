# A/B/C Daily Report — 2026-12-08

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

- log error: `no_log` (path: `/Users/duffy/warrior_bot_v2/logs/2026-12-08_move_strike_subbot_B.log`)

### Variant C — REENTRY-loss-gate

- MOVE_STRIKE entries: 0
- REGIME_SHIFT entries: 0
- Exits: 0
- Regime-shift partials fired: 0
- Fade-gate blocks: 0 (0 unique symbols)

## Data Quality Audit

- Audit lines parsed: 22187
- Symbols flagged HEURISTIC_SUSPECT: 12
- Symbols with DIRECT_QUERY_WEDGE events: 0

| Symbol | OK | Suspect | Wedge | Min obs/truth | Last obs vs truth |
|---|---:|---:|---:|---:|---|
| AAOX | 204 | 867 | 0 | n/a | n/a |
| ANDD | 204 | 867 | 0 | n/a | n/a |
| ANTD | 204 | 867 | 0 | n/a | n/a |
| AXTX | 204 | 867 | 0 | n/a | n/a |
| BEX | 204 | 867 | 0 | n/a | n/a |
| COHX | 0 | 867 | 0 | n/a | n/a |
| CRWG | 11 | 867 | 0 | n/a | n/a |
| NBIG | 10 | 867 | 0 | n/a | n/a |
| NBIL | 10 | 867 | 0 | n/a | n/a |
| TWG | 10 | 867 | 0 | n/a | n/a |
| CIGL | 0 | 853 | 0 | n/a | n/a |
| CRE | 0 | 763 | 0 | n/a | n/a |

## Running totals (cumulative)

| Variant | Days | Cumulative P&L |
|---|---:|---:|
| A | 106 | +$1,662.94 |
| B | 106 | -$4,183.34 |
| C | 106 | +$331.63 |
