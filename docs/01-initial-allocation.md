# 1. Initial portfolio allocation

## 1.1 The benchmark

The benchmark is an equal-weight portfolio of all 13 assets (Research p.2; Portfolio Builder sheet).

```
Benchmark per asset = $20,000,000 ÷ 13 = $1,538,462  →  7.69% of the portfolio
```

| Ticker | Name | Sub-sector | Start price | Benchmark contracts ($1,538,462 ÷ price) |
|---|---|---|---|---|
| BP | BP | Crude Oil | $25 | 61,538 |
| XOM | Exxon | Crude Oil | $59 | 26,076 |
| RDS | Shell | Nat Gas | $37 | 41,580 |
| GAZP | Gazprom | Nat Gas | $236 | 6,519 |
| SIE | Siemens | Wind & Nuclear | $26 | 59,172 |
| EDF | EDF | Wind & Nuclear | $11 | 139,860 |
| VW | Volkswagen | Auto Producer | $30.30 | 50,774 |
| TSLA | Tesla | Auto Producer | $673 | 2,286 |
| LMT | Lockheed Martin | Defense | $376 | 4,092 |
| BAE | BAE Systems | Defense | $500.30 | 3,075 |
| AMZN | Amazon | Technology | $3,324.20 | 463 |
| NVDA | Nvidia | Technology | $143 | 10,758 |
| LTH | Lithium | Commodity | $90,000 | 17 |

Benchmark by sector: Energy 46%, Automotive 15%, Defense 15%, Technology 15%, Commodity 8%.

## 1.2 Step 1: ESG categorisation from the research pack

| Group | Asset | What the research said |
|---|---|---|
| **ESG positive** | Nvidia | Met all previously set ESG goals; 100% RMAP-compliant facilities (Research p.7) |
| | EDF | £1.3bn more UK nuclear investment 2024–26; Sizewell C announcement due in Q1 (p.5) |
| | Siemens | Wind demand has soared; supply-chain disruption raising raw-material costs (p.5) |
| | Shell | Energy transition plan coming, expected to join Scottish Carbon Capture Project, UK EV support (p.4) |
| **Mixed** | Amazon | Largest corporate buyer of renewables, $2bn Climate Pledge Fund; EU and US labour investigations (p.7) |
| | Tesla | EV leader, near a deal reducing China reliance; governance concerns about the CEO (p.6) |
| | Exxon | Expected to join the carbon capture project (p.4) |
| | Volkswagen | Q1 earnings; chip-shortage risk (p.6) |
| | Lockheed Martin | "Go Green Goals": Scope 1 and 2 emissions down 36% (p.6) |
| | BAE Systems | Sustainability agenda covers 13 of 17 UN SDGs; net zero by 2030 (p.6) |
| | Lithium | EV demand, but mining, social and recycling (<5%) ESG risks (p.8) |
| **ESG negative** | BP | Clash with climate activists (p.4) |
| | Gazprom | No sustainability pressure; Nord Stream 2 dependence concerns (p.5) |

## 1.3 Step 2: Constraints that set the percentages

The mandate (Research p.3) gave four rules. We converted each into a portfolio limit:

| Rule | Calculation | Our limit |
|---|---|---|
| Max $5m per sub-sector | $5m ÷ $20m = 25% | **$4.5m (22.5%)**, keeping a $0.5m buffer for price rises |
| Max $500k loss per position | Loss buffer = $500k ÷ position size | **Max ~$3m (15%) per company**, so a ≥16.7% fall is needed to hit the limit |
| ≥ 90% invested at quarter start | – | **94.5% invested, 5.5% cash** |
| No short positions | – | Long only; 0% is the minimum weight |

Why a ~17% loss buffer: a large company typically has ~30% annual volatility. Over one quarter that is about 30% ÷ √4 = 15%. A $3m position needs a 16.7% fall to lose $500k, which is just above one normal quarterly move. See [risk calculations](07-risk-calculations.md).

## 1.4 Step 3: Splitting each sub-sector budget by ESG strength

