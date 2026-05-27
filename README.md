# Bitcoin Price Prediction

Time series analysis and machine learning project for forecasting Bitcoin (BTC) closing prices using market data and technical indicators. Compares classical ML regressors against a deep learning LSTM model.

## Overview

The notebook [bitcoin_price_prediction_group_project.ipynb](bitcoin_price_prediction_group_project.ipynb) walks through the full pipeline:

1. **Data loading** — reads `Group 3 Dataset.xlsx` containing BTC, NASDAQ, and Gold market data.
2. **Feature engineering** — adds technical indicators on top of the raw price/volume features:
   - Simple Moving Averages (SMA-7, SMA-30)
   - Exponential Moving Averages (EMA-7, EMA-30)
   - Bollinger Bands (Mid, Upper, Lower)
   - Relative Strength Index (RSI-14)
3. **Preprocessing** — standard scaling and PCA for dimensionality reduction (3 components, ~90% variance).
4. **Modeling** — four models trained with an 80/20 chronological train-test split:
   - Linear Regression + PCA
   - Random Forest Regressor + PCA (tuned via GridSearchCV)
   - Support Vector Regression (RBF kernel, tuned via GridSearchCV)
   - LSTM with dropout (sequence length = 30, early stopping)
5. **Evaluation** — RMSE, MAE, MAPE, Directional Accuracy, and R-squared on train and test sets, with actual-vs-predicted plots.

## Dataset

Expected file: `Group 3 Dataset.xlsx` in the project root.

Required columns include:
- `Date`
- `BTC Close`, ` BTC Volume`
- `NASDAQ Close`, `NASDAQ Volume`
- `Gold Close`

The dataset is **not** included in this repository.

## Requirements

- Python 3.9+
- Jupyter

Python packages:

```
pandas
numpy
matplotlib
seaborn
mplfinance
openpyxl
scikit-learn
tensorflow
```

Install with:

```bash
pip install pandas numpy matplotlib seaborn mplfinance openpyxl scikit-learn tensorflow
```

## Usage

1. Place `Group 3 Dataset.xlsx` in the project root.
2. Launch Jupyter and open the notebook:

   ```bash
   jupyter notebook bitcoin_price_prediction_group_project.ipynb
   ```

3. Run the cells top to bottom.

## Evaluation Metrics

| Metric | Meaning |
| --- | --- |
| RMSE | Root mean squared error — average magnitude of prediction error |
| MAE | Mean absolute error — average absolute error |
| MAPE | Mean absolute percentage error — error as a percentage |
| Directional Accuracy | How often the model predicts the correct direction of price movement |
| R-squared | Proportion of variance in BTC Close explained by the model |

## Project Structure

```
.
├── bitcoin_price_prediction_group_project.ipynb   # Main analysis notebook
├── data/
│   └── Group 3 Dataset.xlsx                       # Input data (not committed)
└── README.md
```

## Authors

Group 3 — completed 23-11-2024:

- Vivin
- Kishen
- Clara
- Crystal
- Jagan
