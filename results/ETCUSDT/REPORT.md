# Finetune report -- ETCUSDT 15m

_Last run (UTC): 2026-12-04 22:59_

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
  "chand_len": 18,
  "risk_pct": 1.0,
  "allow_short": true
}
```

## Latest cycle

- Current-params net profit (full sample): **-7.58%**, PF 0.666, 63 trades, max DD -1028.93
- Optimizer out-of-sample: net **0.53%**, PF 1.1, 22 trades
- Decision: **PROMOTED new params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-11-30 08:12 | 5000 | -11.35 | 0.543 | -5.98 | 0.341 | False |
| 2026-11-30 12:11 | 5000 | -11.35 | 0.543 | -5.96 | 0.342 | False |
| 2026-11-30 16:08 | 5000 | -11.35 | 0.543 | -6.46 | 0.313 | False |
| 2026-11-30 20:08 | 5000 | -11.47 | 0.54 | -5.53 | 0.36 | False |
| 2026-12-01 00:27 | 5000 | -11.27 | 0.546 | -5.02 | 0.385 | False |
| 2026-12-01 22:15 | 5000 | -10.07 | 0.579 | -2.33 | 0.584 | False |
| 2026-12-02 20:12 | 5000 | -8.74 | 0.625 | -2.52 | 0.616 | False |
| 2026-12-03 23:52 | 5000 | -9.29 | 0.586 | -0.68 | 0.847 | False |
| 2026-12-04 13:01 | 5000 | -9.47 | 0.583 | -1.53 | 0.712 | False |
| 2026-12-04 22:59 | 5000 | -7.58 | 0.666 | 0.53 | 1.1 | True |
