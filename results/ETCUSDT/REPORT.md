# Finetune report -- ETCUSDT 15m

_Last run (UTC): 2026-12-19 09:54_

## Current params (live)

```json
{
  "er_len": 20,
  "kama_fast": 2,
  "kama_slow": 30,
  "er_thresh": 0.35,
  "use_adx": true,
  "adx_len": 14,
  "adx_thresh": 20.0,
  "don_len": 30,
  "atr_len": 14,
  "atr_mult": 3.5,
  "chand_len": 26,
  "risk_pct": 1.0,
  "allow_short": true
}
```

## Latest cycle

- Current-params net profit (full sample): **-1.81%**, PF 0.929, 77 trades, max DD -847.89
- Optimizer out-of-sample: net **4.75%**, PF 2.601, 15 trades
- Decision: **PROMOTED new params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-16 20:48 | 5000 | -1.8 | 0.904 | 5.86 | 3.084 | True |
| 2026-12-17 04:44 | 5000 | -1.97 | 0.896 | 4.54 | 2.026 | True |
| 2026-12-17 14:52 | 5000 | -2.58 | 0.869 | 5.32 | 2.195 | True |
| 2026-12-17 20:18 | 5000 | -3.38 | 0.834 | 5.55 | 2.984 | True |
| 2026-12-18 04:00 | 5000 | -1.64 | 0.913 | 3.64 | 1.8 | True |
| 2026-12-18 10:27 | 5000 | -2.76 | 0.861 | 4.47 | 2.179 | True |
| 2026-12-18 17:25 | 5000 | -2.86 | 0.857 | 3.87 | 2.014 | True |
| 2026-12-18 23:21 | 5000 | -1.31 | 0.93 | 4.75 | 2.6 | True |
| 2026-12-19 03:56 | 5000 | -1.31 | 0.93 | 5.09 | 1.76 | True |
| 2026-12-19 09:54 | 5000 | -1.81 | 0.929 | 4.75 | 2.601 | True |
