# Finetune report -- ETCUSDT 15m

_Last run (UTC): 2026-12-28 18:35_

## Current params (live)

```json
{
  "er_len": 20,
  "kama_fast": 2,
  "kama_slow": 30,
  "er_thresh": 0.25,
  "use_adx": true,
  "adx_len": 14,
  "adx_thresh": 20.0,
  "don_len": 30,
  "atr_len": 14,
  "atr_mult": 3.0,
  "chand_len": 26,
  "risk_pct": 1.0,
  "allow_short": true
}
```

## Latest cycle

- Current-params net profit (full sample): **2.56%**, PF 1.095, 77 trades, max DD -611.92
- Optimizer out-of-sample: net **-0.28%**, PF 0.976, 26 trades
- Decision: **kept current params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-25 21:07 | 5000 | 5.1 | 1.205 | 4.25 | 1.521 | True |
| 2026-12-26 04:41 | 5000 | 5.38 | 1.217 | 3.87 | 1.454 | True |
| 2026-12-26 14:41 | 5000 | 3.84 | 1.151 | 3.99 | 1.547 | True |
| 2026-12-26 19:56 | 5000 | 4.21 | 1.178 | 3.75 | 1.436 | True |
| 2026-12-26 23:25 | 5000 | 3.82 | 1.149 | 4.14 | 1.488 | True |
| 2026-12-27 04:27 | 5000 | 4.77 | 1.193 | 4.1 | 1.488 | True |
| 2026-12-27 15:04 | 5000 | 2.66 | 1.103 | 3.07 | 1.322 | True |
| 2026-12-27 20:22 | 5000 | 2.62 | 1.103 | 3.03 | 1.322 | True |
| 2026-12-28 04:53 | 5000 | 0.8 | 1.03 | 1.92 | 1.183 | True |
| 2026-12-28 18:35 | 5000 | 2.56 | 1.095 | -0.28 | 0.976 | False |
