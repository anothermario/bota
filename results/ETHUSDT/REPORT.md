# Finetune report -- ETHUSDT 15m

_Last run (UTC): 2026-12-17 14:52_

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

- Current-params net profit (full sample): **-10.32%**, PF 0.626, 85 trades, max DD -1043.42
- Optimizer out-of-sample: net **-1.2%**, PF 0.857, 25 trades
- Decision: **kept current params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-12 05:09 | 5000 | -8.98 | 0.665 | 1.04 | 1.169 | True |
| 2026-12-12 23:42 | 5000 | -9.52 | 0.642 | 1.29 | 1.216 | True |
| 2026-12-13 11:47 | 5000 | -9.8 | 0.635 | 1.66 | 1.301 | True |
| 2026-12-14 03:18 | 5000 | -10.36 | 0.621 | 1.87 | 1.339 | True |
| 2026-12-14 20:26 | 5000 | -10.31 | 0.624 | 1.23 | 1.201 | True |
| 2026-12-15 18:25 | 5000 | -10.87 | 0.613 | 0.75 | 1.106 | True |
| 2026-12-16 09:06 | 5000 | -10.43 | 0.623 | 0.19 | 1.027 | True |
| 2026-12-16 20:48 | 5000 | -10.19 | 0.629 | -0.29 | 0.963 | False |
| 2026-12-17 04:44 | 5000 | -10.32 | 0.626 | -2.03 | 0.778 | False |
| 2026-12-17 14:52 | 5000 | -10.32 | 0.626 | -1.2 | 0.857 | False |
