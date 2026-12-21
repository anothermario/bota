# Finetune report -- ETHUSDT 15m

_Last run (UTC): 2026-12-21 17:35_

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

- Current-params net profit (full sample): **-3.91%**, PF 0.854, 85 trades, max DD -880.24
- Optimizer out-of-sample: net **0.48%**, PF 1.058, 24 trades
- Decision: **PROMOTED new params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-19 03:56 | 5000 | -4.92 | 0.825 | 3.21 | 1.424 | True |
| 2026-12-19 09:54 | 5000 | -4.58 | 0.837 | 3.59 | 1.473 | True |
| 2026-12-19 16:32 | 5000 | -5.0 | 0.824 | 3.46 | 1.456 | True |
| 2026-12-19 22:47 | 5000 | -5.97 | 0.788 | 2.03 | 1.316 | True |
| 2026-12-20 03:44 | 5000 | -5.75 | 0.745 | 2.83 | 1.44 | True |
| 2026-12-20 09:55 | 5000 | -4.94 | 0.795 | 2.92 | 1.459 | True |
| 2026-12-20 16:51 | 5000 | -1.45 | 0.937 | 2.72 | 1.364 | True |
| 2026-12-20 23:04 | 5000 | -3.52 | 0.866 | 2.52 | 1.338 | True |
| 2026-12-21 04:03 | 5000 | -3.54 | 0.866 | 2.5 | 1.338 | True |
| 2026-12-21 17:35 | 5000 | -3.91 | 0.854 | 0.48 | 1.058 | True |
