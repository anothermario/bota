# Finetune report -- BTCUSDT 15m

_Last run (UTC): 2026-12-24 15:26_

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

- Current-params net profit (full sample): **-6.99%**, PF 0.757, 77 trades, max DD -1256.56
- Optimizer out-of-sample: net **-1.25%**, PF 0.845, 23 trades
- Decision: **kept current params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-21 17:35 | 5000 | -8.5 | 0.696 | -4.56 | 0.489 | False |
| 2026-12-22 01:58 | 5000 | -9.16 | 0.68 | -4.3 | 0.506 | False |
| 2026-12-22 10:59 | 5000 | -9.79 | 0.665 | -4.96 | 0.47 | False |
| 2026-12-22 18:46 | 5000 | -9.79 | 0.665 | -4.89 | 0.474 | False |
| 2026-12-23 00:10 | 5000 | -8.69 | 0.703 | -3.05 | 0.649 | False |
| 2026-12-23 11:10 | 5000 | -8.85 | 0.699 | -3.05 | 0.649 | False |
| 2026-12-23 18:40 | 5000 | -8.52 | 0.708 | -3.05 | 0.649 | False |
| 2026-12-23 23:57 | 5000 | -8.91 | 0.697 | -2.26 | 0.716 | False |
| 2026-12-24 05:24 | 5000 | -8.37 | 0.712 | -2.26 | 0.715 | False |
| 2026-12-24 15:26 | 5000 | -6.99 | 0.757 | -1.25 | 0.845 | False |
