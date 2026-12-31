# A/B/C Daily Report — 2026-12-30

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

- log error: `no_log` (path: `/Users/duffy/warrior_bot_v2/logs/2026-12-30_move_strike_subbot_B.log`)

### Variant C — REENTRY-loss-gate

- MOVE_STRIKE entries: 0
- REGIME_SHIFT entries: 0
- Exits: 0
- Regime-shift partials fired: 0
- Fade-gate blocks: 0 (0 unique symbols)

## Data Quality Audit

- Audit lines parsed: 18023
- Symbols flagged HEURISTIC_SUSPECT: 13
- Symbols with DIRECT_QUERY_WEDGE events: 0

| Symbol | OK | Suspect | Wedge | Min obs/truth | Last obs vs truth |
|---|---:|---:|---:|---:|---|
| ANTD | 267 | 816 | 0 | n/a | n/a |
| ASSX | 267 | 816 | 0 | n/a | n/a |
| BABX | 267 | 816 | 0 | n/a | n/a |
| BMNU | 159 | 816 | 0 | n/a | n/a |
| CORD | 150 | 816 | 0 | n/a | n/a |
| CRMX | 87 | 816 | 0 | n/a | n/a |
| ETHT | 87 | 816 | 0 | n/a | n/a |
| SGLY | 87 | 816 | 0 | n/a | n/a |
| NRR | 0 | 763 | 0 | n/a | n/a |
| JLHL | 0 | 744 | 0 | n/a | n/a |
| CHSN | 116 | 542 | 0 | n/a | n/a |
| AIDX | 236 | 502 | 0 | n/a | n/a |
| AUC | 203 | 502 | 0 | n/a | n/a |

## Running totals (cumulative)

| Variant | Days | Cumulative P&L |
|---|---:|---:|
| A | 122 | +$1,662.94 |
| B | 122 | -$4,183.34 |
| C | 122 | +$331.63 |
