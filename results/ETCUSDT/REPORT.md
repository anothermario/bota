# Finetune report -- ETCUSDT 15m

_Last run (UTC): 2026-12-24 15:26_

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

- Current-params net profit (full sample): **7.48%**, PF 1.315, 73 trades, max DD -512.53
- Optimizer out-of-sample: net **5.27%**, PF 1.74, 20 trades
- Decision: **PROMOTED new params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-21 17:35 | 5000 | 5.1 | 1.229 | 4.26 | 1.79 | True |
| 2026-12-22 01:58 | 5000 | 6.33 | 1.276 | 6.16 | 2.133 | True |
| 2026-12-22 10:59 | 5000 | 6.18 | 1.267 | 5.25 | 1.835 | True |
| 2026-12-22 18:46 | 5000 | 5.12 | 1.209 | 3.75 | 1.476 | True |
| 2026-12-23 00:10 | 5000 | 6.49 | 1.264 | 5.88 | 1.817 | True |
| 2026-12-23 11:10 | 5000 | 5.46 | 1.216 | 5.88 | 1.817 | True |
| 2026-12-23 18:41 | 5000 | 5.99 | 1.241 | 5.88 | 1.817 | True |
| 2026-12-23 23:57 | 5000 | 6.0 | 1.241 | 5.88 | 1.817 | True |
| 2026-12-24 05:25 | 5000 | 6.49 | 1.264 | 5.85 | 1.813 | True |
| 2026-12-24 15:26 | 5000 | 7.48 | 1.315 | 5.27 | 1.74 | True |
