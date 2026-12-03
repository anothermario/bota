# Finetune report -- ETHUSDT 15m

_Last run (UTC): 2026-12-03 23:52_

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

- Current-params net profit (full sample): **-11.27%**, PF 0.506, 69 trades, max DD -1461.02
- Optimizer out-of-sample: net **-8.16%**, PF 0.333, 28 trades
- Decision: **kept current params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-11-30 00:21 | 5000 | -12.79 | 0.483 | -10.13 | 0.1 | False |
| 2026-11-30 04:09 | 5000 | -12.79 | 0.483 | -10.13 | 0.1 | False |
| 2026-11-30 08:12 | 5000 | -12.79 | 0.483 | -11.01 | 0.092 | False |
| 2026-11-30 12:11 | 5000 | -12.79 | 0.483 | -10.11 | 0.101 | False |
| 2026-11-30 16:08 | 5000 | -12.79 | 0.483 | -10.11 | 0.101 | False |
| 2026-11-30 20:07 | 5000 | -12.8 | 0.482 | -10.11 | 0.101 | False |
| 2026-12-01 00:27 | 5000 | -12.79 | 0.483 | -10.11 | 0.101 | False |
| 2026-12-01 22:15 | 5000 | -12.27 | 0.5 | -9.84 | 0.126 | False |
| 2026-12-02 20:12 | 5000 | -11.82 | 0.514 | -9.07 | 0.16 | False |
| 2026-12-03 23:52 | 5000 | -11.27 | 0.506 | -8.16 | 0.333 | False |
