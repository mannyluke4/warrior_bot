# A/B/C Daily Report — 2026-12-24

Per `cowork_reports/2026-05-23_live_abc_fade_gate_test_directive.md`.

⚠️ **DATA QUALITY DEGRADED** — one or more symbols had `DIRECT_QUERY_WEDGE` audit events today. Variant comparison below reflects partial data. See Data Quality Audit section.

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

- log error: `no_log` (path: `/Users/duffy/warrior_bot_v2/logs/2026-12-24_move_strike_subbot_B.log`)

### Variant C — REENTRY-loss-gate

- MOVE_STRIKE entries: 0
- REGIME_SHIFT entries: 0
- Exits: 0
- Regime-shift partials fired: 0
- Fade-gate blocks: 0 (0 unique symbols)

## Data Quality Audit

- Audit lines parsed: 27111
- Symbols flagged HEURISTIC_SUSPECT: 13
- Symbols with DIRECT_QUERY_WEDGE events: 5

| Symbol | OK | Suspect | Wedge | Min obs/truth | Last obs vs truth |
|---|---:|---:|---:|---:|---|
| ANDD | 183 | 874 | 34 | 0.000 | 0 / 116745 |
| ANTD | 184 | 874 | 34 | 0.000 | 0 / 78669 |
| ASSX | 182 | 874 | 34 | 0.000 | 0 / 100 |
| BMNG | 183 | 874 | 34 | 0.000 | 0 / 1000 |
| BMNU | 183 | 874 | 34 | 0.000 | 0 / 27201 |
| CRCG | 21 | 874 | 0 | n/a | n/a |
| EHGO | 25 | 874 | 0 | n/a | n/a |
| ETHT | 26 | 874 | 0 | n/a | n/a |
| ORCX | 26 | 874 | 0 | n/a | n/a |
| ORCU | 202 | 619 | 0 | n/a | n/a |
| XRPT | 21 | 564 | 0 | n/a | n/a |
| HCAC | 0 | 545 | 0 | n/a | n/a |
| UCAR | 0 | 400 | 0 | n/a | n/a |

## Running totals (cumulative)

| Variant | Days | Cumulative P&L |
|---|---:|---:|
| A | 118 | +$1,662.94 |
| B | 118 | -$4,183.34 |
| C | 118 | +$331.63 |
