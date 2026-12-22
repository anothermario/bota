# Finetune report -- ETCUSDT 15m

_Last run (UTC): 2026-12-22 01:58_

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

- Current-params net profit (full sample): **6.33%**, PF 1.276, 72 trades, max DD -594.06
- Optimizer out-of-sample: net **6.16%**, PF 2.133, 19 trades
- Decision: **PROMOTED new params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-19 09:54 | 5000 | -1.81 | 0.929 | 4.75 | 2.601 | True |
| 2026-12-19 16:33 | 5000 | 2.57 | 1.15 | 8.33 | 4.891 | True |
| 2026-12-19 22:47 | 5000 | 2.0 | 1.116 | 8.32 | 4.774 | True |
| 2026-12-20 03:45 | 5000 | 1.93 | 1.112 | 6.37 | 2.1 | True |
| 2026-12-20 09:56 | 5000 | 1.44 | 1.06 | 5.13 | 1.905 | True |
| 2026-12-20 16:51 | 5000 | 3.7 | 1.158 | 5.5 | 1.961 | True |
| 2026-12-20 23:04 | 5000 | 4.39 | 1.191 | 5.73 | 2.039 | True |
| 2026-12-21 04:03 | 5000 | 4.39 | 1.191 | 5.72 | 2.039 | True |
| 2026-12-21 17:35 | 5000 | 5.1 | 1.229 | 4.26 | 1.79 | True |
| 2026-12-22 01:58 | 5000 | 6.33 | 1.276 | 6.16 | 2.133 | True |
