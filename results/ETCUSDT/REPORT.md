# Finetune report -- ETCUSDT 15m

_Last run (UTC): 2026-12-25 04:44_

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

- Current-params net profit (full sample): **6.61%**, PF 1.267, 75 trades, max DD -512.51
- Optimizer out-of-sample: net **4.62%**, PF 1.587, 21 trades
- Decision: **PROMOTED new params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-22 10:59 | 5000 | 6.18 | 1.267 | 5.25 | 1.835 | True |
| 2026-12-22 18:46 | 5000 | 5.12 | 1.209 | 3.75 | 1.476 | True |
| 2026-12-23 00:10 | 5000 | 6.49 | 1.264 | 5.88 | 1.817 | True |
| 2026-12-23 11:10 | 5000 | 5.46 | 1.216 | 5.88 | 1.817 | True |
| 2026-12-23 18:41 | 5000 | 5.99 | 1.241 | 5.88 | 1.817 | True |
| 2026-12-23 23:57 | 5000 | 6.0 | 1.241 | 5.88 | 1.817 | True |
| 2026-12-24 05:25 | 5000 | 6.49 | 1.264 | 5.85 | 1.813 | True |
| 2026-12-24 15:26 | 5000 | 7.48 | 1.315 | 5.27 | 1.74 | True |
| 2026-12-24 21:01 | 5000 | 7.21 | 1.3 | 4.47 | 1.57 | True |
| 2026-12-25 04:44 | 5000 | 6.61 | 1.267 | 4.62 | 1.587 | True |
