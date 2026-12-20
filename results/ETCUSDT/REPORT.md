# Finetune report -- ETCUSDT 15m

_Last run (UTC): 2026-12-20 03:45_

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

- Current-params net profit (full sample): **1.93%**, PF 1.112, 59 trades, max DD -706.22
- Optimizer out-of-sample: net **6.37%**, PF 2.1, 21 trades
- Decision: **PROMOTED new params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-17 20:18 | 5000 | -3.38 | 0.834 | 5.55 | 2.984 | True |
| 2026-12-18 04:00 | 5000 | -1.64 | 0.913 | 3.64 | 1.8 | True |
| 2026-12-18 10:27 | 5000 | -2.76 | 0.861 | 4.47 | 2.179 | True |
| 2026-12-18 17:25 | 5000 | -2.86 | 0.857 | 3.87 | 2.014 | True |
| 2026-12-18 23:21 | 5000 | -1.31 | 0.93 | 4.75 | 2.6 | True |
| 2026-12-19 03:56 | 5000 | -1.31 | 0.93 | 5.09 | 1.76 | True |
| 2026-12-19 09:54 | 5000 | -1.81 | 0.929 | 4.75 | 2.601 | True |
| 2026-12-19 16:33 | 5000 | 2.57 | 1.15 | 8.33 | 4.891 | True |
| 2026-12-19 22:47 | 5000 | 2.0 | 1.116 | 8.32 | 4.774 | True |
| 2026-12-20 03:45 | 5000 | 1.93 | 1.112 | 6.37 | 2.1 | True |
