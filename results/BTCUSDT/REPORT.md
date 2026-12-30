# Finetune report -- BTCUSDT 15m

_Last run (UTC): 2026-12-30 11:34_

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

- Current-params net profit (full sample): **-7.46%**, PF 0.741, 77 trades, max DD -1276.23
- Optimizer out-of-sample: net **-5.68%**, PF 0.423, 25 trades
- Decision: **kept current params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-27 04:27 | 5000 | -6.3 | 0.781 | -4.61 | 0.516 | False |
| 2026-12-27 15:04 | 5000 | -8.15 | 0.714 | -5.92 | 0.431 | False |
| 2026-12-27 20:22 | 5000 | -8.16 | 0.714 | -5.93 | 0.431 | False |
| 2026-12-28 04:53 | 5000 | -8.28 | 0.711 | -5.21 | 0.465 | False |
| 2026-12-28 18:34 | 5000 | -7.76 | 0.733 | -4.13 | 0.569 | False |
| 2026-12-29 02:46 | 5000 | -7.74 | 0.733 | -4.13 | 0.569 | False |
| 2026-12-29 12:00 | 5000 | -7.52 | 0.74 | -4.16 | 0.569 | False |
| 2026-12-29 19:51 | 5000 | -7.52 | 0.74 | -4.16 | 0.569 | False |
| 2026-12-30 01:12 | 5000 | -7.59 | 0.738 | -3.07 | 0.686 | False |
| 2026-12-30 11:34 | 5000 | -7.46 | 0.741 | -5.68 | 0.423 | False |
