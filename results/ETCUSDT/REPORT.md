# Finetune report -- ETCUSDT 15m

_Last run (UTC): 2026-12-22 18:46_

## Current params (live)

```json
{
  "er_len": 20,
  "kama_fast": 2,
  "kama_slow": 30,
  "er_thresh": 0.25,
  "use_adx": true,
  "adx_len": 14,
  "adx_thresh": 20.0,
  "don_len": 30,
  "atr_len": 14,
  "atr_mult": 3.0,
  "chand_len": 26,
  "risk_pct": 1.0,
  "allow_short": true
}
```

## Latest cycle

- Current-params net profit (full sample): **5.12%**, PF 1.209, 73 trades, max DD -507.64
- Optimizer out-of-sample: net **3.75%**, PF 1.476, 21 trades
- Decision: **PROMOTED new params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-19 22:47 | 5000 | 2.0 | 1.116 | 8.32 | 4.774 | True |
| 2026-12-20 03:45 | 5000 | 1.93 | 1.112 | 6.37 | 2.1 | True |
| 2026-12-20 09:56 | 5000 | 1.44 | 1.06 | 5.13 | 1.905 | True |
| 2026-12-20 16:51 | 5000 | 3.7 | 1.158 | 5.5 | 1.961 | True |
| 2026-12-20 23:04 | 5000 | 4.39 | 1.191 | 5.73 | 2.039 | True |
| 2026-12-21 04:03 | 5000 | 4.39 | 1.191 | 5.72 | 2.039 | True |
| 2026-12-21 17:35 | 5000 | 5.1 | 1.229 | 4.26 | 1.79 | True |
| 2026-12-22 01:58 | 5000 | 6.33 | 1.276 | 6.16 | 2.133 | True |
| 2026-12-22 10:59 | 5000 | 6.18 | 1.267 | 5.25 | 1.835 | True |
| 2026-12-22 18:46 | 5000 | 5.12 | 1.209 | 3.75 | 1.476 | True |
