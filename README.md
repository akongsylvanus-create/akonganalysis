# [E-Commerce Sales Performance Analysis]
> *I analyzed 25,029 e-commerce orders to find which products, regions, and customer segments drive profit, and built Excel, SQL, and Power BI dashboards to help the business focus on profitable products and fix loss-making ones.*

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
### *(Primarily for SQL Projects - remove this section if not applicable)*

<!--
  An ERD shows how your tables connect to each other visually.
  It is the fastest way for a reviewer to understand the data structure
  of a SQL project without reading every query.

  HOW TO INCLUDE YOUR ERD:
  Option A - Image embed (most common):
    Export your ERD from dbdiagram.io, DBeaver, Lucidchart, or similar.
    Save to /visuals/erd.png and reference it below.

  Option B - dbdiagram.io code block (version-controllable):
    Paste your schema definition code directly in the fenced block below.
    Anyone can paste it into dbdiagram.io to regenerate the visual.

  Option C - Mermaid diagram (renders natively in GitHub):
    Use the mermaid code block syntax below.
    GitHub will render this as a diagram automatically.

  PICK ONE. Don't use all three. Delete the options you don't use.
-->

### Option A - Embedded Image
![ERD Diagram](visuals/erd.png)
*[Brief caption: e.g., "Three-table schema - orders, customers, and products joined on shared IDs."]*

---

