# Finetune report -- ETCUSDT 15m

_Last run (UTC): 2027-01-02 04:56_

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

- Current-params net profit (full sample): **3.72%**, PF 1.134, 81 trades, max DD -775.31
- Optimizer out-of-sample: net **-1.87%**, PF 0.835, 29 trades
- Decision: **kept current params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-30 01:12 | 5000 | 0.08 | 1.003 | -3.56 | 0.715 | False |
| 2026-12-30 11:34 | 5000 | 0.59 | 1.02 | -3.93 | 0.683 | False |
| 2026-12-30 19:03 | 5000 | 0.76 | 1.026 | -3.93 | 0.683 | False |
| 2026-12-31 00:53 | 5000 | 0.69 | 1.024 | -2.43 | 0.746 | False |
| 2026-12-31 11:57 | 5000 | 0.8 | 1.028 | -2.2 | 0.769 | False |
| 2026-12-31 19:37 | 5000 | 0.58 | 1.021 | -4.16 | 0.664 | False |
| 2027-01-01 01:12 | 5000 | 1.4 | 1.049 | -2.57 | 0.73 | False |
| 2027-01-01 12:11 | 5000 | 2.07 | 1.075 | -2.61 | 0.73 | False |
| 2027-01-01 21:58 | 5000 | 1.63 | 1.058 | -3.86 | 0.689 | False |
| 2027-01-02 04:56 | 5000 | 3.72 | 1.134 | -1.87 | 0.835 | False |
