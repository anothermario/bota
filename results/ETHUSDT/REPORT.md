# Finetune report -- ETHUSDT 15m

_Last run (UTC): 2026-12-23 00:10_

## Current params (live)

```json
{
  "er_len": 20,
  "kama_fast": 2,
  "kama_slow": 30,
  "er_thresh": 0.3,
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

- Current-params net profit (full sample): **-3.94%**, PF 0.856, 87 trades, max DD -882.27
- Optimizer out-of-sample: net **0.35%**, PF 1.038, 25 trades
- Decision: **PROMOTED new params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-20 03:44 | 5000 | -5.75 | 0.745 | 2.83 | 1.44 | True |
| 2026-12-20 09:55 | 5000 | -4.94 | 0.795 | 2.92 | 1.459 | True |
| 2026-12-20 16:51 | 5000 | -1.45 | 0.937 | 2.72 | 1.364 | True |
| 2026-12-20 23:04 | 5000 | -3.52 | 0.866 | 2.52 | 1.338 | True |
| 2026-12-21 04:03 | 5000 | -3.54 | 0.866 | 2.5 | 1.338 | True |
| 2026-12-21 17:35 | 5000 | -3.91 | 0.854 | 0.48 | 1.058 | True |
| 2026-12-22 01:58 | 5000 | -3.84 | 0.856 | 1.5 | 1.192 | True |
| 2026-12-22 10:59 | 5000 | -4.69 | 0.83 | 0.63 | 1.072 | True |
| 2026-12-22 18:46 | 5000 | -5.08 | 0.818 | -0.54 | 0.943 | False |
| 2026-12-23 00:10 | 5000 | -3.94 | 0.856 | 0.35 | 1.038 | True |
