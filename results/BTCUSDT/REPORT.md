# Finetune report -- BTCUSDT 15m

_Last run (UTC): 2026-12-23 00:10_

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

- Current-params net profit (full sample): **-8.69%**, PF 0.703, 78 trades, max DD -1246.26
- Optimizer out-of-sample: net **-3.05%**, PF 0.649, 23 trades
- Decision: **kept current params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-20 03:44 | 5000 | -9.12 | 0.676 | -3.54 | 0.593 | False |
| 2026-12-20 09:55 | 5000 | -9.66 | 0.662 | -4.35 | 0.496 | False |
| 2026-12-20 16:51 | 5000 | -6.48 | 0.772 | -3.96 | 0.519 | False |
| 2026-12-20 23:04 | 5000 | -8.6 | 0.691 | -3.56 | 0.55 | False |
| 2026-12-21 04:03 | 5000 | -7.87 | 0.712 | -3.56 | 0.55 | False |
| 2026-12-21 17:35 | 5000 | -8.5 | 0.696 | -4.56 | 0.489 | False |
| 2026-12-22 01:58 | 5000 | -9.16 | 0.68 | -4.3 | 0.506 | False |
| 2026-12-22 10:59 | 5000 | -9.79 | 0.665 | -4.96 | 0.47 | False |
| 2026-12-22 18:46 | 5000 | -9.79 | 0.665 | -4.89 | 0.474 | False |
| 2026-12-23 00:10 | 5000 | -8.69 | 0.703 | -3.05 | 0.649 | False |
