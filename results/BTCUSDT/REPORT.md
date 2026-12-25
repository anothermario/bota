# Finetune report -- BTCUSDT 15m

_Last run (UTC): 2026-12-25 21:07_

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

- Current-params net profit (full sample): **-5.97%**, PF 0.791, 77 trades, max DD -1277.07
- Optimizer out-of-sample: net **-3.15%**, PF 0.633, 24 trades
- Decision: **kept current params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-23 00:10 | 5000 | -8.69 | 0.703 | -3.05 | 0.649 | False |
| 2026-12-23 11:10 | 5000 | -8.85 | 0.699 | -3.05 | 0.649 | False |
| 2026-12-23 18:40 | 5000 | -8.52 | 0.708 | -3.05 | 0.649 | False |
| 2026-12-23 23:57 | 5000 | -8.91 | 0.697 | -2.26 | 0.716 | False |
| 2026-12-24 05:24 | 5000 | -8.37 | 0.712 | -2.26 | 0.715 | False |
| 2026-12-24 15:26 | 5000 | -6.99 | 0.757 | -1.25 | 0.845 | False |
| 2026-12-24 21:01 | 5000 | -7.72 | 0.737 | -2.86 | 0.654 | False |
| 2026-12-25 04:44 | 5000 | -7.12 | 0.755 | -2.64 | 0.672 | False |
| 2026-12-25 15:29 | 5000 | -6.67 | 0.771 | -3.35 | 0.596 | False |
| 2026-12-25 21:07 | 5000 | -5.97 | 0.791 | -3.15 | 0.633 | False |
