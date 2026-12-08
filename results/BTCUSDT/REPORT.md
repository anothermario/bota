# Finetune report -- BTCUSDT 15m

_Last run (UTC): 2026-12-08 23:08_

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
  "don_len": 15,
  "atr_len": 14,
  "atr_mult": 3.5,
  "chand_len": 26,
  "risk_pct": 1.0,
  "allow_short": true
}
```

## Latest cycle

- Current-params net profit (full sample): **-10.42%**, PF 0.639, 78 trades, max DD -1231.83
- Optimizer out-of-sample: net **-5.42%**, PF 0.441, 22 trades
- Decision: **kept current params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-04 22:59 | 5000 | -9.41 | 0.649 | -4.87 | 0.46 | False |
| 2026-12-05 06:08 | 5000 | -8.18 | 0.701 | -3.35 | 0.627 | False |
| 2026-12-05 16:49 | 5000 | -9.74 | 0.651 | -3.88 | 0.605 | False |
| 2026-12-06 01:29 | 5000 | -9.74 | 0.651 | -3.61 | 0.633 | False |
| 2026-12-06 12:53 | 5000 | -8.99 | 0.671 | -2.11 | 0.791 | False |
| 2026-12-06 22:38 | 5000 | -9.7 | 0.654 | -5.14 | 0.514 | False |
| 2026-12-07 06:22 | 5000 | -10.19 | 0.642 | -4.7 | 0.504 | False |
| 2026-12-07 21:26 | 5000 | -9.71 | 0.655 | -6.64 | 0.388 | False |
| 2026-12-08 09:55 | 5000 | -9.93 | 0.65 | -6.64 | 0.388 | False |
| 2026-12-08 23:08 | 5000 | -10.42 | 0.639 | -5.42 | 0.441 | False |
