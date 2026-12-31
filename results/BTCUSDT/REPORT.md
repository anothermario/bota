# Finetune report -- BTCUSDT 15m

_Last run (UTC): 2026-12-31 00:53_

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

- Current-params net profit (full sample): **-6.93%**, PF 0.757, 75 trades, max DD -1283.84
- Optimizer out-of-sample: net **-4.72%**, PF 0.472, 23 trades
- Decision: **kept current params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-27 20:22 | 5000 | -8.16 | 0.714 | -5.93 | 0.431 | False |
| 2026-12-28 04:53 | 5000 | -8.28 | 0.711 | -5.21 | 0.465 | False |
| 2026-12-28 18:34 | 5000 | -7.76 | 0.733 | -4.13 | 0.569 | False |
| 2026-12-29 02:46 | 5000 | -7.74 | 0.733 | -4.13 | 0.569 | False |
| 2026-12-29 12:00 | 5000 | -7.52 | 0.74 | -4.16 | 0.569 | False |
| 2026-12-29 19:51 | 5000 | -7.52 | 0.74 | -4.16 | 0.569 | False |
| 2026-12-30 01:12 | 5000 | -7.59 | 0.738 | -3.07 | 0.686 | False |
| 2026-12-30 11:34 | 5000 | -7.46 | 0.741 | -5.68 | 0.423 | False |
| 2026-12-30 19:03 | 5000 | -6.97 | 0.755 | -5.4 | 0.436 | False |
| 2026-12-31 00:53 | 5000 | -6.93 | 0.757 | -4.72 | 0.472 | False |
