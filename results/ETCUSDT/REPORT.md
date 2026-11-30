# Finetune report -- ETCUSDT 15m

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
  "don_len": 30,
  "atr_len": 14,
  "atr_mult": 3.5,
  "chand_len": 26,
  "risk_pct": 1.0,
  "allow_short": true
}
```

## Latest cycle

- Current-params net profit (full sample): **-11.35%**, PF 0.543, 64 trades, max DD -1177.23
- Optimizer out-of-sample: net **-6.46%**, PF 0.313, 27 trades
- Decision: **kept current params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-11-29 04:09 | 5000 | -9.78 | 0.589 | -2.13 | 0.745 | False |
| 2026-11-29 08:09 | 5000 | -10.56 | 0.57 | -2.62 | 0.704 | False |
| 2026-11-29 12:10 | 5000 | -10.37 | 0.575 | -2.65 | 0.702 | False |
| 2026-11-29 16:07 | 5000 | -11.1 | 0.543 | -1.95 | 0.766 | False |
| 2026-11-29 20:07 | 5000 | -10.75 | 0.557 | -1.4 | 0.83 | False |
| 2026-11-30 00:21 | 5000 | -11.35 | 0.543 | -3.35 | 0.608 | False |
| 2026-11-30 04:10 | 5000 | -11.35 | 0.543 | -4.82 | 0.43 | False |
| 2026-11-30 08:12 | 5000 | -11.35 | 0.543 | -5.98 | 0.341 | False |
| 2026-11-30 12:11 | 5000 | -11.35 | 0.543 | -5.96 | 0.342 | False |
| 2026-11-30 16:08 | 5000 | -11.35 | 0.543 | -6.46 | 0.313 | False |
