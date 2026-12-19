# A/B/C Daily Report — 2026-12-18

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

- log error: `no_log` (path: `/Users/duffy/warrior_bot_v2/logs/2026-12-18_move_strike_subbot_B.log`)

### Variant C — REENTRY-loss-gate

- MOVE_STRIKE entries: 0
- REGIME_SHIFT entries: 0
- Exits: 0
- Regime-shift partials fired: 0
- Fade-gate blocks: 0 (0 unique symbols)

## Data Quality Audit

- Audit lines parsed: 19364
- Symbols flagged HEURISTIC_SUSPECT: 14
- Symbols with DIRECT_QUERY_WEDGE events: 0

| Symbol | OK | Suspect | Wedge | Min obs/truth | Last obs vs truth |
|---|---:|---:|---:|---:|---|
| AVS | 209 | 886 | 0 | n/a | n/a |
| BEZ | 209 | 886 | 0 | n/a | n/a |
| BTCZ | 209 | 886 | 0 | n/a | n/a |
| CBRZ | 152 | 886 | 0 | n/a | n/a |
| CNEY | 146 | 886 | 0 | n/a | n/a |
| CRCD | 15 | 886 | 0 | n/a | n/a |
| MUZ | 15 | 886 | 0 | n/a | n/a |
| RAMZ | 16 | 886 | 0 | n/a | n/a |
| SKDD | 15 | 886 | 0 | n/a | n/a |
| DTST | 0 | 626 | 0 | n/a | n/a |
| LIS | 26 | 558 | 0 | n/a | n/a |
| BMNZ | 418 | 295 | 0 | n/a | n/a |
| CABO | 379 | 266 | 0 | n/a | n/a |
| GIXI | 650 | 43 | 0 | n/a | n/a |

## Running totals (cumulative)

| Variant | Days | Cumulative P&L |
|---|---:|---:|
| A | 114 | +$1,662.94 |
| B | 114 | -$4,183.34 |
| C | 114 | +$331.63 |
