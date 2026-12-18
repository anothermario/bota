# Finetune report -- ETHUSDT 15m

_Last run (UTC): 2026-12-18 10:27_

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

- Current-params net profit (full sample): **-6.51%**, PF 0.768, 89 trades, max DD -1050.27
- Optimizer out-of-sample: net **3.96%**, PF 1.484, 27 trades
- Decision: **PROMOTED new params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-14 03:18 | 5000 | -10.36 | 0.621 | 1.87 | 1.339 | True |
| 2026-12-14 20:26 | 5000 | -10.31 | 0.624 | 1.23 | 1.201 | True |
| 2026-12-15 18:25 | 5000 | -10.87 | 0.613 | 0.75 | 1.106 | True |
| 2026-12-16 09:06 | 5000 | -10.43 | 0.623 | 0.19 | 1.027 | True |
| 2026-12-16 20:48 | 5000 | -10.19 | 0.629 | -0.29 | 0.963 | False |
| 2026-12-17 04:44 | 5000 | -10.32 | 0.626 | -2.03 | 0.778 | False |
| 2026-12-17 14:52 | 5000 | -10.32 | 0.626 | -1.2 | 0.857 | False |
| 2026-12-17 20:17 | 5000 | -8.19 | 0.712 | 1.99 | 1.237 | True |
| 2026-12-18 04:00 | 5000 | -7.35 | 0.739 | 1.58 | 1.182 | True |
| 2026-12-18 10:27 | 5000 | -6.51 | 0.768 | 3.96 | 1.484 | True |
