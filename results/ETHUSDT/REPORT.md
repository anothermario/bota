# Finetune report -- ETHUSDT 15m

_Last run (UTC): 2026-12-30 19:03_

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

- Current-params net profit (full sample): **-5.71%**, PF 0.811, 85 trades, max DD -696.32
- Optimizer out-of-sample: net **-0.69%**, PF 0.933, 27 trades
- Decision: **kept current params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-27 15:04 | 5000 | -7.44 | 0.751 | -1.25 | 0.871 | False |
| 2026-12-27 20:22 | 5000 | -6.85 | 0.767 | -1.25 | 0.871 | False |
| 2026-12-28 04:53 | 5000 | -6.9 | 0.766 | -1.35 | 0.873 | False |
| 2026-12-28 18:35 | 5000 | -4.8 | 0.833 | 0.11 | 1.011 | True |
| 2026-12-29 02:46 | 5000 | -4.19 | 0.853 | 0.74 | 1.08 | True |
| 2026-12-29 12:00 | 5000 | -4.05 | 0.858 | 0.62 | 1.062 | True |
| 2026-12-29 19:51 | 5000 | -5.06 | 0.829 | -0.32 | 0.971 | False |
| 2026-12-30 01:12 | 5000 | -5.8 | 0.808 | -1.1 | 0.901 | False |
| 2026-12-30 11:34 | 5000 | -5.65 | 0.813 | -1.36 | 0.875 | False |
| 2026-12-30 19:03 | 5000 | -5.71 | 0.811 | -0.69 | 0.933 | False |
