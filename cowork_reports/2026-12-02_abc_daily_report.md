# A/B/C Daily Report — 2026-12-02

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

- log error: `no_log` (path: `/Users/duffy/warrior_bot_v2/logs/2026-12-02_move_strike_subbot_B.log`)

### Variant C — REENTRY-loss-gate

- MOVE_STRIKE entries: 0
- REGIME_SHIFT entries: 0
- Exits: 0
- Regime-shift partials fired: 0
- Fade-gate blocks: 0 (0 unique symbols)

## Data Quality Audit

- Audit lines parsed: 14018
- Symbols flagged HEURISTIC_SUSPECT: 10
- Symbols with DIRECT_QUERY_WEDGE events: 0

| Symbol | OK | Suspect | Wedge | Min obs/truth | Last obs vs truth |
|---|---:|---:|---:|---:|---|
| ALA | 99 | 439 | 0 | n/a | n/a |
| UMAL | 163 | 438 | 0 | n/a | n/a |
| AGRZ | 56 | 262 | 0 | n/a | n/a |
| IMCC | 50 | 233 | 0 | n/a | n/a |
| POAS | 100 | 225 | 0 | n/a | n/a |
| HHS | 42 | 196 | 0 | n/a | n/a |
| TWG | 734 | 143 | 0 | n/a | n/a |
| SMX | 310 | 140 | 0 | n/a | n/a |
| BNAI | 291 | 114 | 0 | n/a | n/a |
| ANTD | 401 | 40 | 0 | n/a | n/a |

## Running totals (cumulative)

| Variant | Days | Cumulative P&L |
|---|---:|---:|
| A | 102 | +$1,662.94 |
| B | 102 | -$4,183.34 |
| C | 102 | +$331.63 |
