# Data Cleaning & Reporting Automation

Cleans a messy café sales dataset with Python, builds an Excel report and visualises it in Power BI.

Dataset: [Cafe Sales - Dirty Data for Cleaning Training](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training) (synthetic, 10,000 rows)

## Run
    pip install -r requirements.txt
    python clean_report.py data/dirty_cafe_sales.csv -o output/cafe_report.xlsx

## Cleaning steps
- Standardises column names, spacing and text case
- Treats blanks, N/A, ERROR, UNKNOWN etc. as missing
- Recovers quantity, price, total and item from each other where possible
- Removes empty and duplicate rows
- Fills remaining missing numbers with the median and text with "Unknown"
- Flags outliers without deleting them

## Outputs
- `output/cafe_report.xlsx`: summary with charts, clean data, cleaning log
- `output/cafe_report_clean.csv`: input for Power BI
- `powerbi/`: dashboard guide, theme and banner

## Key findings
- Total sales: 89,280 across 10,000 orders
- Salad is the top item by sales
- Monthly sales are fairly steady

## Limitations
Many rows have no location or payment method (shown as "Unknown"), some dates are missing, and a few values are median estimates.
