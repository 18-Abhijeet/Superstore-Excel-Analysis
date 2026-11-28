# 📊 Superstore Sales Analysis

> An end-to-end Excel business intelligence and data modeling workflow transforming a 9,994-row retail dataset into a normalized Star-Schema data model, engineering core financial KPIs, and building an interactive executive dashboard to uncover quarterly seasonality, year-over-year growth, category profitability, and customer loyalty.

<p align="center">
  <img src="https://img.shields.io/badge/Microsoft%20Excel-BI%20%26%20Analytics-217346?logo=microsoftexcel" alt="Microsoft Excel"/>
  <img src="https://img.shields.io/badge/Power%20Query-ETL%20%26%20Cleaning-0078D4" alt="Power Query"/>
  <img src="https://img.shields.io/badge/Data%20Modeling-Star%20Schema-17375E" alt="Star Schema"/>
  <img src="https://img.shields.io/badge/DAX%20%26%20Measures-Business%20KPIs-D97706" alt="Business KPIs"/>
  <img src="https://img.shields.io/badge/PivotTables%20%26%20Charts-Interactive%20Dashboard-2B547E" alt="Interactive Dashboard"/>
</p>

---

# 📌 Overview

Superstore Sales Analysis is an end-to-end Excel data analytics project that cleans a flat retail dataset (`Superstore-Raw Data.csv`), structures it into a Star-Schema data model using query-based extraction, defines dynamic business KPIs, and delivers an interactive dashboard with timeline and category slicers.

The workflow answers six core business questions:

- **Quarterly Sales Trends:** Tracking seasonal revenue patterns across Q1–Q4 from 2014 to 2017.
- **Year-over-Year (YoY) Growth:** Measuring annual sales and profit expansion against prior-year benchmarks.
- **Top Revenue Categories:** Identifying which product categories and sub-categories drive total sales.
- **Top Profit Categories:** Evaluating where bottom-line profit is generated versus diluted.
- **Profitability vs. Loss Drivers:** Pinpointing high-margin winners and loss-making sub-categories.
- **Customer Loyalty:** Ranking top customers by total purchase spend and repeat order frequency.

---

# 📊 Database & Dataset Summary

The raw dataset (`Superstore-Raw Data.csv`) contains **9,994 transaction rows across 21 columns** spanning **January 2014 to December 2017**. Using query transformations, the flat table was normalized into a **Star-Schema model** consisting of 1 Fact Table and 4 Dimension Tables:

- **`Superstore - Fact Table` (9,994 rows, 11 core columns):** `Order ID`, `Order Date`, `Ship Date`, `Ship Mode`, `Customer ID`, `Location ID`, `Product ID`, `Sales`, `Quantity`, `Discount`, `Profit`.
- **`Customer Dimension` (793 rows, 3 columns):** `Customer ID`, `Customer Name`, `Segment` (`Consumer`, `Corporate`, `Home Office`).
- **`Location Dimension` (632 rows, 6 columns):** `Location ID`, `Country`, `City`, `State`, `Postal Code`, `Region` (`West`, `East`, `Central`, `South`).
- **`Product Dimension` (1,862 rows, 4 columns):** `Product ID`, `Category` (`Technology`, `Furniture`, `Office Supplies`), `Sub-Category` (17 sub-categories), `Product Name`.
- **`Date Dimension` (1,461 rows, 10 columns):** `Date`, `Year`, `Quarter`, `QuarterID`, `MonthNum`, `MonthID`, `MonthName`, `DayOfMonth`, `DayofWeek`, `DayName`.

---

# 🚀 Key Features & Analysis Steps

### 🧹 Data Cleaning & Standardization

- Inspected all 9,994 records and 21 raw columns to resolve null/blank values, formatting inconsistencies, and data errors.
- Standardized date fields (`Order Date`, `Ship Date`), numeric measures (`Sales`, `Quantity`, `Discount`, `Profit`), and lookup identifiers (`Customer ID`, `Location ID`, `Product ID`).

