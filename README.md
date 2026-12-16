# Retail Sales Analysis Dashboard

Sales analysis of a retail store. Data is cleaned with Python (Pandas) and shown in Power BI.

## Data

- 12,575 transactions, from 1 January 2022 to 18 January 2025.
- 8 categories and 2 sales channels (Online, In-store).
- The data has no cost or profit, region, subcategory, discount amount, or target fields.
- `Discount Applied` is only a Yes/No flag. About one third of rows are Unknown.
- There are only 25 customer IDs, and each has 465 to 544 transactions. Every customer is a repeat customer, so new versus repeat analysis would not be useful.
- Each Transaction ID appears once, so one row is one transaction.

## Cleaning rules (`Data_cleaner.ipynb`)

A missing value is filled only when other columns prove it.

| Field | Missing rows | Rule |
|---|---:|---|
| Price Per Unit | 609 | Total Spent / Quantity |
| Item | 1,213 | Matched by category and price |
| Quantity and Total Spent | 604 | Left blank |
| Discount Applied | 4,199 | Left blank; `Discount Status` shows "Unknown" |

Dates in the CSV are day-month-year.

## Key results

| Year | Revenue |
|---|---:|
| 2022 | 510,329.5 |
| 2023 | 491,312.0 |
| 2024 | 524,881.0 |
| 2025 (1 to 18 January) | 25,548.5 |
| **Total** | **1,552,071.0** |

- Units sold: 66,276.
- Revenue and units do not include the 604 rows with unknown values.
- January is the strongest month: about 17% above the average month (2022 to 2024).
- Cash is the top payment method: 537,710 revenue and 4,310 transactions.
- Online revenue (791,401) is higher than In-store (760,670). In-store was slightly higher in 2023.
- Butchers is the top category by revenue (208,118).
- Item_25_FUR is the top item by revenue (25,625).

## Report pages

![Sales Overview page](docs/images/sales_overview.png)

**Sales Overview** (done)

- Header with date range, category, location and payment method filters, and a Reset filters button.
- Five KPI cards: Total Sales, Total Transactions, Average Transaction Value, Units Sold, Unique Customers. Each shows the change versus the same period last year.
- Monthly sales line chart: current period and the same period last year.
- Bar charts: sales by category, by location (Online / In-store), by payment method, and top items (Top N selector: 5, 10, 15, 20).
- Three insight lines that change with the filters.

**Product & Category Analysis** and **Customer & Discounts**: planned.

The data model and Sales Overview page are done. The other pages are next.

## Data model (`RetailStore_Dashboard.SemanticModel`)

The report is saved as a Power BI Project (`RetailStore_Dashboard.pbip`), so model and report files are plain text.

- `retail_store_sales`: one row per transaction.
- `DimDate`: one row per day, from the first to the last transaction date. It is marked as the date table and linked to `Transaction Date`. It has Year, Quarter, Month, and Year Month (sorted by a number key).
- `Top N Options`: selector values 5, 10, 15 and 20.

## Measures

| Measure | Meaning |
|---|---|
| Total Sales | Sum of Total Spent |
| Total Transactions | Distinct Transaction IDs |
| Average Transaction Value | Total Sales / transactions with a known Total Spent |
| Units Sold | Sum of Quantity |
| Unique Customers | Distinct Customer IDs |
| Average Selling Price per Unit | Total Sales / Units Sold |
| Previous Period (Sales, Transactions, and others) | Same period one year earlier. Blank when that period is not in the data |
| Change % and Change Label | Change versus the same period last year. Blank when there is no valid comparison |
| Sales Share % | Share of sales inside the current filters |
| Item Sales Rank, Selected Top N | Rank of an item and the chosen Top N size |
| Top Category / Item / Payment Method / Location Insight | Short text for the top value in the current filters |

Rows with unknown quantity and total are not part of sales, units or average transaction value.

To apply the new colors, open the report and select **View > Themes > Browse for themes**, then choose `theme/sales_theme.json`.

## How to use

1. Install the Python packages: `pip install pandas openpyxl jupyter`.
2. Run `Data_cleaner.ipynb` to rebuild `retail_store_sales.xlsx`.
3. Open `RetailStore_Dashboard.pbix` in Power BI Desktop.
4. In **Transform data > Data source settings**, point the source to your copy of `retail_store_sales.xlsx`.
5. Select **Refresh**. The saved report shows old numbers until you refresh.

## Project structure

```text
Sales-Dashboard-/
├── Data_cleaner.ipynb           # Cleaning steps and checks
├── retail_store_sales.csv       # Raw data
├── retail_store_sales.xlsx      # Cleaned data used by Power BI
├── archive.zip                  # Copy of the raw data
├── RetailStore_Dashboard.pbix   # Power BI report
├── RetailStore_Dashboard.pbip           # Power BI project file
├── RetailStore_Dashboard.Report/        # Report pages and visuals (text files)
├── RetailStore_Dashboard.SemanticModel/ # Data model, tables and measures (text files)
├── theme/sales_theme.json       # Power BI colors and fonts
├── docs/images/                 # Report screenshots
├── LICENSE
└── README.md
```

## Tools

Python (Pandas), Power BI Desktop, Excel, GitHub.

## Author

Vedanshi Mesvaniya  
mesvaniya.vedanshi@gmail.com
