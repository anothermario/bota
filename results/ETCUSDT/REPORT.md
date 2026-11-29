# Finetune report -- ETCUSDT 15m

_Last run (UTC): 2026-11-29 12:10_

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

- Current-params net profit (full sample): **-10.37%**, PF 0.575, 63 trades, max DD -1185.93
- Optimizer out-of-sample: net **-2.65%**, PF 0.702, 26 trades
- Decision: **kept current params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-11-28 00:18 | 5000 | -10.61 | 0.555 | -3.21 | 0.628 | False |
| 2026-11-28 04:08 | 5000 | -10.61 | 0.555 | -3.91 | 0.579 | False |
| 2026-11-28 08:09 | 5000 | -10.64 | 0.555 | -3.24 | 0.629 | False |
| 2026-11-28 12:10 | 5000 | -10.64 | 0.555 | -4.19 | 0.561 | False |
| 2026-11-28 16:07 | 5000 | -10.95 | 0.541 | -4.49 | 0.528 | False |
| 2026-11-28 20:07 | 5000 | -10.89 | 0.543 | -4.18 | 0.55 | False |
| 2026-11-29 00:21 | 5000 | -9.78 | 0.589 | -2.13 | 0.745 | False |
| 2026-11-29 04:09 | 5000 | -9.78 | 0.589 | -2.13 | 0.745 | False |
| 2026-11-29 08:09 | 5000 | -10.56 | 0.57 | -2.62 | 0.704 | False |
| 2026-11-29 12:10 | 5000 | -10.37 | 0.575 | -2.65 | 0.702 | False |