### 🔗 Star-Schema Data Modeling

- Extracted unique lookup records into four Dimension tables and linked them to the central Fact Table via **Many-to-One (`*:1`)** relationships on `Customer ID`, `Location ID`, `Product ID`, and `Order Date` → `Date`.
- Built a continuous 1,461-day `Date Dimension` (2014–2017) to support accurate quarterly grouping and Prior-Year (`PY`) time-intelligence calculations.

### ⚙️ Business KPIs & Measures

- **Core Volume & Revenue KPIs:** `Total Sales` ($2,297,200.86), `Total Profit` ($286,397.02), `Profit Margin` (12.47%), `Total Orders` (5,009 distinct orders), `Products Sold` (37,873 units), and `Profit Per Unit` ($7.56).
- **Growth Measures:** `PY Sales`, `PY Profit`, `YoY Sales Growth`, and `YoY Profit Growth` comparing year-over-year performance.

### 📈 Interactive Dashboard & Visuals

- Built executive KPI summary cards alongside line charts (**Quarterly Sales Trend**, **Year Over Year Growth**), clustered column charts (**Sales & Profit by Region**), and ranked PivotTables (**Top 5 Profitable Products**, **Top 5 Customers by Sales**, **Sales by Product Type**, and **Profit by Product Type** with conditional status indicators).
- Added interactive **Date Timeline (Quarters)**, **Product Category**, and **Customer Segment** slicers for dynamic drill-down analysis.

---

# 🏗️ Project Workflow

```text
1. Ingest Raw Superstore Dataset (9,994 rows × 21 columns)
          │
          ▼
2. Clean Nulls, Errors & Standardize Data Types
          │
          ▼
3. Split into Fact & 4 Dimension Tables via Query
          │
          ▼
4. Build Star-Schema Relationships (*:1) in Data Model
          │
          ▼
5. Define Business KPIs & YoY Measures
          │
          ▼
6. Build PivotTables, Trend Charts & KPI Cards
          │
          ▼
7. Connect Timeline & Slicers into Interactive Dashboard
```

---

# 🛠️ Tech Stack

| **Component** | **Technology** |
| :--- | :--- |
| Spreadsheet & BI Tool | Microsoft Excel |
| ETL & Data Modeling | Power Query, Star-Schema Relational Modeling |
| Calculations & Measures | Excel Formulas, DAX / Power Pivot Measures |
| Visualization & Interactivity | PivotTables, Line & Column Charts, KPI Cards, Timeline & Slicers |
| Reference & Documentation | `Superstore_Sales_Profitability_Analytics_Report.docx`, `Superstore_Manager_Walkthrough_and_Project_Guide.docx` |

---

# 💡 Key Findings Summary

- **Overall Performance:** Generated **$2,297,200.86** in total sales and **$286,397.02** in total profit (**12.47%** profit margin) across **5,009** orders and **37,873** units sold.
- **Quarterly & Annual Growth:** Sales consistently peak in **Q4** every year (reaching **$280,054.07** in Q4 2017), while full-year revenue grew **+29.47%** in 2016 and **+20.36%** in 2017.
- **Category & Sub-Category Profitability:** **Technology** drives **50.79%** of total profit ($145,454.95; **17.40%** margin) and **Office Supplies** drives **42.77%** ($122,490.80; **17.04%** margin), whereas **Furniture** yields just a **2.49%** margin due to net losses in **Tables** (-$17,725.48) and **Bookcases** (-$3,472.56).
- **Discount Impact:** Orders sold at **0% discount** generated **$320,987.60** in profit (**29.51%** margin), while discounted orders collectively lost **-$34,590.58** (**-2.86%** margin).
- **Top Customers:** **Sean Miller** leads total purchase value (**$25,043.05**), **Tamara Chand** leads profitable high-value spend (**$19,052.22** sales; **+$8,981.32** profit), and **Emily Phan** leads repeat order frequency (**17 orders**).
