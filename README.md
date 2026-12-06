# Customer Purchase Behavior Analyzer

**Author:** Sohail Ansari

An end-to-end Python data preparation and feature engineering project that integrates customer, transaction and product records from CSV, JSON and SQL sources.

## Project structure
```text
customer_purchase_behavior_analyzer/
├── main.ipynb
├── final_cleaned_dataset.csv
├── requirements.txt
├── README.md
├── data/
│   ├── users.csv
│   ├── sales.json
│   └── inventory.sql
└── reports/
    ├── summary_report.md
    └── run_summary.json
```

## Features
1. Multi-format ingestion (CSV, JSON, SQL via SQLite).
2. Schema inspection, missingness audit and duplicate-key handling.
3. Data validation and date parsing.
4. SimpleImputer (mean / most frequent) and KNNImputer.
5. Z-score vs IQR outlier comparison, IQR capping and Winsorization.
6. Date decomposition, customer tenure and behavioral feature construction.
7. RFM analysis: recency, frequency, monetary value, spend tiers.
8. Category-wise spend, average monthly spend and purchase frequency.
9. Logarithmic and square-root transforms.
10. Ordinal and one-hot encoding.
11. Standard, MinMax and Robust scaling comparison.
12. Correlation inspection and CSV/report export.

## Quick start
Use Python 3.10 or newer.

```powershell
# 1. Extract the ZIP and open the project folder
cd customer_purchase_behavior_analyzer

# 2. Create and activate a virtual environment
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# 3. Install packages
python -m pip install --upgrade pip
pip install -r requirements.txt

# 4. Launch the notebook
jupyter notebook main.ipynb
```

Run the notebook cells from top to bottom. The final cell writes `final_cleaned_dataset.csv` and `reports/run_summary.json`.

## Input data contract
- `data/users.csv`: `customer_id`, `age`, `gender`, `city`, `registration_date`, `membership_tier`.
- `data/sales.json`: `transaction_id`, `customer_id`, `product_id`, `purchase_date`, `quantity`, `purchase_amount`, `payment_type`.
- `data/inventory.sql`: creates an `inventory` table with `product_id`, `product_name`, `category`, `unit_price`, `cost_price`.

**Important:** The Google Drive/Sheets source links supplied with the brief could not be imported into this workspace. The ZIP therefore contains clearly identified, reproducible synthetic sample inputs, not the original business records. Replace the three files in `data/` with the actual source files using the same column names, then rerun the notebook. The included final CSV is generated from the bundled sample inputs.

## Method notes
- IQR is generally more robust than Z-score when transaction amounts are skewed or non-normal.
- Capping is used where removing high-value purchases could discard genuine customer behavior.
- One-hot columns may differ if the real data contains different categories.
- Scaling is included for demonstration. In predictive modeling, fit imputers, encoders and scalers on training data only (preferably with a scikit-learn Pipeline/ColumnTransformer) to prevent data leakage.
- The sample pipeline is a feature-engineering baseline, not a production fraud or credit-risk decision system.

## Outputs
- `final_cleaned_dataset.csv` — transaction-level merged dataset with customer and product features.
- `reports/summary_report.md` — concise theory and observations.
- `reports/run_summary.json` — machine-readable run metrics.

## Author
**Sohail Ansari**
