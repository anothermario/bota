# Finetune report -- BTCUSDT 15m

_Last run (UTC): 2026-12-15 18:25_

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

- Current-params net profit (full sample): **-10.05%**, PF 0.638, 77 trades, max DD -1155.38
- Optimizer out-of-sample: net **-0.24%**, PF 0.968, 22 trades
- Decision: **kept current params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-09 09:47 | 5000 | -9.67 | 0.658 | -7.21 | 0.355 | False |
| 2026-12-10 02:26 | 5000 | -9.41 | 0.665 | -4.49 | 0.538 | False |
| 2026-12-10 19:14 | 5000 | -8.96 | 0.68 | -3.27 | 0.635 | False |
| 2026-12-11 09:58 | 5000 | -9.16 | 0.675 | -2.69 | 0.683 | False |
| 2026-12-12 05:09 | 5000 | -8.26 | 0.7 | -2.06 | 0.739 | False |
| 2026-12-12 23:42 | 5000 | -9.01 | 0.668 | -4.24 | 0.622 | False |
| 2026-12-13 11:47 | 5000 | -10.65 | 0.608 | -4.04 | 0.637 | False |
| 2026-12-14 03:18 | 5000 | -11.29 | 0.594 | -2.5 | 0.741 | False |
| 2026-12-14 20:26 | 5000 | -11.2 | 0.596 | -1.86 | 0.795 | False |
| 2026-12-15 18:25 | 5000 | -10.05 | 0.638 | -0.24 | 0.968 | False |
