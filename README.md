# forecast_variance.ipynb
# FP&A Cash Flow & Variance Tracker

Automated Python workflow for **Budget vs. Actual variance analysis**, **>10% exception flagging**, and a **3-month rolling cash-flow baseline forecast**, exported to a multi-sheet Excel workbook.

## What It Does
- Reads raw input from `sample_actuals_budget.csv.xlsx` (`Sheet1`), normalizes column headers (strips whitespace, fixes `buget` -> `budget`), and computes `variance_amt` and `variance_pct`.
- Flags line items where `|variance_pct| > 10%` for quick FP&A follow-up (e.g., `Supplies` at `+20.0%` in `2026,01`).
- Generates a simple 3-month rolling baseline forecast per category using `pandas` and writes `executive_summary.xlsx` with two tabs: `Variance_Detail` and `Rolling_3M_Forecast`.

## Repo Contents
- `sample_actuals_budget.csv.xlsx` — Sample budget vs. actuals input
- Notebook (`.ipynb`) — Google Colab workflow
- `executive_summary.xlsx` — Generated summary workbook

## Run in Google Colab
1. Upload `sample_actuals_budget.csv.xlsx` via the file browser.
2. Run the notebook cells to generate `executive_summary.xlsx`.
3. Download `executive_summary.xlsx` for review or presentation.

## Limitations & Next Steps
- Current sample covers 1 period (`2026,01`), so the rolling forecast uses a flat mean; add 3–6+ months of history and standardize `month` formatting (`YYYY-MM`) for production use.
- Planned upgrades: add variance driver tags, Excel conditional formatting, and automated charts.
