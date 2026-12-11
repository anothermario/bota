# Finetune report -- BTCUSDT 15m

_Last run (UTC): 2026-12-11 09:58_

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

- Current-params net profit (full sample): **-9.16%**, PF 0.675, 76 trades, max DD -1230.17
- Optimizer out-of-sample: net **-2.69%**, PF 0.683, 21 trades
- Decision: **kept current params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-06 12:53 | 5000 | -8.99 | 0.671 | -2.11 | 0.791 | False |
| 2026-12-06 22:38 | 5000 | -9.7 | 0.654 | -5.14 | 0.514 | False |
| 2026-12-07 06:22 | 5000 | -10.19 | 0.642 | -4.7 | 0.504 | False |
| 2026-12-07 21:26 | 5000 | -9.71 | 0.655 | -6.64 | 0.388 | False |
| 2026-12-08 09:55 | 5000 | -9.93 | 0.65 | -6.64 | 0.388 | False |
| 2026-12-08 23:08 | 5000 | -10.42 | 0.639 | -5.42 | 0.441 | False |
| 2026-12-09 09:47 | 5000 | -9.67 | 0.658 | -7.21 | 0.355 | False |
| 2026-12-10 02:26 | 5000 | -9.41 | 0.665 | -4.49 | 0.538 | False |
| 2026-12-10 19:14 | 5000 | -8.96 | 0.68 | -3.27 | 0.635 | False |
| 2026-12-11 09:58 | 5000 | -9.16 | 0.675 | -2.69 | 0.683 | False |
