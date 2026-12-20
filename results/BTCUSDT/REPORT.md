# Finetune report -- BTCUSDT 15m

_Last run (UTC): 2026-12-20 09:55_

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

- Current-params net profit (full sample): **-9.66%**, PF 0.662, 79 trades, max DD -1008.24
- Optimizer out-of-sample: net **-4.35%**, PF 0.496, 23 trades
- Decision: **kept current params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-18 04:00 | 5000 | -10.89 | 0.632 | -2.67 | 0.722 | False |
| 2026-12-18 10:27 | 5000 | -10.34 | 0.646 | -2.65 | 0.724 | False |
| 2026-12-18 17:24 | 5000 | -10.64 | 0.635 | -4.74 | 0.541 | False |
| 2026-12-18 23:21 | 5000 | -10.65 | 0.635 | -3.86 | 0.594 | False |
| 2026-12-19 03:56 | 5000 | -10.66 | 0.635 | -3.87 | 0.594 | False |
| 2026-12-19 09:54 | 5000 | -10.66 | 0.635 | -3.88 | 0.594 | False |
| 2026-12-19 16:32 | 5000 | -10.53 | 0.639 | -2.51 | 0.714 | False |
| 2026-12-19 22:46 | 5000 | -9.93 | 0.654 | -1.97 | 0.775 | False |
| 2026-12-20 03:44 | 5000 | -9.12 | 0.676 | -3.54 | 0.593 | False |
| 2026-12-20 09:55 | 5000 | -9.66 | 0.662 | -4.35 | 0.496 | False |
