# DS-3: Data Cleaning

Cleaning of the Kaggle "Cafe Sales - Dirty Data for Cleaning Training" dataset
(10,000 rows, 8 columns). All reasoning is documented in `data_cleaning.ipynb`.

## Summary of decisions
- **Hidden placeholders:** 3,256 "ERROR"/"UNKNOWN" strings converted to NaN.
- **Duplicates:** checked rows and Transaction IDs, none found.
- **Numeric gaps:** recovered with Quantity x Price = Total (held in all 8,544
  complete rows). 26 unrecoverable rows dropped.
- **Item / Payment Method / Location:** explicit "Unknown" category, not mode imputation.
- **Transaction Date:** 460 missing dates kept as NaT (no pattern in the missingness).
- **Outliers:** IQR flagged 268 totals of 25.0, all valid 5 x Salad orders, all kept.
- **Encoding:** one-hot for nominal columns, date split into Month and DayOfWeek.

## Files
- `data_cleaning.ipynb`: full workflow with reasoning
- `data/raw_data.csv`: original data
- `data/clean_data.csv`: cleaned data
- `data/clean_data_encoded.csv`: one-hot encoded data
- `requirements.txt`: package versions