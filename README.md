# Sales Analysis

Retail sales analysis on a public store dataset (orders from 2015–2018, US): cleaning, exploratory analysis, an interactive dashboard and a first predictive model.

## Notebooks
| # | Notebook | What it does |
|---|---|---|
| 1 | `notebooks/01_eda.ipynb` | Data structure and quality, distributions, sales by category / segment / region, time series and seasonality, top states, customers and products, outliers (IQR) |
| 2 | `notebooks/02_clean_preprocess.ipynb` | Missing values, duplicates, date features, encoding, normalisation |
| 3 | `notebooks/03_dashboard.ipynb` | KPI summary and interactive Plotly charts: monthly trend, category by year, seasonality, region, segment and state, with an insights summary |
| 4 | `notebooks/04_sales_model.ipynb` | Linear Regression to predict order sales, train vs test RMSE and feature importance |

## Model result
| | RMSE | R² |
|---|---|---|
| Train | 522.8 | 0.214 |
| Test | 698.5 | 0.146 |
| Baseline (always predict the mean) | 756.3 | — |

The linear model beats the baseline but explains little of the variance: order value depends mostly on the product, which the available features capture only partly. Next steps are product-level features and tree-based models.

## Tools
Python · pandas · NumPy · scikit-learn · Plotly · matplotlib / seaborn

## Run it
```bash
pip install pandas numpy scikit-learn plotly matplotlib seaborn jupyter
jupyter notebook notebooks/
```
The data is in `data/Sales EDA.csv`.
