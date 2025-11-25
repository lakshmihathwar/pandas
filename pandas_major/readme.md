# Retail Data Analysis Project

This project walks you through a complete end‑to‑end analysis of a retail transactions dataset (such as the classic UK Online Retail data). It is organized into clearly defined parts covering exploration, cleaning, feature engineering, analysis, and export. 

## Getting Started

### Prerequisites

- Python 3.8+
- Recommended environment: Jupyter Notebook, VS Code, or any IDE that supports Python
- Libraries:
  - pandas
  - numpy
  - openpyxl (for Excel export)
  - xlsxwriter (optional, for richer Excel output)

Install dependencies:

```bash
pip install pandas numpy openpyxl xlsxwriter
```

### Data

Place your source CSV file (for example, `online_retail.csv`) in the project folder and update the file path in your notebook or script.
Typical columns expected:

- `InvoiceNo`
- `StockCode`
- `Description`
- `Quantity`
- `InvoiceDate`
- `UnitPrice`
- `CustomerID`
- `Country`

## Project Structure

A suggested structure for your repository:

```text
.
├─ data/
│  └─ online_retail.csv        # Raw input data
├─ notebooks/
│  └─ retail_analysis.ipynb    # Main analysis notebook
├─ outputs/
│  ├─ cleaned_data.csv
│  ├─ cleaned_data.xlsx
│  ├─ pivot_month_country.xlsx
│  └─ reports/
│     └─ insights.txt
└─ README.md                    # This file
```

You can also implement everything in a single Python script (e.g., `analysis.py`) instead of a notebook.

## How to Use This Project

1. Set up your Python environment and install the required libraries.
2. Copy the task list from this README into your notebook or script as comments to guide your workflow.
3. Implement the tasks in order, or by section, using pandas and numpy.
4. Save cleaned data and export summary reports as described in the tasks.

***

## Task Overview

The project is divided into sections (A–S). Use these as headings or code sections in your notebook/script.

### PART A: Initial Data Exploration (Tasks 1–7)

Goal: Understand the basic structure and contents of the dataset.

Typical operations:
- Load the dataset and inspect shape, head/tail, random samples.
- List columns, data types, and basic descriptive statistics for numeric fields.

### PART B: Data Quality Assessment (Tasks 8–14)

Goal: Assess missing values, duplicates, and invalid records.

Typical checks:
- Count missing values per column (especially `CustomerID` and `Description`).
- Detect duplicate rows.
- Identify invalid `Quantity` and `UnitPrice` values (zero or negative).
- Inspect `InvoiceNo` patterns (e.g., cancellations starting with `"C"`).
- Check for leading/trailing spaces in text fields.

### PART C: Data Cleaning (Tasks 15–24)

Goal: Clean the dataset for reliable analysis.

Typical actions:
- Drop rows with missing `CustomerID`.
- Fill missing product descriptions with a placeholder (e.g., `"Unknown Product"`).
- Remove duplicate rows.
- Filter out invalid `Quantity` and `UnitPrice` values.
- Remove cancelled invoices (where `InvoiceNo` starts with `"C"`).
- Rename `Description` to `ProductName`.
- Convert `InvoiceDate` to proper datetime.
- Convert `CustomerID` to integer and reset the index.

### PART D: Feature Creation (Tasks 25–34)

Goal: Engineer new columns that support richer analysis.

Examples:
- `TotalPrice = Quantity * UnitPrice`.
- Time features from `InvoiceDate`: `Year`, `Month`, `Day`, `Hour`, `DayOfWeek`, `Quarter`.
- Categorical features:
  - `RevenueCategory` (Low/Medium/High based on TotalPrice thresholds).
  - `OrderSize` (Small/Medium/Large based on Quantity ranges).
- Text length feature: length of each product name.

### PART E: Text Data Processing (Tasks 35–41)

Goal: Standardize and search text fields.

Examples:
- Convert product names to uppercase.
- Strip extra spaces from `Country`.
- Filter products containing `"BAG"`, starting with `"WHITE"`, or ending with `"HOLDER"`.
- Normalize country names (e.g., `"United Kingdom"` → `"UK"`, `"EIRE"` → `"Ireland"`).

### PART F: Data Selection and Filtering (Tasks 42–52)

Goal: Practice selecting columns and filtering rows.

Examples:
- Subset columns: `InvoiceNo`, `ProductName`, `Quantity`, `UnitPrice`, `Country`.
- Filter by country, quantity, price ranges, and date (e.g., Germany only, December 2010).
- Filter weekend transactions.
- Identify top/bottom transactions by `TotalPrice` and those above a percentile threshold.

### PART G: Sorting Operations (Tasks 53–57)

