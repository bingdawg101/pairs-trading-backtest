# Statistical Arbitrage: Cointegration Strategy on US Equities

## 📉 Project Overview
This project implements a mean-reversion trading strategy based on **cointegration** rather than simple correlation. The hypothesis is that while stock prices are non-stationary (random walks), a linear combination of certain assets can form a stationary series that reverts to a mean.

This model identifies such a relationship between **Bank of America (BAC)** and **Apple (AAPL)** using historical data from 2020-2025.

## 🧠 The Methodology
1.  **Data Ingestion:** Sourced 5 years of daily adjusted close prices using the `yfinance` API.
2.  **Cointegration Test:** Applied the **Augmented Dickey-Fuller (ADF)** test to price ratios across Tech and Energy sectors.
    * *Result:* BAC/AAPL pair rejected the null hypothesis (p-value: 0.0013), confirming a statistically significant mean-reverting relationship.
3.  **Signal Generation:** Calculated the **Z-Score** of the spread relative to a rolling moving average.
    * **Short Signal:** Z-Score > Threshold (Spread is too wide).
    * **Long Signal:** Z-Score < -Threshold (Spread is too narrow).
    * **Exit:** Z-Score returns to 0 (Mean reversion achieved).
4.  **Parameter Optimization:** Performed a grid search to maximize Total Return, testing window sizes (10-60 days) and entry thresholds (1.5 - 3.0 $\sigma$).

## 📊 Backtest Results
The strategy was vectorized and backtested over the out-of-sample period.

* **Optimal Settings:** 55-Day Moving Average | 2.0 Standard Deviation Entry
* **Total Return:** 84.03%
* **Sharpe Ratio:** 0.58
* **Max Drawdown:** -34.11%

*(Note: While profitable, the volatility and Sharpe ratio < 1.0 suggest this specific pair is sensitive to regime changes. See "Future Improvements" for risk mitigation strategies.)*

## 🛠️ Technology Stack
* **Python 3.10+**
* **Pandas & NumPy:** Vectorized data manipulation.
* **Statsmodels:** ADF statistical testing.
* **Matplotlib:** Visualization of equity curves and spread deviations.

## 🚀 Future Improvements
To improve the Sharpe ratio and reduce the 34% drawdown, future iterations will focus on:
* **Diversification:** Constructing a basket of cointegrated pairs to hedge idiosyncratic risk.
* **Kalman Filters:** Implementing dynamic hedge ratios instead of static rolling windows.
* **Stop-Loss Mechanisms:** Adding volatility-based exits to prevent deep drawdowns during structural market breaks.

## 💻 How to Run
1.  Install dependencies: `pip install yfinance pandas numpy matplotlib statsmodels`
2.  Run the notebook: `jupyter notebook strategy.ipynb`