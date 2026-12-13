# Finetune report -- ETCUSDT 15m

_Last run (UTC): 2026-12-13 11:47_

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

- Current-params net profit (full sample): **-3.46%**, PF 0.827, 62 trades, max DD -923.64
- Optimizer out-of-sample: net **4.23%**, PF 1.951, 19 trades
- Decision: **PROMOTED new params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-07 21:26 | 5000 | -6.53 | 0.712 | 2.37 | 1.525 | True |
| 2026-12-08 09:55 | 5000 | -6.32 | 0.72 | 2.63 | 1.617 | True |
| 2026-12-08 23:08 | 5000 | -6.32 | 0.72 | 2.45 | 1.574 | True |
| 2026-12-09 09:48 | 5000 | -5.3 | 0.757 | 4.09 | 1.602 | True |
| 2026-12-10 02:26 | 5000 | -6.76 | 0.771 | 2.23 | 1.487 | True |
| 2026-12-10 19:14 | 5000 | -5.14 | 0.762 | 2.12 | 1.455 | True |
| 2026-12-11 09:59 | 5000 | -3.68 | 0.82 | -0.69 | 0.904 | False |
| 2026-12-12 05:09 | 5000 | -3.19 | 0.845 | 1.73 | 1.375 | True |
| 2026-12-12 23:42 | 5000 | -4.21 | 0.793 | 1.9 | 1.427 | True |
| 2026-12-13 11:47 | 5000 | -3.46 | 0.827 | 4.23 | 1.951 | True |