Goal: Sort data by single or multiple columns.

Examples:
- Sort by `InvoiceDate` ascending.
- Sort by `TotalPrice` descending.
- Sort by `Country` ascending, then `TotalPrice` descending.
- Extract 20 highest and lowest value transactions (excluding returns for the latter).

### PART H: Aggregation and Summary Statistics (Tasks 58–65)

Goal: Compute key metrics across the full dataset.

Examples:
- Total revenue and average transaction value.
- Max/min transaction values.
- Counts of unique customers, products, and countries.
- Average items per transaction.
- Most frequent product in transactions.

### PART I: Country-wise Analysis (Tasks 66–72)

Goal: Compare metrics across countries.

Typical aggregations:
- Total revenue per country and top 10 countries by revenue.
- Transactions count and average transaction value per country.
- Total quantity sold per country.
- Country with most unique customers.

### PART J: Time-based Analysis (Tasks 73–80)

Goal: Analyze temporal patterns.

Examples:
- Monthly and quarterly revenue and identification of best-performing periods.
- Transactions per day of week and average revenue by weekday.
- Revenue by hour of day.
- Compare sales across years and compute month-over-month growth rates.

### PART K: Customer Analysis (Tasks 81–87)

Goal: Understand customer value and behavior.

Examples:
- Total spending and transaction counts per customer.
- Top 20 customers by spending.
- Average order value per customer.
- Identify one-time buyers and high-value customers (e.g., spending above £10,000).
- Average days between purchases per customer.

### PART L: Product Analysis (Tasks 88–92)

Goal: Evaluate product performance.

Examples:
- Top products by revenue and quantity sold.
- Average price by product.
- Products sold to many different countries.
- Most expensive and cheapest products.

### PART M: Advanced Grouping (Tasks 93–99)

Goal: Use multi-level groupby operations.

Examples:
- Revenue by `Country` and `Year`.
- Average transaction value by `Country` and `Quarter`.
- Transaction counts by `Country` and `Month`.
- Revenue by `DayOfWeek` and `Hour`.
- Per-country aggregates of `TotalPrice` (sum, mean, max, min).
- Per-customer aggregates: total spending, order count, average order value.
- Per-product aggregates: total quantity and total revenue.

### PART N: Creating Summary Reports (Tasks 100–102)

Goal: Build pivot-style summary tables.

Examples:
- Monthly sales by country (countries as rows, months as columns).
- Average quantity by `Country` and `Quarter`.
- Transaction counts per `RevenueCategory` and `Country`.

### PART O: Data Transformation (Tasks 103–105)

Goal: Add advanced derived columns.

Examples:
- Percentage contribution of each transaction to its monthly total revenue.
- Customer spending rank based on total spending.
- Cumulative revenue over time.

### PART P: Combining Analysis (Tasks 106–107)

Goal: Practice concatenation and merging.

Examples:
- Split data into 2010 vs 2011 sets and concatenate vertically.
- Create separate UK vs non-UK datasets and combine horizontally with labels.

### PART Q: External Data Integration (Tasks 108–113)

Goal: Join external (synthetic) data.

Examples:
- Create a customer info table with `CustomerID`, `CustomerName`, `MembershipLevel`, `JoinDate`.
- Join customer info into transaction data.
- Create product categories table (`StockCode`, `Category`) and join to analyze category revenue.
- Revenue analysis by `MembershipLevel` and popular categories by country.

### PART R: NumPy Operations (Tasks 114–125)

Goal: Practice NumPy with arrays derived from the dataset.

Examples:
- Element-wise multiplication of `Quantity` and `UnitPrice` arrays.
- Generate arrays of random transaction IDs and price grids.
- Build zero matrices for month-category combinations.
- Filter and transform arrays (e.g., quantities > 100, square root of prices, percentiles).
- Normalize `TotalPrice` and split arrays into equal parts.

### PART S: Export and Documentation (Tasks 126–130)

Goal: Export results and document findings.

Typical outputs:
- Cleaned dataset saved to CSV and Excel.
- Multi-sheet Excel file with:
  - Full cleaned data
  - Country-wise summary
  - Monthly revenue trends
  - Top 50 customers
- Export pivot tables (such as the monthly sales by country pivot) to Excel.
- A text report summarizing key insights discovered during analysis.

## Suggested Workflow Tips

- Work section by section (A → S), committing code regularly.
- Keep functions or reusable code snippets for common operations (e.g., revenue calculation, plotting if you extend this with visualizations).
- Use comments in your notebook or script to map code blocks to the specific task numbers.
- Extend this project by adding visual dashboards (e.g., with Power BI, Tableau, or matplotlib/plotly in Python).

Happy analyzing! 🚀