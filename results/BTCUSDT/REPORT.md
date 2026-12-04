# Finetune report -- BTCUSDT 15m

_Last run (UTC): 2026-12-04 13:01_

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

- Current-params net profit (full sample): **-9.4%**, PF 0.649, 73 trades, max DD -1037.4
- Optimizer out-of-sample: net **-4.86%**, PF 0.46, 23 trades
- Decision: **kept current params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-11-30 04:09 | 5000 | -10.03 | 0.609 | -7.41 | 0.205 | False |
| 2026-11-30 08:12 | 5000 | -10.16 | 0.603 | -7.42 | 0.205 | False |
| 2026-11-30 12:11 | 5000 | -10.16 | 0.603 | -6.84 | 0.22 | False |
| 2026-11-30 16:08 | 5000 | -10.16 | 0.603 | -6.84 | 0.22 | False |
| 2026-11-30 20:07 | 5000 | -10.16 | 0.603 | -6.84 | 0.22 | False |
| 2026-12-01 00:27 | 5000 | -10.18 | 0.603 | -6.86 | 0.22 | False |
| 2026-12-01 22:15 | 5000 | -9.17 | 0.641 | -5.81 | 0.337 | False |
| 2026-12-02 20:12 | 5000 | -9.78 | 0.628 | -5.79 | 0.339 | False |
| 2026-12-03 23:52 | 5000 | -8.97 | 0.659 | -4.91 | 0.455 | False |
| 2026-12-04 13:01 | 5000 | -9.4 | 0.649 | -4.86 | 0.46 | False |
