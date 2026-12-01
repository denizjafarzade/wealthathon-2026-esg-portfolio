# 7. Risk calculations

## 7.1 Loss buffer (not VaR)

We did **not** compute Value at Risk. We used a simpler loss buffer: the price fall needed before a position loses $500k.

```
Loss buffer = $500,000 ÷ position size
```

| Position | Calculation | Fall needed to lose $500k |
|---|---|---|
| $3.5m | 500k ÷ 3.5m | 14.3% |
| **$3.0m (Shell)** | 500k ÷ 3.0m | **16.7%** |
| $2.5m (Nvidia, EDF) | 500k ÷ 2.5m | 20.0% |
| $2.0m (Siemens, Amazon, Tesla) | 500k ÷ 2.0m | 25.0% |
| $1.0m (Exxon) | 500k ÷ 1.0m | 50.0% |

The buffer is measured from the purchase price. When a position rises, the buffer grows, because it must first give back its gains.

## 7.2 Why stop at ~17% and not ~14%

```
Quarterly volatility ≈ annual volatility ÷ √4
For a large company with ~30% annual volatility: 30% ÷ 2 = 15% per quarter
```

- A 14% buffer ($3.5m) is below one normal quarterly move, so the limit could be hit by ordinary volatility.
- A 16.7% buffer ($3.0m) sits just above it.
- In the simulation, Siemens fell 16% on a single headline, which confirmed that moves of this size happen.
- Concentration also raises portfolio volatility and lowers the Sharpe ratio (part of the BSRM score).
- Shell's ESG catalysts were only expected at the start, so we started at $3.0m and added to $3.5m after the net zero news was confirmed and the position was already in profit.

The 30% volatility figure is a typical value for large-cap stocks, not one measured from simulation data. The 17% threshold is a judgement call.

## 7.3 Sub-sector budget

```
Official cap: $5,000,000 = 25% of $20m
Our budget:   $4,500,000 = 22.5% of $20m  (≈ 11% headroom before the cap)
```

The headroom absorbs price rises. For example, Nvidia rising 53.8% pushed Tech from $4.5m to ≈ $5.8m, which we trimmed immediately.

## 7.4 Stop-loss discipline

- Cut level: −$350k net P&L (70% of the $500k limit).
- Largest net loss on any position: Siemens −$248,342 (late-stage checkpoint).

## 7.5 Invested level

- Rule: ≥ 90% invested at each quarter start.
- Target: ~95%. Average cash over the simulation was 10.5%; final cash 6.7%.
