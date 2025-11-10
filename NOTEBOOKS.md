# Notebooks and Project Structure

## Project Structure
- data/
  - CSV files used by ingestion.ipynb to populate MySQL tables
- logs/
  - ingestion_db.log (runtime logs from ingestion)
- ingestion.ipynb
- Exploratory Data Analysis.ipynb
- Vendor Performance Analysis.ipynb
- README.md
- NOTEBOOKS.md (this file)

## Common Environment and Data Sources
- Database: MySQL `vendor`
- Connection (SQLAlchemy): `mysql+pymysql://<user>:<pass>@<host>:<port>/vendor`
- Core tables used:
  - purchases, sales, purchase_prices, vendor_invoice
  - begin_inventory, end_inventory (optional context)

---

## ingestion.ipynb
- **Purpose**
  - Load CSVs from `data/` into MySQL tables with the same base name as the file.
  - Provide a lightweight ingestion function and logging.

- **Key Logic**
  - `ingest_db(df, table_name, engine)`: writes a DataFrame to MySQL using `to_sql(..., if_exists='replace')`.
  - `load_raw_data()`: iterates CSVs in `data/`, reads via pandas, and ingests.
  - Logging to `logs/ingestion_db.log` with `logging.basicConfig(...)`.

- **Outputs**
  - MySQL tables are created/overwritten per CSV.
  - Time-to-ingest metrics recorded in the log.

---

## Exploratory Data Analysis.ipynb
- **Purpose**
  - Inspect schema, preview tables, and validate joins/aggregations.
  - Build `vendor_sales_summary` via SQL and verify data types/completeness.

- **Key Logic**
  - Connects to MySQL and runs:
    - SHOW TABLES and DESCRIBE queries to understand structure.
    - Joins with CTEs to assemble purchase/sales/invoice metrics:
      - FreightSummary: SUM(Freight) by VendorNumber from `vendor_invoice`.
      - PurchaseSummary: aggregates quantity and dollars from `purchases` joined to `purchase_prices`.
      - SalesSummary: aggregates dollars, price, quantity, excise tax from `sales`.
      - Final select: LEFT JOIN PurchaseSummary with SalesSummary and FreightSummary to build `vendor_sales_summary`.
  - Validates types, null counts, and samples.

- **Graphs/Displays**
  - Table samples and counts for:
    - begin_inventory, end_inventory, purchase_prices, purchases, sales, vendor_invoice

- **Outputs**
  - A denormalized `vendor_sales_summary` DataFrame with columns:
    - VendorNumber, VendorName, Brand, Description, PurchasePrice, ActualPrice, Volume,
      TotalPurchaseQuantity, TotalPurchaseDollars, TotalSalesQuantity, TotalSalesDollars,
      TotalSalesPrice, TotalExciseTax, FreightCost

---

## Vendor Performance Analysis.ipynb
- **Purpose**
  - Analyze vendor/brand performance, pricing, inventory efficiency, and profitability.

- **Data Prep**
  - Reads `vendor_sales_summary` from MySQL.
  - Filters inconsistent rows:
    - `GrossProfit > 0`, `ProfitMargin > 0`, `TotalSalesQuantity > 0` (SQL-level filter for clean subset).
  - Ensures numeric `ProfitMargin` and creates helper columns:
    - `UnitPurchasePrice = TotalPurchaseDollars / TotalPurchaseQuantity`
    - `OrderSize = qcut(TotalPurchaseQuantity, q=3, labels=["Small","Medium","Large"])`
    - `UnsoldInventoryValue = (TotalPurchaseQuantity - TotalSalesQuantity) * PurchasePrice`

- **Descriptive Statistics**
  - `df.describe().T` for numeric columns.

- **Graphs**
  - Distribution histograms (with KDE) for all numeric columns.
  - Boxplots for outlier detection across numeric columns.
  - Countplots for top categories:
    - `VendorName`, `Description` (top 10 by frequency).
  - Correlation heatmap for numeric columns.

- **Brand Targeting (Sales vs Margin)**
  - `brand_performance = df.groupby('Description').agg({'TotalSalesDollars':'sum','ProfitMargin':'mean'})`.
  - Thresholds:
    - `low_sales_threshold = TotalSalesDollars.quantile(0.15)`
    - `high_margin_threshold = ProfitMargin.quantile(0.85)`
  - Target selection and scatter plot:
    - Scatter of all brands and highlighted targets with vertical/horizontal threshold lines.

- **Top Vendors/Brands**
  - Top 10 by `TotalSalesDollars` for vendors and for brands.
  - Bar charts with formatted dollar labels (k, M) via `format_dollars()`.

- **Vendor Contribution (Pareto + Donut)**
  - Aggregates per vendor: `TotalPurchaseDollars`, `GrossProfit`, `TotalSalesDollars`.
  - Computes `PurchaseContribution%` and sorts; calculates `Cumulative_Contribution%`.
  - Graphs:
    - Pareto chart: bars of `PurchaseContribution%` with line for cumulative contribution.
    - Donut chart: share of top-10 vendors + "Other Vendors" with center annotation of total.

- **Bulk Pricing Effect**
  - Uses `OrderSize` groups to compare `UnitPurchasePrice` means.
  - Boxplot of `UnitPurchasePrice` by `OrderSize`.

- **Inventory Capital at Risk**
  - Computes `UnsoldInventoryValue` and aggregates by vendor.
  - Table of top vendors by locked capital (formatted k/M values).

- **Statistical Inference**
  - Splits vendors into quartiles by `TotalSalesDollars` (top 25% vs bottom 25%).
  - Computes 95% confidence intervals for `ProfitMargin` of top vs low groups.
  - Overlaid histograms with CI lines.
  - Two-sample t-test (Welch) to test mean margin difference.
    - Result in sample: significant difference (p < 0.001).

- **KPIs Summarized**
  - Top vendors/brands by sales.
  - Purchase contribution and Pareto coverage of top-10 vendors.
  - Low-sales yet high-margin brand candidates.
  - Effect of bulk purchasing on unit price.
  - Capital locked in unsold inventory.
  - Statistically significant margin differences across performance tiers.

---

## Notes and Recommendations
- Move credentials from inline strings to environment variables.
- Consider persisting key plots as image files if needed for reports.
- If dataset grows, push more aggregations to SQL and fetch summarized tables into notebooks.
- Ensure indexes on `sales(VendorNo, Brand)` and `purchases(VendorNumber, Brand)` for faster joins.
