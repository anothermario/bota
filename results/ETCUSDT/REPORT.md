# Finetune report -- ETCUSDT 15m

_Last run (UTC): 2026-12-06 22:38_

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

- Current-params net profit (full sample): **-6.62%**, PF 0.707, 64 trades, max DD -1008.92
- Optimizer out-of-sample: net **2.42%**, PF 1.551, 20 trades
- Decision: **PROMOTED new params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-01 22:15 | 5000 | -10.07 | 0.579 | -2.33 | 0.584 | False |
| 2026-12-02 20:12 | 5000 | -8.74 | 0.625 | -2.52 | 0.616 | False |
| 2026-12-03 23:52 | 5000 | -9.29 | 0.586 | -0.68 | 0.847 | False |
| 2026-12-04 13:01 | 5000 | -9.47 | 0.583 | -1.53 | 0.712 | False |
| 2026-12-04 22:59 | 5000 | -7.58 | 0.666 | 0.53 | 1.1 | True |
| 2026-12-05 06:08 | 5000 | -7.46 | 0.669 | 0.82 | 1.164 | True |
| 2026-12-05 16:49 | 5000 | -6.64 | 0.702 | 2.86 | 1.652 | True |
| 2026-12-06 01:29 | 5000 | -6.56 | 0.699 | 1.32 | 1.288 | True |
| 2026-12-06 12:54 | 5000 | -7.65 | 0.662 | 1.49 | 1.343 | True |
| 2026-12-06 22:38 | 5000 | -6.62 | 0.707 | 2.42 | 1.551 | True |
