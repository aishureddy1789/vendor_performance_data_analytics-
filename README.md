# Vendor Performance Data Analytics

## Overview
This repository analyzes vendor performance using purchase, sales, price, and invoice datasets stored in a MySQL database. The analysis identifies high/low-performing vendors and brands, evaluates margins, turnover, capital locked in inventory, and supports decision-making via visual exploration and statistical tests.

## Key Components
- Notebooks
  - Exploratory Data Analysis.ipynb
  - ingestion.ipynb
  - Vendor Performance Analysis.ipynb
- Logs
  - logs/ingestion_db.log (ingestion runtime logs)

## Features
- Build vendor_sales_summary from raw tables (CTEs over purchases, sales, vendor_invoice, purchase_prices).
- EDA on distributions, correlations, and category counts.
- Vendor and brand performance KPIs and visualizations (Pareto, donut, scatter, box/violin, heatmap).
- Inventory efficiency and capital-at-risk estimation.
- Statistical inference: confidence intervals and two-sample t-tests on profit margins.

## Prerequisites
- Python 3.10+
- MySQL server with a database named `vendor` and tables:
  - purchases, sales, purchase_prices, vendor_invoice
  - begin_inventory, end_inventory (optional for completeness)
- Python packages (install in your environment):
  - pandas, numpy, matplotlib, seaborn, SQLAlchemy, pymysql, scipy

## Quick Start
1. Configure environment variables for DB connection (recommended):
   - WINDOWS PowerShell example:
     - `$env:DB_USER="aishu"`
     - `$env:DB_PASS="19071999"`
     - `$env:DB_HOST="localhost"`
     - `$env:DB_PORT="3306"`
     - `$env:DB_NAME="vendor"`
2. Update the notebooks to construct the SQLAlchemy URL from env vars, e.g.:
   - `mysql+pymysql://${DB_USER}:${DB_PASS}@${DB_HOST}:${DB_PORT}/${DB_NAME}`
3. Ingest CSVs into MySQL using `ingestion.ipynb` (or run as a script):
   - Place CSVs in `data/`
   - Execute the notebook cells to write tables into the `vendor` database
4. Open and run notebooks in this order:
   - ingestion.ipynb (one-time per data refresh)
   - Exploratory Data Analysis.ipynb
   - Vendor Performance Analysis.ipynb

## Directory Structure
- vendor_performance_data_analytics-/
  - README.md (this file)
  - NOTEBOOKS.md (notebook details)
  - Exploratory Data Analysis.ipynb
  - Vendor Performance Analysis.ipynb
  - ingestion.ipynb
  - data/ (CSV sources you ingest)
  - logs/
    - ingestion_db.log

## Outputs and Insights
- Top vendors/brands by sales dollars and contribution share.
- Low-sales, high-margin brand candidates for promotion/pricing actions.
- Unit purchase price behavior by order size (bulk pricing effects).
- Capital locked in unsold inventory by vendor.
- Evidence of margin differences between top vs. low vendors (t-tests and CIs).

## Notes
- The notebooks currently show credentials inline; prefer environment variables for security.
- Figures are produced interactively; export or save figures if you need to embed them elsewhere.
- Large plots are produced with seaborn/matplotlib; adjust grid sizes if adding columns.
