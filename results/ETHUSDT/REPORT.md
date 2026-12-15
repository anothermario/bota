# Finetune report -- ETHUSDT 15m

_Last run (UTC): 2026-12-15 18:25_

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

- Current-params net profit (full sample): **-10.87%**, PF 0.613, 85 trades, max DD -1203.42
- Optimizer out-of-sample: net **0.75%**, PF 1.106, 24 trades
- Decision: **PROMOTED new params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-09 09:47 | 5000 | -11.24 | 0.483 | -5.21 | 0.492 | False |
| 2026-12-10 02:26 | 5000 | -9.76 | 0.55 | -2.96 | 0.7 | False |
| 2026-12-10 19:14 | 5000 | -9.82 | 0.549 | -3.31 | 0.676 | False |
| 2026-12-11 09:59 | 5000 | -9.0 | 0.573 | 0.61 | 1.095 | True |
| 2026-12-12 05:09 | 5000 | -8.98 | 0.665 | 1.04 | 1.169 | True |
| 2026-12-12 23:42 | 5000 | -9.52 | 0.642 | 1.29 | 1.216 | True |
| 2026-12-13 11:47 | 5000 | -9.8 | 0.635 | 1.66 | 1.301 | True |
| 2026-12-14 03:18 | 5000 | -10.36 | 0.621 | 1.87 | 1.339 | True |
| 2026-12-14 20:26 | 5000 | -10.31 | 0.624 | 1.23 | 1.201 | True |
| 2026-12-15 18:25 | 5000 | -10.87 | 0.613 | 0.75 | 1.106 | True |
