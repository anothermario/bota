# Finetune report -- ETHUSDT 15m

_Last run (UTC): 2026-12-27 04:27_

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

- Current-params net profit (full sample): **-5.85%**, PF 0.803, 87 trades, max DD -883.23
- Optimizer out-of-sample: net **-0.64%**, PF 0.929, 26 trades
- Decision: **kept current params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-24 15:26 | 5000 | -4.83 | 0.83 | 0.21 | 1.026 | True |
| 2026-12-24 21:01 | 5000 | -4.04 | 0.856 | -1.2 | 0.874 | False |
| 2026-12-25 04:44 | 5000 | -4.76 | 0.834 | -2.1 | 0.789 | False |
| 2026-12-25 15:29 | 5000 | -3.98 | 0.861 | -0.92 | 0.909 | False |
| 2026-12-25 21:07 | 5000 | -3.9 | 0.864 | -0.57 | 0.942 | False |
| 2026-12-26 04:41 | 5000 | -5.47 | 0.817 | -1.59 | 0.841 | False |
| 2026-12-26 14:41 | 5000 | -5.85 | 0.803 | -1.61 | 0.838 | False |
| 2026-12-26 19:56 | 5000 | -5.85 | 0.803 | -1.61 | 0.838 | False |
| 2026-12-26 23:25 | 5000 | -5.85 | 0.803 | -1.61 | 0.839 | False |
| 2026-12-27 04:27 | 5000 | -5.85 | 0.803 | -0.64 | 0.929 | False |
