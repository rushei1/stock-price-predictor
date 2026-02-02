# Stock Price Predictor

Predict stock prices using ML fundamentals. Fetches up-to-date data from Yahoo Finance and trains a Ridge regression model to forecast next-day closing prices.

---

## Problem Statement

Stock prices are volatile and influenced by many factors. This project addresses the challenge of **predicting the next-day closing price** of a stock using historical price and volume data. By engineering features from past behavior (moving averages, lagged prices, volume changes) and training a regression model, we demonstrate core ML concepts: data preparation, feature engineering, model training, and evaluation.

---

## Tech Stack

| Technology | Purpose |
|------------|---------|
| **Pandas** | Data loading, rolling windows, indexing, DataFrame operations |
| **NumPy** | Numerical computations, array operations |
| **scikit-learn** | Ridge regression, train/test split, metrics (MAE, RMSE) |
| **matplotlib** | Price charts, actual vs predicted visualizations |
| **yfinance** | Stock data from Yahoo Finance (no API key required) |
| **Jupyter** | Interactive notebook environment |

---

## Features

- **Live data** – Fetches the last 2 years of stock data; re-run for up-to-date results
- **Configurable ticker** – Change `TICKER` in the notebook to analyze any symbol (AAPL, MSFT, GOOGL, etc.)
- **Feature engineering** – 5-day and 20-day moving averages, 1-day and 5-day lagged prices, volume change
- **Time-based split** – 80% train / 20% test to preserve temporal order
- **Evaluation metrics** – MAE and RMSE on the test set
- **Visualizations** – Historical price chart and actual vs predicted comparison

---

## How to Run

### Prerequisites

- Python 3.9+

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Notebook

```bash
jupyter notebook notebooks/stock_price_predictor.ipynb
```

Or open `notebooks/stock_price_predictor.ipynb` in VS Code / Cursor and run all cells.

### Change the Stock

Edit the first code cell in the notebook:

```python
TICKER = "MSFT"  # or GOOGL, AMZN, TSLA, etc.
```

---

## Screenshots

### Price Chart

![Stock price over time](screenshots/price-chart.png)

*Historical close price for the selected ticker.*

### Actual vs Predicted

![Actual vs predicted](screenshots/actual-vs-predicted.png)

*Comparison of actual and predicted prices on the test set.*

> **Note:** Run the notebook to generate these screenshots automatically in the `screenshots/` folder.

---

## Project Structure

```
stock-price-predictor/
├── notebooks/
│   └── stock_price_predictor.ipynb   # Main prediction notebook
├── screenshots/                       # Plot screenshots for README
├── requirements.txt                   # Python dependencies
└── README.md                          # This file
```

---

## Dependencies

See [requirements.txt](requirements.txt):

```
pandas>=2.0.0
numpy>=1.24.0
scikit-learn>=1.3.0
matplotlib>=3.7.0
yfinance>=0.2.28
jupyter>=1.0.0
```

> This is a Python project. For Node.js projects, use `package.json` instead.

---

## Meaningful Commit Messages

Suggested commit messages for this project:

| Commit | Message |
|--------|---------|
| Initial setup | `feat: add project structure with requirements and notebook` |
| Add notebook | `feat: implement stock price prediction notebook` |
| Update docs | `docs: add README with problem statement and usage` |
| Fix data | `fix: flatten yfinance MultiIndex columns` |
| Improve model | `refactor: switch to Ridge regression for regularization` |
| Add features | `feat: add volume change as ML feature` |
