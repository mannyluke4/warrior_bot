# A/B/C Daily Report — 2026-12-21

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

- log error: `no_log` (path: `/Users/duffy/warrior_bot_v2/logs/2026-12-21_move_strike_subbot_B.log`)

### Variant C — REENTRY-loss-gate

- MOVE_STRIKE entries: 0
- REGIME_SHIFT entries: 0
- Exits: 0
- Regime-shift partials fired: 0
- Fade-gate blocks: 0 (0 unique symbols)

## Data Quality Audit

- Audit lines parsed: 15993
- Symbols flagged HEURISTIC_SUSPECT: 20
- Symbols with DIRECT_QUERY_WEDGE events: 0

| Symbol | OK | Suspect | Wedge | Min obs/truth | Last obs vs truth |
|---|---:|---:|---:|---:|---|
| ASTG | 117 | 543 | 0 | n/a | n/a |
| ASTT | 117 | 543 | 0 | n/a | n/a |
| MEGL | 104 | 488 | 0 | n/a | n/a |
| EZGO | 100 | 456 | 0 | n/a | n/a |
| BUUU | 84 | 397 | 0 | n/a | n/a |
| ANDD | 646 | 324 | 0 | n/a | n/a |
| ANTD | 645 | 324 | 0 | n/a | n/a |
| ANTZ | 646 | 324 | 0 | n/a | n/a |
| BABX | 93 | 324 | 0 | n/a | n/a |
| BTCL | 92 | 324 | 0 | n/a | n/a |
| CRWG | 16 | 324 | 0 | n/a | n/a |
| CSBR | 568 | 324 | 0 | n/a | n/a |
| HUTG | 6 | 324 | 0 | n/a | n/a |
| LIS | 21 | 324 | 0 | n/a | n/a |
| NBIG | 15 | 324 | 0 | n/a | n/a |
| ORCU | 19 | 324 | 0 | n/a | n/a |
| ORCX | 20 | 324 | 0 | n/a | n/a |
| RGTX | 19 | 324 | 0 | n/a | n/a |
| VBIO | 0 | 126 | 0 | n/a | n/a |
| CNSP | 0 | 35 | 0 | n/a | n/a |

## Running totals (cumulative)

| Variant | Days | Cumulative P&L |
|---|---:|---:|
| A | 115 | +$1,662.94 |
| B | 115 | -$4,183.34 |
| C | 115 | +$331.63 |
