# E-Commerce Sales Performance Analysis
 I analyzed 51,271 e-commerce transactions across 25,029 orders to find which products, markets, regions, and customer segments drive sales and profit, using Excel, SQL, and Power BI.

---

## ⚙️ Project Type Flags
- [X] Exploratory Data Analysis (EDA)
- [X] SQL Analysis / Querying
- [X] Dashboard / Data Visualization
- [X] Data Cleaning / Wrangling
- [X] End-to-End (multiple of the above)
- [X] Other: ___________

---

## Table of Contents
1. [Project Overview](#1-project-overview)
2. [Objectives](#2-objectives)
3. [Project Scope & Tools](#3-project-scope--tools)
4. [Repository Structure](#4-repository-structure)
5. [Data Workflow](#5-data-workflow)
6. [Data Model & Schema](#6-data-model--schema)
7. [ERD - Entity Relationship Diagram](#7-erd--entity-relationship-diagram) *(SQL projects)*
8. [Analysis & Metrics](#8-analysis--metrics)
9. [Key Insights](#9-key-insights)
10. [Recommendations](#10-recommendations)
11. [Assumptions & Limitations](#11-assumptions--limitations)
12. [Future Enhancements](#12-future-enhancements)
13. [Deliverables](#13-deliverables)
14. [Author](#14-author)

---

## 1. Project Overview

This project examines historical e-commerce transactions to understand revenue, profitability, customer segments, product performance, markets, regions, shipping preferences, and monthly sales patterns.

| Total Sales | Total Profit | Distinct Orders | Average Discount |
| --- | --- | --- | --- |
| $12.64M | $1.47M | 25,029 | 14.29% |

The cleaned dataset contains 51,271 transaction rows across 22 fields, representing 25,029 distinct Order IDs. Total sales are $12,635,222.00, total recorded profit is $1,467,497.62, and the average discount is 14.29%.

The analysis indicates that APAC is the largest market by sales; Central is the largest region in the supplied regional grouping; Consumer is the largest customer segment; Technology contributes the highest category profit; and December is the strongest sales month.



**Context:** An e-commerce business with 25,029 orders across multiple markets, regions, and customer segments, but no clear view of what was driving profit or losses.

**Problem Statement:** Which products, regions, segments, and markets drive sales and profit, and which ones are losing money?.

**Approach:** Cleaned the data in Excel and Power Query, analyzed it with SQL queries, and built a 3-page interactive dashboard in Power BI.

**Outcome:** Found that APAC is the top market, Technology is the most profitable category, Consumer is the top segment, and December is the peak month — with total sales of $12.64M and profit of $1.47M

---

## 2. Objectives

The business needs a clearer view of sales performance and the factors influencing revenue and profitability.

- Identify the top products and categories driving sales and profit
- Determine which products, categories, and regions are loss-making
- Quantify total sales, total profit, and average discount by market, region, and segment
- Evaluate monthly sales trends and identify peak and low periods
- Build an interactive Power BI dashboard to present sales, profit, and customer insights.


- **Primary Objective:** Understand what drives sales and profit across products, regions, markets, and customer segments, and identify where the business is losing money.
- **Secondary Objective 1:** Identify the top-selling, most profitable, and loss-making products and categories.
- **Secondary Objective 2:**  Analyze sales by market, region, segment, and month to find trends, peak periods, and underperforming areas.
- **Secondary Objective 3:** Build an interactive Power BI dashboard that clearly presents sales, profit, and customer insights for decision-making.

> 💡 *Every analysis decision in this project traces back to one of these objectives.*

---

## 3. Project Scope & Tools

### Scope

| Dimension | Details |
|-----------|---------|
| **In Scope** |Transaction-level e-commerce sales data: 51,271 rows, 25,029 distinct orders, across 22 fields|
| **Out of Scope** |Forecasting, predictive modelling, marketing spend, customer demographics, and inventory data were not included|
| **Time Period** |2011 to 2014|
| **Granularity** |Transaction / line-item level, aggregated to order, product, customer, region, market, segment, and month level |

### Tools & Technologies

| Category | Tool(s) Used |
|----------|-------------|
| Data Storage |Excel workbook (.xlsx) / CSV, MySQL database dump |
| Data Processing |Microsoft Excel, Power Query |
| Analysis |SQL (MySQL), Excel PivotTables|
| Visualization |Excel charts, Power BI template (.pbit) |
| Version Control |Git / GitHub|
| Documentation |Documentation | Markdown (README.md)|

---

## 4. Repository Structure

```
ecommerce-sales-performance-analysis/
│
├── README.md
│
├── data/
│   ├── raw/                  # Original, unmodified source data
│   └── processed/            # Cleaned dataset - 51,271 rows, 25,029 orders
│
├── excel/
│   ├── cleaned_workbook.xlsx # Cleaned workbook + PivotTables
│   └── charts/               # Excel charts used in the report
│
├── sql/
│   └── database_dump.sql     # MySQL dump - table structure + records
│
├── powerbi/
│   └── dashboard_template.pbit # Power BI template (not a completed report)
│
└── docs/
    └── project_documentation.pdf # Full portfolio document

```
## 5. Data Workflow

1. **Source:**  Cleaned e-commerce transaction dataset — 51,271 rows, 22 fields, 2011 to 2014.
2. **Ingestion:**  Loaded into Microsoft Excel and Power Query for inspection and transformation. Data also stored in MySQL via the database dump.
3. **Cleaning:** Removed 54 exact duplicate occurrences from the original 51,325 records, leaving 51,271 records. Standardized column names and corrected data types for Order Date, Sales, and Profit. Retained 79 blank Customer Name values and 14 blank Profit values without guessing — they were not filled in.
4. **Transformation:** Added Order Month and Year fields for trend analysis. Kept the dataset at transaction / line-item level, and used distinct Order ID counts for order-volume reporting.
5. **Analysis:**  Built Excel PivotTables and charts for sales by market, region, segment, category, and month. Used SQL for querying and aggregating sales, profit, and customer performance.
6. **Output:** Excel charts, Power BI template (.pbit), project portfolio document, and this README.

---

## 6. Data Model & Schema

  ### Dataset / Table: cleaned_ecommerce_sales

| Field Name | Data Type | Description | Example Value |
| --- | --- | --- | --- |
| Order ID | Text | Unique identifier per order | CA-2011-100006 |
| Order Date | Date | Date the order was placed | 2011-01-03 |
| Customer Name | Text | Customer name | Tamara Chand |
| Market | Text | Market grouping | APAC |
| Region | Text | Region grouping | Central |
| Category | Text | Product category | Technology |
| Product Name | Text | Full product name | Canon imageCLASS Printer |
| Sales | Currency | Sales value as provided | 1299.99 |
| Profit | Currency | Profit as provided | 250.50 |
| Discount | Number | Discount rate applied | 0.15 |


### Row count (approx.): 51,271 rows
### Date range: 2011 - 2014
### Key join / relationship: No joins — single transaction table. Group by Order ID, Product, Customer, Market, Region, Segment, and Month.


## 7. ERD - Entity Relationship Diagram

### Option A - Embedded Image
![ERD Diagram](erd.png)
 "Three-table schema - orders, customers, and products joined on shared IDs."

---

### Option B - dbdiagram.io Schema Definition
```
Table sales {
  order_id varchar
  order_date date
  ship_date date
  ship_mode varchar
  customer_name varchar
  segment varchar
  state varchar
  country varchar
  market varchar
  region varchar
  product_id varchar
  category varchar
  sub_category varchar
  product_name varchar
  sales decimal
  quantity int
  discount decimal
  profit decimal
  shipping_cost decimal
  order_priority varchar
  year int
}
```
*Paste this into [dbdiagram.io](https://dbdiagram.io) to view the visual.*

---

### Option C - Mermaid Diagram *(renders on GitHub)*
````
mermaid
erDiagram
    SALES {
        varchar order_id
        date order_date
        date ship_date
        varchar ship_mode
        varchar customer_name
        varchar segment
        varchar market
        varchar region
        varchar product_id
        varchar category
        varchar sub_category
        varchar product_name
        decimal sales
        int quantity
        decimal discount
        decimal profit
        decimal shipping_cost
        int year
    }
    ```
    ---
## 8. Analysis & Metrics
<!--
 I measured performance at order-line level, then aggregated by region, market, segment, category, sub-category, product, customer, and month.

### Metric: Total Sales
Definition: SUM(sales) across all 51,271 cleaned records. Result: $12,635,222.00
Why It Matters: Shows overall revenue scale before costs.

### Metric: Total Profit
Definition: SUM(profit) across all records. Result: $1,467,497.61
Why It Matters: Shows what the business actually earned. High sales with low profit signals discount or shipping problems.

### Metric: Profit Margin
Definition: Total Profit / Total Sales. Result: ~11.6%
Why It Matters: Allows fair comparison between categories. Technology and Furniture can have similar sales but very different margins.

### Metric: Average Discount
Definition: AVG(discount). Result: 14%
Why It Matters: Tests whether discounting is driving profit loss, especially in Furniture (Tables and Bookcases).

### Metric: Total Orders
Definition: COUNT(DISTINCT order_id). Result: ~25K unique orders from 51,271 line items.
Why It Matters: One order can contain multiple products, so counting rows would overstate orders.

### Metric: Negative Profit Orders
Definition: Records where profit < 0, grouped by product and sub-category.
Why It Matters: Identifies loss-making products to reprice, discount less, or discontinue.-->

### Analytical Approach

This was exploratory analysis, not hypothesis testing.

I started with 10 business questions from the brief, then worked in three stages:

1. Excel / Power Query - Clean and explore: Inspected 51,325 records, removed 54 exact duplicates, retained 79 records with missing customer names to preserve sales, corrected data types, and used Pivot Tables for first totals.

2. SQL - Aggregate and rank: Imported the cleaned data and queried top products, top customers, region/market revenue, category profit, negative-profit orders, ship mode usage, and monthly trend.

3. Power BI - Visualize and validate: Built a 3-page dashboard (Executive Overview, Sales Analysis, Products & Customer Insight) with Region, Year, and Category slicers to check that SQL totals matched visual totals: $12.64M sales, $1.47M profit, 14% average discount.

Patterns that emerged during exploration, such as Furniture's low profit despite high sales and the July sales dip, were then investigated by sub-category, discount, and shipping cost.

### Key Metrics Defined

| Metric | Plain-Language Definition | Why It Matters |
| --- | --- | --- |
| Total Sales | Sum of sales across all 51,271 cleaned records, $12,635,222.00 | Shows overall revenue scale |
| Total Profit | Sum of profit across all records, $1,467,497.61 | Shows what the business actually earned |
| Profit Margin | Total profit divided by total sales, about 11.6% | Compares profitability fairly across categories |
| Average Discount | Average discount across all records, 14% | Checks if discounting is causing profit loss |
| Total Orders | Count of distinct order IDs, about 25K unique orders | Avoids overcounting multi-product orders |

### Methods Used

- Descriptive aggregation: Totals, averages, and counts for sales, profit, and discount
- Ranking analysis: Top 5 and top 10 products and customers, and top loss-making products
- Trend analysis: Monthly sales trend to identify the July dip and November to December peak
- Segmentation: Group comparison by region, market, segment, category, and sub-category
- Loss analysis: Filtering orders with negative profit by product, discount, and shipping cost.

---

## 9. Key Insights
<!--
 1. Profit is concentrated in Technology, not spread evenly.
The business made $12.64M in sales and $1.47M in profit, about 11.6% margin. Technology is the most profitable category, led by Copiers, Phones, and Storage. Labels and Fasteners contribute almost nothing. This means growth should come from protecting Technology, not pushing every category equally.

2. Furniture sells, but discounts and shipping erase the profit.
Furniture has high sales but the lowest profit, especially Tables and Bookcases. The problem is not demand, it is pricing: high discounts plus high shipping costs. Selling more Furniture at current discounts will grow revenue without growing profit.

3. APAC, Central, and South drive revenue. Canada and Caribbean lag.
APAC is the highest-revenue market, followed by EU and US. By region, Central and South are strongest, while Canada and Caribbean underperform. This points to where stock, marketing, and faster delivery will have the highest return.

4. Consumer customers carry the business.
Consumer segment is 52% of sales, Corporate is 30%, and Home Office is only 18%. A drop in Consumer demand would hurt total sales far more than a drop in Home Office.

5. A few products and customers matter disproportionately.
Canon imageCLASS and smart phones from Motorola and Cisco drive much of the product profit. Tamara Chand is the top customer at over $30K, followed by Christopher Conant and Raymond Buch. Losing a top customer or stocking out of a top product is a material risk.

6. Sales are seasonal, with a July dip and a year-end peak.
Sales start low in January, dip to about $0.66M in July, then rise to over $1.0M in November to December. Inventory and marketing need to be planned before October, not during the peak.

7. Customers choose cheap delivery over fast delivery.
Standard Class is used in about 60% of orders. First Class and Same Day are least used. Speed is not the main buying driver, price is.
-->
---

## 10. Recommendations

*Priority: High*
Recommendation: Reduce discounts and review shipping costs on Furniture, starting with Tables and Bookcases. Set a maximum discount limit and test higher prices before running promotions.
Based On: Insight 2 - Furniture has high sales but low profit due to discounts and shipping
Owner: Pricing / Sales team

Priority: High
Recommendation: Protect Technology stock, especially Copiers and Phones, in APAC, Central, and South. Prioritize inventory and targeted Consumer promotions in those regions first.
Based On: Insight 1 and Insight 3 - Technology drives profit and APAC, Central, and South drive revenue
Owner: Inventory / Marketing team

Priority: Medium
Recommendation: Plan inventory and marketing in October for the November to December peak, and run a mid-year promotion to reduce the July dip.
Based On: Insight 6 - Sales dip to about $0.66M in July and peak above $1.0M at year-end
Owner: Marketing / Operations team

Priority: Medium
Give loyalty offers and priority service to top customers such as Tamara Chand, Christopher Conant, and Raymond Buch, and monitor stock for top products such as Canon imageCLASS.
Based On: Insight 5 - Profit is concentrated in a few products and customers
Owner: Customer Success / Sales team

Priority: Low
Recommendation: Keep Standard Class as the default shipping option and investigate Canada, Caribbean, and Home Office before increasing spend there.
Based On: Insight 7 and Insight 3 - About 60% of orders use Standard Class, and Canada and Caribbean underperform
Owner: Operations / Regional Sales team



## 11. Assumptions & Limitations


### Assumptions
- The 51,271 cleaned records are complete and accurate after removing 54 exact duplicates. No validation was performed against source system record counts, so missing transactions from any region or market would not be detected.

- Sales and profit values in the dataset are correct as provided. Unit price and product cost were not in the dataset, so sales and profit could not be recalculated from quantity.

### Limitations
- 79 records have missing customer names. I retained them to preserve sales and profit totals, but customer-level rankings, including top customers, may be understated if those records belong to existing customers.

- This is a single flat table with no customer ID, returns data, or marketing spend. I cannot distinguish repeat customers with the same name, analyse returns or refunds, or calculate customer acquisition cost or true net profit after marketing.

- The analysis is descriptive and exploratory. It shows that Furniture profit is low alongside high discounts and shipping costs, but it does not prove causation. A pricing test would be needed to confirm that reducing discounts increases profit without reducing sales volume.

## 12. Future Enhancements

- Automate the cleaning steps in Power Query or Python so duplicate checks, missing customer name flags, and data type corrections run the same way on each new monthly export, replacing manual Excel filtering.

- Add returns and refund data, which was unavailable in this dataset, to calculate true net sales and profit by category. This is especially important for Furniture, where returns could make profitability worse than reported.

- Build a discount threshold analysis for Tables and Bookcases to find the discount level where profit turns negative, then test a discount cap in one region before applying it everywhere.

- Add customer ID and order history to move from top customer ranking to repeat purchase and retention analysis, and to resolve the 79 records with missing customer names.

- Create a monthly forecast using the seasonal pattern found in this analysis to plan stock for the July dip and November to December peak.

---

## 13. Deliverables

| Deliverable | Description | Location |
| --- | --- | --- |
| Cleaned Dataset | 51,271 records after removing 54 duplicates, with corrected data types | data/sales_cleaned.xlsx |
| Excel Analysis | Pivot Tables and charts for sales by region, profit by category, sales by segment, and monthly trend | excel/sales_analysis.xlsx |
| SQL Queries | Queries for top products, top customers, region and market revenue, negative profit orders, and ship mode analysis | sql/sales_queries.sql |
| Power BI Dashboard | 3-page dashboard: Executive Overview, Sales Analysis, and Products & Customer Insight | powerbi/sales_dashboard.pbix |
| Project Documentation | Business problem, cleaning log, findings, recommendations, and limitations | README.md |

---

## 14. Author

*Sylvanus Akong*
Data Analyst | Excel, SQL, Power BI

- 🔗 https://www.linkedin.com/in/sylvanus-akong-7b735a296/
- 💼 https://sylvanus-analytics.my.canva.site/sylvanus-analytics-portfolio
- 📧 akongsylvanus@gmail.com

---

Last updated: December 2026
