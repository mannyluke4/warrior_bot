# A/B/C Daily Report — 2026-12-28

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

- log error: `no_log` (path: `/Users/duffy/warrior_bot_v2/logs/2026-12-28_move_strike_subbot_B.log`)

### Variant C — REENTRY-loss-gate

- MOVE_STRIKE entries: 0
- REGIME_SHIFT entries: 0
- Exits: 0
- Regime-shift partials fired: 0
- Fade-gate blocks: 0 (0 unique symbols)

## Data Quality Audit

- Audit lines parsed: 16772
- Symbols flagged HEURISTIC_SUSPECT: 15
- Symbols with DIRECT_QUERY_WEDGE events: 0

| Symbol | OK | Suspect | Wedge | Min obs/truth | Last obs vs truth |
|---|---:|---:|---:|---:|---|
| ALOY | 211 | 642 | 0 | n/a | n/a |
| ANDD | 210 | 642 | 0 | n/a | n/a |
| ANTD | 424 | 642 | 0 | n/a | n/a |
| ASSX | 210 | 642 | 0 | n/a | n/a |
| BEZ | 128 | 642 | 0 | n/a | n/a |
| CBRZ | 64 | 642 | 0 | n/a | n/a |
| CORD | 68 | 642 | 0 | n/a | n/a |
| CRMX | 282 | 642 | 0 | n/a | n/a |
| EHGO | 69 | 642 | 0 | n/a | n/a |
| USGG | 68 | 642 | 0 | n/a | n/a |
| SPPL | 0 | 570 | 0 | n/a | n/a |
| AUXX | 83 | 382 | 0 | n/a | n/a |
| AOMC | 40 | 190 | 0 | n/a | n/a |
| FRSX | 483 | 5 | 0 | n/a | n/a |
| MWG | 253 | 4 | 0 | n/a | n/a |

## Running totals (cumulative)

| Variant | Days | Cumulative P&L |
|---|---:|---:|
| A | 120 | +$1,662.94 |
| B | 120 | -$4,183.34 |
| C | 120 | +$331.63 |
