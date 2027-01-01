# Finetune report -- ETHUSDT 15m

_Last run (UTC): 2027-01-01 01:12_

## Current params (live)

```json
{
  "er_len": 20,
  "kama_fast": 2,
  "kama_slow": 30,
  "er_thresh": 0.35,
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

- Current-params net profit (full sample): **-4.18%**, PF 0.843, 77 trades, max DD -676.18
- Optimizer out-of-sample: net **0.52%**, PF 1.057, 26 trades
- Decision: **PROMOTED new params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-29 02:46 | 5000 | -4.19 | 0.853 | 0.74 | 1.08 | True |
| 2026-12-29 12:00 | 5000 | -4.05 | 0.858 | 0.62 | 1.062 | True |
| 2026-12-29 19:51 | 5000 | -5.06 | 0.829 | -0.32 | 0.971 | False |
| 2026-12-30 01:12 | 5000 | -5.8 | 0.808 | -1.1 | 0.901 | False |
| 2026-12-30 11:34 | 5000 | -5.65 | 0.813 | -1.36 | 0.875 | False |
| 2026-12-30 19:03 | 5000 | -5.71 | 0.811 | -0.69 | 0.933 | False |
| 2026-12-31 00:53 | 5000 | -6.3 | 0.796 | -0.32 | 0.97 | False |
| 2026-12-31 11:56 | 5000 | -5.6 | 0.817 | 0.51 | 1.053 | True |
| 2026-12-31 19:37 | 5000 | -4.79 | 0.822 | 1.23 | 1.139 | True |
| 2027-01-01 01:12 | 5000 | -4.18 | 0.843 | 0.52 | 1.057 | True |
