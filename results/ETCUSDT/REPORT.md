# Finetune report -- ETCUSDT 15m

_Last run (UTC): 2026-12-31 00:53_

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

- Current-params net profit (full sample): **0.69%**, PF 1.024, 80 trades, max DD -763.88
- Optimizer out-of-sample: net **-2.43%**, PF 0.746, 24 trades
- Decision: **kept current params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-27 20:22 | 5000 | 2.62 | 1.103 | 3.03 | 1.322 | True |
| 2026-12-28 04:53 | 5000 | 0.8 | 1.03 | 1.92 | 1.183 | True |
| 2026-12-28 18:35 | 5000 | 2.56 | 1.095 | -0.28 | 0.976 | False |
| 2026-12-29 02:46 | 5000 | 2.25 | 1.082 | -0.17 | 0.984 | False |
| 2026-12-29 12:00 | 5000 | 0.74 | 1.025 | -1.4 | 0.884 | False |
| 2026-12-29 19:51 | 5000 | 0.28 | 1.01 | -2.95 | 0.753 | False |
| 2026-12-30 01:12 | 5000 | 0.08 | 1.003 | -3.56 | 0.715 | False |
| 2026-12-30 11:34 | 5000 | 0.59 | 1.02 | -3.93 | 0.683 | False |
| 2026-12-30 19:03 | 5000 | 0.76 | 1.026 | -3.93 | 0.683 | False |
| 2026-12-31 00:53 | 5000 | 0.69 | 1.024 | -2.43 | 0.746 | False |
