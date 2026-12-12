# Finetune report -- ETHUSDT 15m

_Last run (UTC): 2026-12-12 05:09_

## Current params (live)

```json
{
  "er_len": 20,
  "kama_fast": 2,
  "kama_slow": 30,
  "er_thresh": 0.3,
  "use_adx": true,
  "adx_len": 14,
  "adx_thresh": 20.0,
  "don_len": 15,
  "atr_len": 14,
  "atr_mult": 3.5,
  "chand_len": 22,
  "risk_pct": 1.0,
  "allow_short": true
}
```

## Latest cycle

- Current-params net profit (full sample): **-8.98%**, PF 0.665, 86 trades, max DD -1264.49
- Optimizer out-of-sample: net **1.04%**, PF 1.169, 22 trades
- Decision: **PROMOTED new params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-06 22:38 | 5000 | -11.71 | 0.479 | -6.23 | 0.427 | False |
| 2026-12-07 06:22 | 5000 | -10.89 | 0.499 | -5.8 | 0.449 | False |
| 2026-12-07 21:26 | 5000 | -10.98 | 0.5 | -6.5 | 0.449 | False |
| 2026-12-08 09:55 | 5000 | -11.17 | 0.495 | -6.49 | 0.449 | False |
| 2026-12-08 23:08 | 5000 | -10.87 | 0.502 | -5.11 | 0.513 | False |
| 2026-12-09 09:47 | 5000 | -11.24 | 0.483 | -5.21 | 0.492 | False |
| 2026-12-10 02:26 | 5000 | -9.76 | 0.55 | -2.96 | 0.7 | False |
| 2026-12-10 19:14 | 5000 | -9.82 | 0.549 | -3.31 | 0.676 | False |
| 2026-12-11 09:59 | 5000 | -9.0 | 0.573 | 0.61 | 1.095 | True |
| 2026-12-12 05:09 | 5000 | -8.98 | 0.665 | 1.04 | 1.169 | True |
