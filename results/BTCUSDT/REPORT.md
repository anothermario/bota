# Finetune report -- BTCUSDT 15m

_Last run (UTC): 2026-12-28 04:53_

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

- Current-params net profit (full sample): **-8.28%**, PF 0.711, 75 trades, max DD -1263.17
- Optimizer out-of-sample: net **-5.21%**, PF 0.465, 24 trades
- Decision: **kept current params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-25 15:29 | 5000 | -6.67 | 0.771 | -3.35 | 0.596 | False |
| 2026-12-25 21:07 | 5000 | -5.97 | 0.791 | -3.15 | 0.633 | False |
| 2026-12-26 04:41 | 5000 | -7.02 | 0.761 | -4.29 | 0.536 | False |
| 2026-12-26 14:41 | 5000 | -6.31 | 0.781 | -5.57 | 0.467 | False |
| 2026-12-26 19:56 | 5000 | -6.31 | 0.781 | -5.57 | 0.467 | False |
| 2026-12-26 23:25 | 5000 | -6.31 | 0.781 | -4.61 | 0.516 | False |
| 2026-12-27 04:27 | 5000 | -6.3 | 0.781 | -4.61 | 0.516 | False |
| 2026-12-27 15:04 | 5000 | -8.15 | 0.714 | -5.92 | 0.431 | False |
| 2026-12-27 20:22 | 5000 | -8.16 | 0.714 | -5.93 | 0.431 | False |
| 2026-12-28 04:53 | 5000 | -8.28 | 0.711 | -5.21 | 0.465 | False |
