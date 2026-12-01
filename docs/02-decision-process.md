# 2. Decision process during the simulation

## 2.1 ESG effect × price effect

The client's instruction (Research p.2): news that lifts a price without helping ESG is no reason to increase the allocation, and news that damages ESG should reduce exposure. We turned that into a decision table:

| ESG effect of the news | Price effect | Action | Typical size | Example |
|---|---|---|---|---|
| Strong positive | Up | Buy | $0.5m–$1.0m | UK commits £1.7bn to Sizewell C → bought $0.9m EDF |
| Mild positive | Up or flat | Buy small | $0.3m–$0.5m | Tesla drops Bitcoin → bought $0.3m TSLA (kept small: governance risk) |
| None (price only) | Up | Hold, don't add | – | Nord Stream 2 completed; record oil profits; BAE contract |
| None (price only) | Down | Hold, unless near the loss limit | – | Siemens profit warning → cut $0.7m to stay far from $500k |
| Negative | Down | Sell ¼ to ½, or all if severe | – | Climate-deceit hearing → sold $1.0m Exxon; EDF price cap → sold all |

## 2.2 Linked assets (hedging)

Expected relationships from the research and market logic. These are **not** measured statistical correlations.

**Move together**

| Assets | Shared driver |
|---|---|
| Exxon, BP, Shell | Oil price |
| Shell, Gazprom | European gas price (same Nat Gas sub-sector) |
| BP, Gazprom | Russia exposure (BP's ~20% Rosneft stake) |
| Nvidia, Amazon, Tesla | Interest rates, growth sentiment |
| Tesla, lithium, VW | EV and battery demand |
| Lockheed, BAE | Defence spending |
| Siemens, EDF | Low-carbon power policy (same sub-sector) |

**Move against each other**

| Assets | Why |
|---|---|
| Shell vs VW | Higher energy prices help Shell, raise VW's costs |
| Nvidia vs VW | Chip shortage: chipmaker gains, carmaker loses |
| Gazprom vs Lockheed, BAE | Russia conflict lifts defence, hurts Gazprom |
| EDF vs Gazprom | Nuclear problems raise gas demand |
| Exxon vs Tesla | Green policy helps EVs, pressures oil |

**How we used it**

- Treated Nvidia + Amazon + Tesla as one interest-rate bet.
- Held Shell and VW together as a natural hedge on energy prices.
- Kept BP at 0% because it shares Gazprom's Russia risk.

Hedged trades in practice:

| Headline | Sold | Bought |
|---|---|---|
| Chip shortage deepens | VW, Tesla | Exxon (supply-chain inflation) |
| Faults at EDF reactors | EDF | Shell (gas replaces nuclear), Lockheed |
| Russia invades Ukraine | BP, VW | Held defence and Shell; trimmed Shell later at the cap |

An interactive version of this map was built during the event (asset relationship map with 13 nodes and 30 links).

## 2.3 Trade size

Every trade was decided in dollars first:

```
Shares to trade = dollar amount ÷ current price
```

Each trade had to keep:

1. the sub-sector under $4.5m,
2. each position small enough that the $500k loss limit needs a large fall (cut at about −$350k net P&L),
3. at least 90% invested at each quarter start (we targeted ~95%).

**Worked examples**

| Trade | Calculation | Check |
|---|---|---|
| Buy EDF after Sizewell C | $900,000 ÷ $10.49 ≈ 85,800 shares | EDF went from 171,500 to 257,300 shares (confirmed) |
| Sell Shell after the invasion | 95,114 sh × $53.65 ≈ $5.10m, over the $5m cap → sell 26,000 sh ≈ $1.4m | 69,114 × $53.65 ≈ $3.71m; Shell then 69,114 shares (confirmed) |
| Trim Nvidia when Tech broke the cap | 17,483 sh × $219.92 = $3.84m; + Amazon $1.97m = $5.81m > $5m → sell ≈ 6,350 sh (≈ $1.4m) | Nvidia then 11,130 shares (confirmed) |
