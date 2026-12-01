# Finetune report -- ETCUSDT 15m

_Last run (UTC): 2026-12-01 22:15_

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

- Current-params net profit (full sample): **-10.07%**, PF 0.579, 62 trades, max DD -1163.67
- Optimizer out-of-sample: net **-2.33%**, PF 0.584, 21 trades
- Decision: **kept current params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-11-29 16:07 | 5000 | -11.1 | 0.543 | -1.95 | 0.766 | False |
| 2026-11-29 20:07 | 5000 | -10.75 | 0.557 | -1.4 | 0.83 | False |
| 2026-11-30 00:21 | 5000 | -11.35 | 0.543 | -3.35 | 0.608 | False |
| 2026-11-30 04:10 | 5000 | -11.35 | 0.543 | -4.82 | 0.43 | False |
| 2026-11-30 08:12 | 5000 | -11.35 | 0.543 | -5.98 | 0.341 | False |
| 2026-11-30 12:11 | 5000 | -11.35 | 0.543 | -5.96 | 0.342 | False |
| 2026-11-30 16:08 | 5000 | -11.35 | 0.543 | -6.46 | 0.313 | False |
| 2026-11-30 20:08 | 5000 | -11.47 | 0.54 | -5.53 | 0.36 | False |
| 2026-12-01 00:27 | 5000 | -11.27 | 0.546 | -5.02 | 0.385 | False |
| 2026-12-01 22:15 | 5000 | -10.07 | 0.579 | -2.33 | 0.584 | False |