| Sub-sector | Budget | Split | Reason |
|---|---|---|---|
| Wind & Nuclear | $4.5m (22.5%) | EDF $2.5m (12.5%) + Siemens $2.0m (10%) | EDF bigger: Sizewell C catalyst; Siemens: cost pressure |
| Technology | $4.5m (22.5%) | Nvidia $2.5m (12.5%) + Amazon $2.0m (10%) | Nvidia bigger: met all ESG goals; Amazon: labour probes |
| Nat Gas | $3.0m (15%) | Shell $3.0m (15%) + Gazprom $0 | Shell at single-company maximum; Gazprom ESG negative |
| Auto | $2.8m (14%) | Tesla $2.0m (10%) + VW $0.8m (4%) | VW cut for chip-shortage risk before Q1 earnings |
| Commodity | $1.5m (7.5%) | Lithium $1.5m | Near the 7.7% benchmark: demand vs mining risks |
| Crude Oil | $1.0m (5%) | Exxon $1.0m + BP $0 | Exxon improving but still oil; BP ESG negative |
| Defense | $1.6m (8%) | Lockheed $0.8m (4%) + BAE $0.8m (4%) | Mixed ESG, kept small |
| Cash | $1.1m (5.5%) | – | Keeps us at 94.5% invested |

```
Invested = 3.0 + 2.5 + 2.5 + 2.0 + 2.0 + 2.0 + 1.5 + 1.0 + 0.8 + 0.8 + 0.8 = $18.9m
Cash     = $20.0m − $18.9m = $1.1m
```

## 1.5 Starting positions (planned)

Shares = dollar amount ÷ start price.

| Asset | Amount | Weight | vs benchmark (7.69%) | Shares |
|---|---|---|---|---|
| Shell | $3.0m | 15.0% | +7.3 pts | 3,000,000 ÷ 37 = 81,081 |
| Nvidia | $2.5m | 12.5% | +4.8 pts | 2,500,000 ÷ 143 = 17,483 |
| EDF | $2.5m | 12.5% | +4.8 pts | 2,500,000 ÷ 11 = 227,273 |
| Siemens | $2.0m | 10.0% | +2.3 pts | 2,000,000 ÷ 26 = 76,923 |
| Amazon | $2.0m | 10.0% | +2.3 pts | 2,000,000 ÷ 3,324.2 = 602 |
| Tesla | $2.0m | 10.0% | +2.3 pts | 2,000,000 ÷ 673 = 2,972 |
| Lithium | $1.5m | 7.5% | −0.2 pts | 1,500,000 ÷ 90,000 = 16.7 → 17 contracts |
| Exxon | $1.0m | 5.0% | −2.7 pts | 1,000,000 ÷ 59 = 16,949 |
| Volkswagen | $0.8m | 4.0% | −3.7 pts | 800,000 ÷ 30.3 = 26,403 |
| Lockheed | $0.8m | 4.0% | −3.7 pts | 800,000 ÷ 376 = 2,128 |
| BAE | $0.8m | 4.0% | −3.7 pts | 800,000 ÷ 500.3 = 1,599 |
| BP | $0 | 0% | −7.7 pts | 0 |
| Gazprom | $0 | 0% | −7.7 pts | 0 |

The platform's "Open Contracts Over Time" chart is consistent with these starting positions (for example EDF ≈ 227k, Shell ≈ 81k, Siemens ≈ 77k).

Sector view vs benchmark: Energy 42.5% (benchmark 46%), Technology 22.5% (15%), Automotive 14% (15%), Defense 8% (15%), Commodity 7.5% (8%), Cash 5.5% (0%).

## 1.6 How the plan evolved before trading

1. **First team draft** had Wind & Nuclear and Technology at exactly $5.0m (no buffer), lithium at 10% and BP at 3%. We cut both sectors to $4.5m, cut lithium below 10% because of its ESG risks (p.8), and removed BP (p.4).
2. **Supply-chain review** (research flagged chip shortages and raw-material costs): VW $1.4m → $0.8m, Siemens $2.3m → $2.0m, EDF $2.2m → $2.5m, Shell $2.5m → $3.0m.

These weights are judgement-based tilts within our constraints, not the output of an optimisation model.
