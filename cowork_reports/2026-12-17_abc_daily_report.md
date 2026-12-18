# A/B/C Daily Report — 2026-12-17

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

- log error: `no_log` (path: `/Users/duffy/warrior_bot_v2/logs/2026-12-17_move_strike_subbot_B.log`)

### Variant C — REENTRY-loss-gate

- MOVE_STRIKE entries: 0
- REGIME_SHIFT entries: 0
- Exits: 0
- Regime-shift partials fired: 0
- Fade-gate blocks: 0 (0 unique symbols)

## Data Quality Audit

- Audit lines parsed: 32007
- Symbols flagged HEURISTIC_SUSPECT: 16
- Symbols with DIRECT_QUERY_WEDGE events: 0

| Symbol | OK | Suspect | Wedge | Min obs/truth | Last obs vs truth |
|---|---:|---:|---:|---:|---|
| AAOX | 221 | 870 | 0 | n/a | n/a |
| ANTD | 221 | 870 | 0 | n/a | n/a |
| AXTX | 221 | 870 | 0 | n/a | n/a |
| BEX | 221 | 870 | 0 | n/a | n/a |
| BIDG | 96 | 870 | 0 | n/a | n/a |
| BMNU | 31 | 870 | 0 | n/a | n/a |
| CRCA | 31 | 870 | 0 | n/a | n/a |
| CRDU | 11 | 870 | 0 | n/a | n/a |
| NBIL | 27 | 870 | 0 | n/a | n/a |
| NEBX | 21 | 870 | 0 | n/a | n/a |
| SOLT | 31 | 870 | 0 | n/a | n/a |
| MRAL | 0 | 764 | 0 | n/a | n/a |
| MSTP | 5 | 763 | 0 | n/a | n/a |
| XHG | 0 | 609 | 0 | n/a | n/a |
| ASTX | 125 | 581 | 0 | n/a | n/a |
| IREX | 634 | 231 | 0 | n/a | n/a |

## Running totals (cumulative)

| Variant | Days | Cumulative P&L |
|---|---:|---:|
| A | 113 | +$1,662.94 |
| B | 113 | -$4,183.34 |
| C | 113 | +$331.63 |
