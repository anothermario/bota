# Finetune report -- ETHUSDT 15m

_Last run (UTC): 2026-12-01 00:27_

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

- Current-params net profit (full sample): **-12.79%**, PF 0.483, 71 trades, max DD -1474.06
- Optimizer out-of-sample: net **-10.11%**, PF 0.101, 24 trades
- Decision: **kept current params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-11-29 12:10 | 5000 | -12.08 | 0.497 | -6.77 | 0.359 | False |
| 2026-11-29 16:07 | 5000 | -12.08 | 0.497 | -6.75 | 0.36 | False |
| 2026-11-29 20:07 | 5000 | -12.08 | 0.497 | -6.7 | 0.368 | False |
| 2026-11-30 00:21 | 5000 | -12.79 | 0.483 | -10.13 | 0.1 | False |
| 2026-11-30 04:09 | 5000 | -12.79 | 0.483 | -10.13 | 0.1 | False |
| 2026-11-30 08:12 | 5000 | -12.79 | 0.483 | -11.01 | 0.092 | False |
| 2026-11-30 12:11 | 5000 | -12.79 | 0.483 | -10.11 | 0.101 | False |
| 2026-11-30 16:08 | 5000 | -12.79 | 0.483 | -10.11 | 0.101 | False |
| 2026-11-30 20:07 | 5000 | -12.8 | 0.482 | -10.11 | 0.101 | False |
| 2026-12-01 00:27 | 5000 | -12.79 | 0.483 | -10.11 | 0.101 | False |
