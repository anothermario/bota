# Finetune report -- ETHUSDT 15m

_Last run (UTC): 2026-12-10 19:14_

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

- Current-params net profit (full sample): **-9.82%**, PF 0.549, 69 trades, max DD -1307.63
- Optimizer out-of-sample: net **-3.31%**, PF 0.676, 30 trades
- Decision: **kept current params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-06 01:29 | 5000 | -11.92 | 0.47 | -7.23 | 0.356 | False |
| 2026-12-06 12:53 | 5000 | -12.54 | 0.456 | -6.72 | 0.374 | False |
| 2026-12-06 22:38 | 5000 | -11.71 | 0.479 | -6.23 | 0.427 | False |
| 2026-12-07 06:22 | 5000 | -10.89 | 0.499 | -5.8 | 0.449 | False |
| 2026-12-07 21:26 | 5000 | -10.98 | 0.5 | -6.5 | 0.449 | False |
| 2026-12-08 09:55 | 5000 | -11.17 | 0.495 | -6.49 | 0.449 | False |
| 2026-12-08 23:08 | 5000 | -10.87 | 0.502 | -5.11 | 0.513 | False |
| 2026-12-09 09:47 | 5000 | -11.24 | 0.483 | -5.21 | 0.492 | False |
| 2026-12-10 02:26 | 5000 | -9.76 | 0.55 | -2.96 | 0.7 | False |
| 2026-12-10 19:14 | 5000 | -9.82 | 0.549 | -3.31 | 0.676 | False |
