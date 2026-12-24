# Finetune report -- ETHUSDT 15m

_Last run (UTC): 2026-12-24 21:01_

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

- Current-params net profit (full sample): **-4.04%**, PF 0.856, 87 trades, max DD -888.13
- Optimizer out-of-sample: net **-1.2%**, PF 0.874, 28 trades
- Decision: **kept current params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-22 01:58 | 5000 | -3.84 | 0.856 | 1.5 | 1.192 | True |
| 2026-12-22 10:59 | 5000 | -4.69 | 0.83 | 0.63 | 1.072 | True |
| 2026-12-22 18:46 | 5000 | -5.08 | 0.818 | -0.54 | 0.943 | False |
| 2026-12-23 00:10 | 5000 | -3.94 | 0.856 | 0.35 | 1.038 | True |
| 2026-12-23 11:10 | 5000 | -3.95 | 0.856 | 1.31 | 1.16 | True |
| 2026-12-23 18:41 | 5000 | -4.08 | 0.852 | 0.01 | 1.001 | True |
| 2026-12-23 23:57 | 5000 | -5.25 | 0.816 | -1.25 | 0.882 | False |
| 2026-12-24 05:24 | 5000 | -4.5 | 0.839 | -0.17 | 0.982 | False |
| 2026-12-24 15:26 | 5000 | -4.83 | 0.83 | 0.21 | 1.026 | True |
| 2026-12-24 21:01 | 5000 | -4.04 | 0.856 | -1.2 | 0.874 | False |
