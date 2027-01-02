# Finetune report -- BTCUSDT 15m

_Last run (UTC): 2027-01-02 04:56_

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

- Current-params net profit (full sample): **-5.53%**, PF 0.811, 80 trades, max DD -1345.35
- Optimizer out-of-sample: net **-1.04%**, PF 0.857, 24 trades
- Decision: **kept current params**

![equity curve](equity_curve.png)

## Recent runs

| time (UTC) | data bars | live net% | live PF | OOS net% | OOS PF | accepted |
|---|---|---|---|---|---|---|
| 2026-12-30 01:12 | 5000 | -7.59 | 0.738 | -3.07 | 0.686 | False |
| 2026-12-30 11:34 | 5000 | -7.46 | 0.741 | -5.68 | 0.423 | False |
| 2026-12-30 19:03 | 5000 | -6.97 | 0.755 | -5.4 | 0.436 | False |
| 2026-12-31 00:53 | 5000 | -6.93 | 0.757 | -4.72 | 0.472 | False |
| 2026-12-31 11:56 | 5000 | -5.45 | 0.806 | -3.03 | 0.636 | False |
| 2026-12-31 19:36 | 5000 | -5.42 | 0.808 | -2.53 | 0.679 | False |
| 2027-01-01 01:12 | 5000 | -4.5 | 0.837 | -1.77 | 0.756 | False |
| 2027-01-01 12:11 | 5000 | -5.25 | 0.815 | -2.4 | 0.695 | False |
| 2027-01-01 21:58 | 5000 | -6.28 | 0.786 | -2.64 | 0.675 | False |
| 2027-01-02 04:56 | 5000 | -5.53 | 0.811 | -1.04 | 0.857 | False |
