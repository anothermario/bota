# Finetune report -- ETCUSDT 15m

_Last run (UTC): 2026-12-16 09:06_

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

- Current-params net profit (full sample): **-2.72%**, PF 0.859, 59 trades, max DD -873.81
- Optimizer out-of-sample: net **5.26%**, PF 2.55, 16 trades
- Decision: **PROMOTED new params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-10 02:26 | 5000 | -6.76 | 0.771 | 2.23 | 1.487 | True |
| 2026-12-10 19:14 | 5000 | -5.14 | 0.762 | 2.12 | 1.455 | True |
| 2026-12-11 09:59 | 5000 | -3.68 | 0.82 | -0.69 | 0.904 | False |
| 2026-12-12 05:09 | 5000 | -3.19 | 0.845 | 1.73 | 1.375 | True |
| 2026-12-12 23:42 | 5000 | -4.21 | 0.793 | 1.9 | 1.427 | True |
| 2026-12-13 11:47 | 5000 | -3.46 | 0.827 | 4.23 | 1.951 | True |
| 2026-12-14 03:18 | 5000 | -3.8 | 0.809 | 2.96 | 1.675 | True |
| 2026-12-14 20:26 | 5000 | -3.71 | 0.814 | 3.84 | 2.085 | True |
| 2026-12-15 18:25 | 5000 | -1.71 | 0.912 | 6.09 | 3.151 | True |
| 2026-12-16 09:06 | 5000 | -2.72 | 0.859 | 5.26 | 2.55 | True |
