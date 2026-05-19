# Is the S&P "500" Actually Optimal?

An empirical study comparing portfolios of the top-N S&P 500 stocks (by market cap) across all values of N from 1 to 500, using historical data from 1996 to 2019.

---

## Research Question

The S&P 500 holds 500 stocks. But is 500 the right number?  
Would a concentrated portfolio of the top 10, 50, or 100 stocks have performed better — or worse?

This project evaluates portfolios for N ∈ {1, 3, 5, 10, 15, 20, 25, 30, 50, 75, 100, 150, 200, 300, 400, 500} across three dimensions: **total return**, **risk-adjusted return (Sharpe)**, and **maximum drawdown**.

---

## Methodology

### Portfolio Construction
- **Universe:** S&P 500 historical constituents (point-in-time, 1996–2019)
- **Selection:** Top-N stocks by market cap at each annual rebalancing date
- **Weighting:** Cap-weighted (proportional to market cap)
- **Rebalancing:** Annual, on the first trading day of each year

### Return Scenarios
| Scenario | Description |
|----------|-------------|
| Gross return | No costs applied |
| After-tax return | 23.8% capital gains tax (LTCG 20% + NIIT 3.8%), 0.3% round-trip transaction cost, 23.8% dividend tax |

### Metrics
| Metric | Definition |
|--------|------------|
| CAGR | Compound Annual Growth Rate |
| Sharpe Ratio | Excess return / volatility (risk-free = 3%) |
| Max Drawdown | Peak-to-trough maximum loss |

---

## Key Results

Starting with **$100,000** invested in **1996**, held through **2019**:

| N | CAGR | Sharpe | Max Drawdown | Final Value (Gross) |
|---|------|--------|--------------|---------------------|
| 1 | −10.53% | −0.03 | −98.71% | $7,736 |
| 10 | 6.21% | 0.28 | −64.18% | $400,065 |
| 50 | 7.42% | 0.35 | −44.79% | $518,411 |
| 100 | 8.13% | 0.39 | −41.38% | $603,517 |
| **300** | **8.81%** | **0.44** | **−39.94%** | **$697,609** |
| 500 | 8.79% | 0.43 | −39.96% | $693,671 |

**N=300 outperforms N=500 on all three metrics** over this period.

After applying 23.8% tax + 0.3% transaction cost, N=300 returns **$323,984** vs N=500's **$322,214** — tax drag absorbs roughly **53% of gross returns**.

---

## Findings

1. **Concentration is catastrophic at small N** — N=1 produces near-total loss; the largest performance gains occur between N=1 and N=50.
2. **Diminishing returns past N=50** — CAGR and Sharpe improvements flatten significantly after 50 holdings.
3. **N=300 is the empirical sweet spot** — marginally outperforms N=500 across all metrics for 1996–2019.
4. **Tax drag is severe for high-income investors** — roughly half of gross returns are lost to taxes and transaction costs under the 23.8% scenario.

---

## Limitations

- Constituent data ends at 2019 (excludes COVID crash, 2022 rate-hike bear market)
- Market cap estimated using **current** shares outstanding — ignores buybacks and equity issuances
- ~400 delisted tickers have no price data on Yahoo Finance (partial survivorship bias)
- Dividend yield approximated at a flat 1.8% annually

---

## Data Sources

| Data | Source |
|------|--------|
| S&P 500 historical constituents | [fja05680/sp500](https://github.com/fja05680/sp500) |
| Historical prices (adjusted close) | `yfinance` |
| Shares outstanding | `yfinance` (current) |

---

## Project Structure

```
.
├── data/
│   ├── raw/
│   │   ├── constituents.csv        # S&P 500 historical constituent list
│   │   ├── prices.parquet          # Adjusted close prices (1996–2019)
│   │   └── market_cap.parquet      # Estimated market cap (price × shares)
│   └── processed/
│       ├── portfolio_comparison_metrics.png
│       └── after_tax_comparison.png
├── data_collection.ipynb           # Data ingestion pipeline
├── portfolio_construction.ipynb    # Portfolio simulation & analysis
└── README.md
```

---

## Setup

```bash
pip install yfinance pandas pyarrow matplotlib tqdm
```

1. Download `S&P 500 Historical Components & Changes.csv` from [fja05680/sp500](https://github.com/fja05680/sp500) and save as `data/raw/constituents.csv`
2. Run `data_collection.ipynb` (price download takes ~30 min on first run)
3. Run `portfolio_construction.ipynb`

---

## Author

Johnathan Park · [GitHub](https://github.com/aoispace320)
