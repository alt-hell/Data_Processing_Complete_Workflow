# Project Summary — Customer Purchase Behavior Analyzer

**Author:** Sohail Ansari  
**Project area:** Data Preprocessing, Feature Engineering and Advanced Analytics

## Objective
Build a reproducible Python workflow that integrates customer, transaction and product data stored in CSV, JSON and SQL formats, then prepares a validated dataset for downstream analytics and machine learning.

## Methodology
- Loaded the three source formats and reviewed schema, data types and missingness.
- Removed duplicate entity/transaction keys; parsed dates and validated age, quantity and monetary values.
- Applied mean imputation to numerical fields, most-frequent imputation to categorical fields, and KNN imputation to correlated transaction measures.
- Compared Z-score and IQR outlier detection. IQR fences were used for robust capping of skewed spend values; Winsorization was retained as an additional comparison.
- Engineered calendar variables, customer tenure, RFM indicators, average order value, purchase frequency, recency, monthly spend, category expenditure and Low/Medium/High customer segments.
- Applied log1p and square-root transformations, ordinal and one-hot encoding, and Standard/MinMax/Robust scaling.
- Performed numeric correlation inspection and exported a consolidated transaction-level feature table.

## Run observations
| Metric | Result |
|---|---:|
| Input customers | 300 |
| Input transactions | 1,200 |
| Input products | 60 |
| Final transaction rows | 1,200 |
| Final feature columns | 103 |
| Missing values before | 57 |
| Missing values after | 0 |
| Remaining IQR outliers in key numeric fields | 0 |

## Conclusion
The workflow converts heterogeneous source data into a consolidated, imputed, validated and feature-rich dataset. Customer-level RFM and category-spend attributes support segmentation and behavioral analysis. The included inputs are generated sample data for reproducibility; replace them with the actual source files before interpreting business findings. Scaling is demonstrated on the full dataset for learning purposes; production ML should fit transformations on training data only to avoid leakage.

**Output:** `final_cleaned_dataset.csv`  
**Reproducibility:** `main.ipynb`, `requirements.txt`, `data/` and `reports/run_summary.json`
