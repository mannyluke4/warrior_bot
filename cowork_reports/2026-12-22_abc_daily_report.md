# A/B/C Daily Report — 2026-12-22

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

- log error: `no_log` (path: `/Users/duffy/warrior_bot_v2/logs/2026-12-22_move_strike_subbot_B.log`)

### Variant C — REENTRY-loss-gate

- MOVE_STRIKE entries: 0
- REGIME_SHIFT entries: 0
- Exits: 0
- Regime-shift partials fired: 0
- Fade-gate blocks: 0 (0 unique symbols)

## Data Quality Audit

- Audit lines parsed: 18025
- Symbols flagged HEURISTIC_SUSPECT: 12
- Symbols with DIRECT_QUERY_WEDGE events: 0

| Symbol | OK | Suspect | Wedge | Min obs/truth | Last obs vs truth |
|---|---:|---:|---:|---:|---|
| ANDD | 369 | 711 | 0 | n/a | n/a |
| ANTD | 370 | 711 | 0 | n/a | n/a |
| BEZ | 370 | 711 | 0 | n/a | n/a |
| CBRZ | 370 | 711 | 0 | n/a | n/a |
| COHQ | 225 | 711 | 0 | n/a | n/a |
| LITZ | 213 | 711 | 0 | n/a | n/a |
| SKDD | 202 | 711 | 0 | n/a | n/a |
| VBIO | 212 | 711 | 0 | n/a | n/a |
| CIGL | 83 | 673 | 0 | n/a | n/a |
| WYY | 0 | 654 | 0 | n/a | n/a |
| AOMC | 61 | 287 | 0 | n/a | n/a |
| VCIG | 0 | 262 | 0 | n/a | n/a |

## Running totals (cumulative)

| Variant | Days | Cumulative P&L |
|---|---:|---:|
| A | 116 | +$1,662.94 |
| B | 116 | -$4,183.34 |
| C | 116 | +$331.63 |
