# Finetune report -- BTCUSDT 15m

_Last run (UTC): 2026-11-30 16:08_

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

- Current-params net profit (full sample): **-10.16%**, PF 0.603, 71 trades, max DD -1016.15
- Optimizer out-of-sample: net **-6.84%**, PF 0.22, 21 trades
- Decision: **kept current params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-11-29 04:08 | 5000 | -8.98 | 0.645 | -4.37 | 0.502 | False |
| 2026-11-29 08:09 | 5000 | -8.98 | 0.645 | -4.36 | 0.503 | False |
| 2026-11-29 12:09 | 5000 | -8.98 | 0.645 | -3.76 | 0.54 | False |
| 2026-11-29 16:07 | 5000 | -9.31 | 0.627 | -3.78 | 0.541 | False |
| 2026-11-29 20:07 | 5000 | -9.32 | 0.627 | -3.66 | 0.556 | False |
| 2026-11-30 00:21 | 5000 | -9.74 | 0.621 | -7.41 | 0.205 | False |
| 2026-11-30 04:09 | 5000 | -10.03 | 0.609 | -7.41 | 0.205 | False |
| 2026-11-30 08:12 | 5000 | -10.16 | 0.603 | -7.42 | 0.205 | False |
| 2026-11-30 12:11 | 5000 | -10.16 | 0.603 | -6.84 | 0.22 | False |
| 2026-11-30 16:08 | 5000 | -10.16 | 0.603 | -6.84 | 0.22 | False |
