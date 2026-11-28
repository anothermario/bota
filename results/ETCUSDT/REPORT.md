# Finetune report -- ETCUSDT 15m

_Last run (UTC): 2026-11-28 16:07_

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

- Current-params net profit (full sample): **-10.95%**, PF 0.541, 64 trades, max DD -1182.57
- Optimizer out-of-sample: net **-4.49%**, PF 0.528, 26 trades
- Decision: **kept current params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-11-27 04:08 | 5000 | -10.81 | 0.549 | -3.81 | 0.57 | False |
| 2026-11-27 08:10 | 5000 | -10.81 | 0.549 | -3.83 | 0.569 | False |
| 2026-11-27 12:11 | 5000 | -10.81 | 0.549 | -3.63 | 0.583 | False |
| 2026-11-27 16:08 | 5000 | -10.96 | 0.546 | -3.79 | 0.572 | False |
| 2026-11-27 20:07 | 5000 | -10.96 | 0.546 | -3.79 | 0.572 | False |
| 2026-11-28 00:18 | 5000 | -10.61 | 0.555 | -3.21 | 0.628 | False |
| 2026-11-28 04:08 | 5000 | -10.61 | 0.555 | -3.91 | 0.579 | False |
| 2026-11-28 08:09 | 5000 | -10.64 | 0.555 | -3.24 | 0.629 | False |
| 2026-11-28 12:10 | 5000 | -10.64 | 0.555 | -4.19 | 0.561 | False |
| 2026-11-28 16:07 | 5000 | -10.95 | 0.541 | -4.49 | 0.528 | False |
