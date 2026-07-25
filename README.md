# Interest Rates and Cross-Asset Market Analysis

## Exploring monetary policy, equity indexes, commodities, and market prediction

This repository studies how the federal funds rate relates to major financial markets. The analysis combines long-run market data, visual comparisons, ordinary least squares regression, and a simple next-day equity-index prediction model.

## Research questions

- How have major equity indexes behaved across different interest-rate environments?
- What relationships appear between the federal funds rate and stocks, oil, gold, commodities, and the U.S. dollar?
- Does a simple linear model identify a meaningful relationship between rates and market levels?
- How effective is the current S&P 500 level as a baseline predictor of the next trading day?

## Data

The notebooks use:

- Federal funds rate data from `FEDFUNDS.csv`
- S&P 500 (`^GSPC`)
- Nasdaq Composite (`^IXIC`)
- Dow Jones Industrial Average (`^DJI`)
- WTI crude-oil futures (`CL=F`)
- U.S. Dollar Index futures (`DX=F`)
- Gold futures (`GC=F`)
- A broad commodity-futures series

Most of the cross-asset analysis covers 2000–2023, while the S&P 500 prediction exercise uses 2010–2023 data. Market prices are downloaded with `yfinance`.

## Analysis

### Interest rates and equity markets

The main notebook compares the federal funds rate with the S&P 500, Nasdaq, and Dow Jones. It aligns monthly rate observations with market data, visualizes their paths, and estimates a simple OLS relationship between the federal funds rate and the Dow.

The reported Dow regression has very low explanatory power (`R² ≈ 0.002`) and an insignificant federal-funds-rate coefficient. This is an important result: the level of a broad equity index cannot be explained adequately by a one-variable contemporaneous regression on the policy rate.

### Interest rates and cross-asset prices

A second notebook extends the visual analysis to:

- crude-oil prices and returns;
- the U.S. dollar;
- gold prices and returns;
- a broad commodity index.

This creates a cross-asset view of how different markets evolved alongside monetary policy.

### S&P 500 prediction baseline

The third notebook fits a linear-regression model that uses the current S&P 500 close to predict the next day’s close. The notebook reports:

- Train MAE: approximately `18.63`
- Test MAE: approximately `18.99`
- Train MSE: approximately `888.41`
- Test MSE: approximately `1085.22`

This serves as a simple baseline rather than a complete trading or forecasting model.

## Repository contents

- [`THESIS DATA.ipynb`](./THESIS%20DATA.ipynb) — federal funds rate and major equity-index analysis
- [`Untitled.ipynb`](./Untitled.ipynb) — cross-asset analysis covering oil, the dollar, gold, and commodities
- [`Untitled1.ipynb`](./Untitled1.ipynb) — next-day S&P 500 linear-regression baseline

## Running the notebooks

Install the required Python packages:

```bash
pip install pandas numpy matplotlib statsmodels scikit-learn yfinance
```

Place `FEDFUNDS.csv` in the working directory, then open the notebooks in Jupyter and run the cells in order.

> The federal funds rate CSV referenced by the notebooks is not included in this repository.

## Skills demonstrated

`Python` · `Market data` · `Monetary policy` · `Cross-asset analysis` · `OLS regression` · `Forecast evaluation`

## Limitations and next steps

The analysis compares non-stationary market levels and uses contemporaneous relationships, so the regressions should not be interpreted causally. Stronger extensions would use returns or differences, align data frequencies carefully, test stationarity, introduce lagged rate changes, control for inflation and growth, apply time-series cross-validation, and compare results across monetary-policy regimes.

