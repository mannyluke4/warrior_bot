# A/B/C Daily Report — 2026-12-23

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

- log error: `no_log` (path: `/Users/duffy/warrior_bot_v2/logs/2026-12-23_move_strike_subbot_B.log`)

### Variant C — REENTRY-loss-gate

- MOVE_STRIKE entries: 0
- REGIME_SHIFT entries: 0
- Exits: 0
- Regime-shift partials fired: 0
- Fade-gate blocks: 0 (0 unique symbols)

## Data Quality Audit

- Audit lines parsed: 21462
- Symbols flagged HEURISTIC_SUSPECT: 16
- Symbols with DIRECT_QUERY_WEDGE events: 0

| Symbol | OK | Suspect | Wedge | Min obs/truth | Last obs vs truth |
|---|---:|---:|---:|---:|---|
| ANDD | 216 | 877 | 0 | n/a | n/a |
| ANTD | 216 | 877 | 0 | n/a | n/a |
| ANTZ | 217 | 877 | 0 | n/a | n/a |
| ASSX | 217 | 877 | 0 | n/a | n/a |
| BEZ | 216 | 877 | 0 | n/a | n/a |
| HTCR | 25 | 877 | 0 | n/a | n/a |
| KORU | 25 | 877 | 0 | n/a | n/a |
| MSTP | 0 | 877 | 0 | n/a | n/a |
| RETO | 25 | 877 | 0 | n/a | n/a |
| RGTZ | 21 | 877 | 0 | n/a | n/a |
| ROBN | 25 | 877 | 0 | n/a | n/a |
| ZBAO | 26 | 877 | 0 | n/a | n/a |
| CWEB | 5 | 872 | 0 | n/a | n/a |
| LONA | 0 | 660 | 0 | n/a | n/a |
| TNXP | 277 | 446 | 0 | n/a | n/a |
| CMCT | 0 | 233 | 0 | n/a | n/a |

## Running totals (cumulative)

| Variant | Days | Cumulative P&L |
|---|---:|---:|
| A | 117 | +$1,662.94 |
| B | 117 | -$4,183.34 |
| C | 117 | +$331.63 |
