# Finetune report -- BTCUSDT 15m

_Last run (UTC): 2026-12-02 20:12_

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

- Current-params net profit (full sample): **-9.78%**, PF 0.628, 72 trades, max DD -1030.61
- Optimizer out-of-sample: net **-5.79%**, PF 0.339, 22 trades
- Decision: **kept current params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-11-29 20:07 | 5000 | -9.32 | 0.627 | -3.66 | 0.556 | False |
| 2026-11-30 00:21 | 5000 | -9.74 | 0.621 | -7.41 | 0.205 | False |
| 2026-11-30 04:09 | 5000 | -10.03 | 0.609 | -7.41 | 0.205 | False |
| 2026-11-30 08:12 | 5000 | -10.16 | 0.603 | -7.42 | 0.205 | False |
| 2026-11-30 12:11 | 5000 | -10.16 | 0.603 | -6.84 | 0.22 | False |
| 2026-11-30 16:08 | 5000 | -10.16 | 0.603 | -6.84 | 0.22 | False |
| 2026-11-30 20:07 | 5000 | -10.16 | 0.603 | -6.84 | 0.22 | False |
| 2026-12-01 00:27 | 5000 | -10.18 | 0.603 | -6.86 | 0.22 | False |
| 2026-12-01 22:15 | 5000 | -9.17 | 0.641 | -5.81 | 0.337 | False |
| 2026-12-02 20:12 | 5000 | -9.78 | 0.628 | -5.79 | 0.339 | False |
