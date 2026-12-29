# Finetune report -- ETHUSDT 15m

_Last run (UTC): 2026-12-29 02:46_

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

- Current-params net profit (full sample): **-4.19%**, PF 0.853, 84 trades, max DD -727.49
- Optimizer out-of-sample: net **0.74%**, PF 1.08, 28 trades
- Decision: **PROMOTED new params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-26 04:41 | 5000 | -5.47 | 0.817 | -1.59 | 0.841 | False |
| 2026-12-26 14:41 | 5000 | -5.85 | 0.803 | -1.61 | 0.838 | False |
| 2026-12-26 19:56 | 5000 | -5.85 | 0.803 | -1.61 | 0.838 | False |
| 2026-12-26 23:25 | 5000 | -5.85 | 0.803 | -1.61 | 0.839 | False |
| 2026-12-27 04:27 | 5000 | -5.85 | 0.803 | -0.64 | 0.929 | False |
| 2026-12-27 15:04 | 5000 | -7.44 | 0.751 | -1.25 | 0.871 | False |
| 2026-12-27 20:22 | 5000 | -6.85 | 0.767 | -1.25 | 0.871 | False |
| 2026-12-28 04:53 | 5000 | -6.9 | 0.766 | -1.35 | 0.873 | False |
| 2026-12-28 18:35 | 5000 | -4.8 | 0.833 | 0.11 | 1.011 | True |
| 2026-12-29 02:46 | 5000 | -4.19 | 0.853 | 0.74 | 1.08 | True |