### Option B - dbdiagram.io Schema Definition
```
Table orders {
  order_id    int     [pk]
  customer_id int     [ref: > customers.customer_id]
  product_id  int     [ref: > products.product_id]
  order_date  date
  amount      float
}

Table customers {
  customer_id int  [pk]
  region_code string
  signup_date date
}

Table products {
  product_id   int    [pk]
  category     string
  unit_price   float
}
```
*Paste this into [dbdiagram.io](https://dbdiagram.io) to view the visual.*

---

### Option C - Mermaid Diagram *(renders on GitHub)*
```mermaid
erDiagram
    ORDERS {
        int order_id PK
        int customer_id FK
        int product_id FK
        date order_date
        float amount
    }
    CUSTOMERS {
        int customer_id PK
        string region_code
        date signup_date
    }
    PRODUCTS {
        int product_id PK
        string category
        float unit_price
    }
    ORDERS ||--o{ CUSTOMERS : "placed by"
    ORDERS ||--o{ PRODUCTS : "contains"
```

---

**Table Relationships Summary:**

| Relationship | Join Key | Type |
|-------------|----------|------|
| `orders` → `customers` | `customer_id` | Many-to-One |
| `orders` → `products` | `product_id` | Many-to-One |
| [Add rows as needed] | | |

---

## 8. Analysis & Metrics

<!--
  Explain what you measured and how - before you share what you found.

  WHAT GOOD LOOKS LIKE:
  Metric: "Customer Return Rate"
  Definition: "Number of transactions flagged as returns divided by total
               transactions, calculated at product-category and regional grain."
  Why It Matters: "Return rate - not sales volume - was hypothesised to
                  explain regional revenue gaps. This metric tests that hypothesis."

  WHAT TO AVOID:
  ❌ Defining a metric only in code: SUM(returns) / COUNT(transaction_id)
     That's an implementation. Write the plain-language definition here.
     Both belong in your project - the definition in the README,
     the implementation in the code.
-->

### Analytical Approach

[Describe how you approached the analysis. Were you exploring patterns? Testing a hypothesis? Building and validating a pipeline? Be honest about your method - exploratory work is valid, just call it that.]

### Key Metrics Defined

| Metric | Plain-Language Definition | Why It Matters |
|--------|--------------------------|----------------|
| `[Metric 1]` | [What it measures, in one sentence] | [What decision or question it answers] |
| `[Metric 2]` | [What it measures, in one sentence] | [What decision or question it answers] |
| `[Metric 3]` | [What it measures, in one sentence] | [What decision or question it answers] |

### Methods Used

- [e.g., Descriptive statistics - distribution, central tendency, outlier detection]
- [e.g., Trend analysis across [time period]]
- [e.g., Segmentation / group comparison by [dimension]]
- [e.g., Correlation analysis between [variable A] and [variable B]]
- [e.g., SQL window functions for [specific aggregation]]
- [e.g., Custom aggregation or transformation logic in [tool]]

---

## 9. Key Insights

<!--
  Findings + implications. Not just what happened - what it means.

  WHAT GOOD LOOKS LIKE:
  ✅ "Return rates, not sales volume, explain Region A's underperformance.
      Region A's return rate on home goods was 34% - more than double the
      company average. Revenue was not lost at the point of sale; it was
      lost post-sale through refunds. This points to a fulfilment or
      product quality issue specific to that region, not a demand problem."

  WHAT TO AVOID:
  ❌ "Region A had lower revenue than other regions in Q4."
     (That's an observation. It describes what happened.
      An insight says what it means and where to look next.)

  Aim for 3–6 insights. Quality over quantity.
-->

**Insight 1: [Short descriptive headline]**
[What you found + what it suggests. One short paragraph.]

**Insight 2: [Short descriptive headline]**
[What you found + what it suggests.]

**Insight 3: [Short descriptive headline]**
[What you found + what it suggests.]

**Insight 4 (if applicable): [Short descriptive headline]**
[What you found + what it suggests.]

---

## 10. Recommendations

<!--
  Action-oriented. Addressed to a real audience.
  Tied explicitly to the insight that supports each one.

  WHAT GOOD LOOKS LIKE:
  Priority: High
  Recommendation: "Conduct a fulfilment audit for home goods deliveries
                   in Region A - specifically investigating whether returns
                   correlate with a particular warehouse, carrier, or SKU batch."
  Based On: Insight 1 - return rate anomaly in Region A
  Owner: Operations / Supply Chain team

  WHAT TO AVOID:
  ❌ "Improve the return rate."
     (Not actionable. Doesn't say who, how, or where to start.)
  ❌ "Further analysis is needed."
     (This is a placeholder, not a recommendation.)
-->

| Priority | Recommendation | Based On | Suggested Owner |
|----------|---------------|----------|-----------------|
| High | [Specific, actionable step] | [Insight it comes from] | [Who should act] |
| Medium | [Specific, actionable step] | [Insight it comes from] | [Who should act] |
| Low | [Exploratory or longer-term suggestion] | [Insight it comes from] | [Who should act] |

---

## 11. Assumptions & Limitations

<!--
  WHAT GOOD LOOKS LIKE:
  Assumption: "Transaction records were assumed to be complete for all five regions.
               No validation was performed against source system record counts."
  Limitation: "The analysis cannot distinguish between returns initiated by
               the customer vs. returns initiated by the business (e.g., recalls).
               If business-initiated returns are concentrated in Region A, the
               return rate finding may reflect a policy decision, not a quality issue."

  WHAT TO AVOID:
  ❌ Leaving this section blank or writing "None known."
     Every project has limitations. Documenting them is a sign of
     analytical maturity - not a confession of failure.
-->

### Assumptions
- [What did you treat as true without being able to verify?]
- [What simplifications did you make for scope or feasibility?]
- [What domain rules or definitions did you accept as given?]

### Limitations
- [What gaps exist in the data?]
- [What analysis was out of scope but could affect interpretation?]
- [What would a more rigorous version of this project include?]
- [Are there known biases in the data source or collection method?]

> *The goal here is pre-emptive Q&A. What would a thoughtful skeptic push back on? Document the answer here, before they ask.*

---

## 12. Future Enhancements

<!--
  WHAT GOOD LOOKS LIKE:
  ✅ "Automate the monthly data pull from the POS export folder using
      a scheduled Python script, replacing the current manual process."
  ✅ "Expand the return rate analysis to include carrier-level data,
      which was unavailable in this dataset but exists in the logistics system."

  WHAT TO AVOID:
  ❌ "Add a machine learning model."
     (Vague, and disconnected from the actual findings of this project.)
  ❌ Listing aspirational features that don't follow logically from the work.
-->

- [ ] [Enhancement 1 - specific and traceable to a real gap in this project]
- [ ] [Enhancement 2]
- [ ] [Enhancement 3]
- [ ] [Enhancement 4]

---

## 13. Deliverables

| Deliverable | Description | Location |
|-------------|-------------|----------|
| [Name] | [What it contains] | [`/path/to/file`] |
| [Name] | [What it contains] | [`/path/to/file`] |
| [Name] | [What it contains] | [`/path/to/file`] |

---

## 14. Author

**[Your Name]**
[Your role or title - current or target]

- 🔗 [LinkedIn URL]
- 💼 [Portfolio or GitHub profile URL]
- 📧 [Email - optional]

---

*Last updated: [Month YYYY]*
*If this template helped you, consider starring the repository.*
