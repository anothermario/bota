# Finetune report -- ETHUSDT 15m

_Last run (UTC): 2026-11-29 00:21_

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

- Current-params net profit (full sample): **-11.06%**, PF 0.539, 71 trades, max DD -1394.26
- Optimizer out-of-sample: net **-6.66%**, PF 0.362, 22 trades
- Decision: **kept current params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-11-27 12:11 | 5000 | -10.72 | 0.556 | -5.86 | 0.468 | False |
| 2026-11-27 16:07 | 5000 | -10.84 | 0.555 | -6.5 | 0.443 | False |
| 2026-11-27 20:07 | 5000 | -10.84 | 0.555 | -6.69 | 0.425 | False |
| 2026-11-28 00:18 | 5000 | -10.59 | 0.562 | -6.07 | 0.451 | False |
| 2026-11-28 04:08 | 5000 | -10.61 | 0.56 | -6.09 | 0.449 | False |
| 2026-11-28 08:09 | 5000 | -11.07 | 0.539 | -5.55 | 0.5 | False |
| 2026-11-28 12:10 | 5000 | -11.07 | 0.539 | -7.82 | 0.32 | False |
| 2026-11-28 16:07 | 5000 | -11.07 | 0.539 | -7.82 | 0.322 | False |
| 2026-11-28 20:07 | 5000 | -11.07 | 0.539 | -7.96 | 0.318 | False |
| 2026-11-29 00:21 | 5000 | -11.06 | 0.539 | -6.66 | 0.362 | False |
