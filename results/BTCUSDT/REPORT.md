# Finetune report -- BTCUSDT 15m

_Last run (UTC): 2026-12-19 09:54_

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

- Current-params net profit (full sample): **-10.66%**, PF 0.635, 79 trades, max DD -1066.45
- Optimizer out-of-sample: net **-3.88%**, PF 0.594, 24 trades
- Decision: **kept current params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-16 20:47 | 5000 | -11.14 | 0.616 | -3.23 | 0.647 | False |
| 2026-12-17 04:44 | 5000 | -10.41 | 0.634 | -3.26 | 0.647 | False |
| 2026-12-17 14:52 | 5000 | -10.13 | 0.649 | -1.55 | 0.816 | False |
| 2026-12-17 20:17 | 5000 | -10.88 | 0.632 | -2.37 | 0.744 | False |
| 2026-12-18 04:00 | 5000 | -10.89 | 0.632 | -2.67 | 0.722 | False |
| 2026-12-18 10:27 | 5000 | -10.34 | 0.646 | -2.65 | 0.724 | False |
| 2026-12-18 17:24 | 5000 | -10.64 | 0.635 | -4.74 | 0.541 | False |
| 2026-12-18 23:21 | 5000 | -10.65 | 0.635 | -3.86 | 0.594 | False |
| 2026-12-19 03:56 | 5000 | -10.66 | 0.635 | -3.87 | 0.594 | False |
| 2026-12-19 09:54 | 5000 | -10.66 | 0.635 | -3.88 | 0.594 | False |
