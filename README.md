# ☕ Coffee Shop Sales Dashboard (Excel Project)

An interactive Excel dashboard that tracks coffee shop sales (revenue, footfall, peak hours, products and store performance) on a single screen, filtered by month and day.

![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?logo=microsoftexcel&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-blue)
![Power Pivot](https://img.shields.io/badge/Power%20Pivot-Data%20Model-orange)

![Coffee Shop Sales Dashboard](coffee-shop-dashboard.png)

*Preview: January 2023.*

## 📌 Table of Contents

- [Project Purpose](#-project-purpose)
- [Dataset Information](#-dataset-information)
- [Tools Used](#-tools-used)
- [Data Cleaning Steps](#-data-cleaning-steps)
- [Analysis](#-analysis)
- [Key Findings](#-key-findings)
- [How to Use](#-how-to-use)
- [Known Limitations](#-known-limitations)

## 🎯 Project Purpose

Coffee shop managers need a quick view of when customers buy, what they buy and how each store performs. This dashboard answers:

- How much are total sales, and how do they change by month?
- Which days and hours are the busiest?
- How do the store locations compare?
- What is the average bill and quantity per order?
- Which product types earn the most?
- How are sales split across product categories and sizes?

## 📊 Dataset Information

| Property | Detail |
|---|---|
| File | `coffee-shop-sales-data.xlsx` (sheet `Transactions`) |
| Records | 149,116 transactions |
| Period | January to June 2023 (6 months) |
| Raw columns | 11 |
| Data quality | No blank values or duplicate rows |

| Column | Description |
|---|---|
| `transaction_id` | Unique identifier for each transaction |
| `transaction_date` | Date of the transaction |
| `transaction_time` | Time of the transaction |
| `transaction_qty` | Number of items sold |
| `store_id`, `store_location` | Store identifier and name |
| `product_id` | Product identifier |
| `unit_price` | Price per item in USD |
| `product_category` | Broad group, such as Coffee, Tea or Bakery |
| `product_type` | Type within a category, such as Barista Espresso |
| `product_detail` | Specific product, often ending in a size code (`Sm`, `Rg`, `Lg`) |

## 🛠 Tools Used

- **Microsoft Excel**: dashboard design and reporting
- **Power Query**: data import, cleaning and added columns
- **Power Pivot (Data Model)**: data modelling and aggregation
- **PivotTables and PivotCharts**: summaries and visuals
- **Slicers**: month and day filtering

## 🧹 Data Cleaning Steps

All steps are performed in Power Query, so they can be re-applied on refresh. The source file location is set through a `FilePath` parameter.

1. Imported the `Transactions` sheet and promoted the first row to headers.
2. Created a `Size` column (`Large`, `Regular`, `Small` or `Not Defined`) from the size code in `product_detail`.
3. Removed the size codes from `product_detail` and trimmed extra spaces.
4. Calculated `Total Bil` as unit price × quantity.
5. Extracted the time of day and set the data types for date, time, quantity and price.
6. Added `Month Name`, `Day Name`, `Hour`, `Day of Week` and `Month` columns.

## 📈 Analysis

| Area | Metric | Visual |
|---|---|---|
| Headline figures | Total sales, footfall, average bill and average quantity per order | KPI cards |
| Peak hours | Quantity ordered by hour | Line chart |
| Categories | Share of sales by product category | Pie chart |
| Sizes | Share of orders by size | Pie chart |
| Stores | Footfall and sales by location | Clustered column chart |
| Products | Top 5 product types by sales | Column chart |
| Weekdays | Footfall and sales by day | Clustered column chart |

*Footfall is the number of transactions.*

## 💡 Key Findings

Based on all 149,116 transactions (January to June 2023).

| Metric | Overall | January | June |
|---|---|---|---|
| Total sales | $698,812.33 | $81,677.74 | $166,485.88 |
| Footfall | 149,116 | 17,314 | 35,352 |
| Average bill per order | $4.69 | $4.72 | $4.71 |
| Average quantity per order | 1.44 | 1.44 | 1.44 |

- **Sales roughly doubled.** June sales were about 104% higher than January, driven by more transactions rather than bigger bills.
- **Mornings are the peak.** The hours from 8:00 to 10:59 account for about 36% of the quantity sold.
- **Weekdays are fairly even.** Monday has the highest sales ($101,677) and Saturday the lowest ($96,894).
- **Coffee and Tea lead.** Coffee brings in 38.6% of sales, Tea 28.1% and Bakery 11.8%.
- **Barista Espresso earns the most** among product types ($91,406), followed by Brewed Chai tea ($77,082) and Hot chocolate ($72,416). By quantity, Brewed Chai tea ranks first.
- **Stores perform almost equally.** Hell's Kitchen (33.8%), Astoria (33.2%) and Lower Manhattan (32.9%).

### Suggested Actions

- Schedule enough staff and stock for the 7:00 to 11:00 morning rush.
- Test offers in the slower afternoon and evening hours.
- Keep the leading Coffee and Tea products consistently available.

## 🚀 How to Use

**Requirements:** Microsoft Excel for Windows with Power Query and Power Pivot (Microsoft 365 recommended).

1. Clone or download this repository.
2. Open `coffee-shop-sales-dashboard.xlsx` and go to the **Dashboard** sheet.
3. Use the **Month** and **Day Name** slicers to filter the report.

**To refresh the data:** the data file location is stored in a Power Query parameter named `FilePath`. Update it once to match your computer.

1. Go to **Data → Get Data → Launch Power Query Editor**.
2. In the editor, click **Home → Manage Parameters**.
3. Select `FilePath` and set **Current Value** to the full path of the data file, without quotes. For example:
   `E:\Excel Projects\coffee-shop-sales-data\coffee-shop-sales-data.xlsx`
4. Click **OK**, then **Home → Close & Load**.
5. Click **Data → Refresh All**.

### Repository Structure

```
├── README.md
├── coffee-shop-dashboard.png
├── coffee-shop-sales-dashboard.xlsx
└── coffee-shop-sales-data.xlsx
```

## ⚠️ Known Limitations

- **Six months of data:** the results cannot show yearly or seasonal patterns.
- **Undefined sizes:** about 30% of orders have no size code and appear as `Not Defined`.
- **Footfall:** it counts transactions, not unique customers, so the averages are per order rather than per person.
- **Chart axis titles:** the product and weekday charts are labelled "Store Locations" and "Footfall", which does not match what they show.
