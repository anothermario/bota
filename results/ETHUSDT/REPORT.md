# Finetune report -- ETHUSDT 15m

_Last run (UTC): 2026-12-05 16:49_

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

- Current-params net profit (full sample): **-12.48%**, PF 0.457, 72 trades, max DD -1448.94
- Optimizer out-of-sample: net **-7.0%**, PF 0.417, 31 trades
- Decision: **kept current params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-11-30 16:08 | 5000 | -12.79 | 0.483 | -10.11 | 0.101 | False |
| 2026-11-30 20:07 | 5000 | -12.8 | 0.482 | -10.11 | 0.101 | False |
| 2026-12-01 00:27 | 5000 | -12.79 | 0.483 | -10.11 | 0.101 | False |
| 2026-12-01 22:15 | 5000 | -12.27 | 0.5 | -9.84 | 0.126 | False |
| 2026-12-02 20:12 | 5000 | -11.82 | 0.514 | -9.07 | 0.16 | False |
| 2026-12-03 23:52 | 5000 | -11.27 | 0.506 | -8.16 | 0.333 | False |
| 2026-12-04 13:01 | 5000 | -11.5 | 0.501 | -7.45 | 0.356 | False |
| 2026-12-04 22:59 | 5000 | -11.06 | 0.523 | -6.74 | 0.417 | False |
| 2026-12-05 06:08 | 5000 | -11.12 | 0.522 | -6.74 | 0.418 | False |
| 2026-12-05 16:49 | 5000 | -12.48 | 0.457 | -7.0 | 0.417 | False |
