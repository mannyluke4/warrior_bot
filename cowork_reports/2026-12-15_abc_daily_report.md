# A/B/C Daily Report — 2026-12-15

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

- log error: `no_log` (path: `/Users/duffy/warrior_bot_v2/logs/2026-12-15_move_strike_subbot_B.log`)

### Variant C — REENTRY-loss-gate

- MOVE_STRIKE entries: 0
- REGIME_SHIFT entries: 0
- Exits: 0
- Regime-shift partials fired: 0
- Fade-gate blocks: 0 (0 unique symbols)

## Data Quality Audit

- Audit lines parsed: 25847
- Symbols flagged HEURISTIC_SUSPECT: 16
- Symbols with DIRECT_QUERY_WEDGE events: 0

| Symbol | OK | Suspect | Wedge | Min obs/truth | Last obs vs truth |
|---|---:|---:|---:|---:|---|
| ANTD | 221 | 908 | 0 | n/a | n/a |
| AXTX | 222 | 908 | 0 | n/a | n/a |
| BMNG | 220 | 908 | 0 | n/a | n/a |
| BTCL | 221 | 908 | 0 | n/a | n/a |
| BTCZ | 211 | 908 | 0 | n/a | n/a |
| LITX | 22 | 908 | 0 | n/a | n/a |
| ORCU | 30 | 908 | 0 | n/a | n/a |
| ORCX | 31 | 908 | 0 | n/a | n/a |
| PPCB | 31 | 908 | 0 | n/a | n/a |
| SNDU | 26 | 908 | 0 | n/a | n/a |
| YMAT | 31 | 908 | 0 | n/a | n/a |
| UCAR | 0 | 822 | 0 | n/a | n/a |
| GIXI | 0 | 736 | 0 | n/a | n/a |
| AGXI | 746 | 48 | 0 | n/a | n/a |
| TSLG | 846 | 9 | 0 | n/a | n/a |
| TVGN | 818 | 9 | 0 | n/a | n/a |

## Running totals (cumulative)

| Variant | Days | Cumulative P&L |
|---|---:|---:|
| A | 111 | +$1,662.94 |
| B | 111 | -$4,183.34 |
| C | 111 | +$331.63 |
