# Walmart Weekly Sales: Demand Forecasting and Inventory Planning

Group project for **RM402E Statistics & Data Analysis** (Rennes School of Business).

## Research question

How can historical sales patterns, holiday periods and economic factors help Walmart improve its demand forecasting and inventory planning?

## Data

Public dataset from the Kaggle competition [Walmart Recruiting – Store Sales Forecasting](https://www.kaggle.com/c/walmart-recruiting-store-sales-forecasting). We use three files:

| File | Content |
|---|---|
| `train.csv` | Weekly sales per store and department (421,570 rows, Feb 2010 – Oct 2012) |
| `stores.csv` | Store type (A/B/C) and size for 45 stores |
| `features.csv` | Temperature, fuel price, CPI, unemployment, holiday flag, promotional markdowns |

The `test.csv` file is not used because it has no sales values. The data is **not stored in this repository**; see "How to reproduce" below.

## Method

1. **Data integration and cleaning**: merged the three files, checked duplicates (none), dropped the five MarkDown columns (64–74% missing), removed 1,285 negative sales rows (final dataset: 420,285 rows).
2. **Descriptive statistics and distribution**: sales are strongly right-skewed (mean about $16,030 vs median about $7,659). Shapiro-Wilk tests reject normality.
3. **Hypothesis testing**: Mann-Whitney U tests, because the data is not normal.
4. **Correlation analysis**: Spearman (main) and Pearson, at department level and at store level.
5. **Linear regression**: simple and multiple regression, at department level and store level, with an 80/20 train/test split.
6. **Time series analysis**: trend and seasonality of total weekly sales.

## Key findings

- **Holiday weeks** have significantly higher sales than non-holiday weeks (Mann-Whitney p = 0.00018), about 7% higher on average ($17,093 vs $15,950).
- **Store type matters more**: Type A stores average $20,145 per department-week vs $12,288 for Type B (p < 0.001).
- **Store size is the strongest driver.** The correlation with average sales is weak at department level (Spearman ρ = 0.29) but strong at store level (ρ = 0.82). CPI and unemployment show negligible correlations.
- **Regression**: department-level models explain only about 6% of the variance (R² = 0.061). At store level, R² reaches 0.667 (0.662 on the test set), with a mean absolute error of about 24% of average weekly store sales. Store size and holiday weeks are the main predictors.
- **Seasonality**: total weekly sales are stable at around $40–50 million, with a clear peak before Christmas (maximum of about $80.9 million in the week of 2010-12-24) and a drop in January. This supports building stock before peak periods and reducing it afterwards.

## Repository structure

```
.
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── raw/          # put train.csv, stores.csv, features.csv here (not committed)
│   └── processed/
├── notebooks/
│   └── walmart_sales_analysis.ipynb
└── outputs/
```

## How to reproduce

1. Clone the repository and create an environment (Python 3.10+ recommended):
   ```bash
   git clone <https://github.com/saivuttunoori/WALMART-WEEKLY-SALES>
   cd walmart-sales-demand-forecasting
   python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```
2. Download `train.csv`, `stores.csv` and `features.csv` from the Kaggle page above (a free Kaggle account is needed) and place them in `data/raw/`.
3. Run the notebook:
   ```bash
   jupyter notebook notebooks/walmart_sales_analysis.ipynb
   ```
   You can also upload the notebook and the three CSV files to Google Colab and run it there.

Random samples use `random_state=42`, so results are reproducible.

## Limitations

- The dataset covers fewer than three years (Feb 2010 – Oct 2012), so long-term trends and yearly seasonality can't be assessed reliably. 2012 ends before Thanksgiving and Christmas.
- The same 45 stores and departments appear every week, so observations are not independent. With 400,000+ rows, small effects become statistically significant.
- Regression residuals are not normal and appear autocorrelated. The random train/test split mixes the same stores and periods in both sets, so test performance overstates accuracy on future weeks or new stores.
- Promotions (MarkDowns) and department effects are not modelled. Results show associations, not causation.

## Authors

Karolina Allegra Ramirez Hernandez, Carol Andrea Liendo Casapino, Audrick Marchand, Froylán Ramos Tamez, Aravind Sai Vuttunoori.

## Data licence

The data belongs to Kaggle / Walmart and is subject to the competition rules. Please download it directly from Kaggle.
