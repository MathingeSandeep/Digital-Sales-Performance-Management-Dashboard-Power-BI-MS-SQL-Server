# 💻 Digital Sales Performance Management

## Digital Sales Power BI Dashboard

This project presents an end-to-end Power BI data analysis of digital sales transactions to evaluate performance trends, profitability, and customer behavior. The goal is to compare Year-to-Date (YTD) and Year-on-Year (YoY) sales and profit growth across categories, regions, and shipping types to identify strategic opportunities for improvement.

## Tools & Technologies Used

- **Power BI Desktop** – Visualization and dashboard development

- **Power Query Editor** – Data cleaning and transformation

- **MS SQL Server** – Data querying and aggregation

- **Excel** (CSV) – Base source for raw sales transactions

- **DAX** (Data Analysis Expressions) – YTD, PYTD, and YoY performance calculations

## Dataset Description

- Contains detailed sales data from a simulated digital e-commerce platform, including:

- Order Date, Product Name, and Category

- Sales, Profit, and Quantity per order

- Shipping Type and Customer Segment

- Customer Region and State

### Steps Followed

### 1. Data Collection

- Imported transaction-level e-commerce data from CSV format into MS SQL Server.

- Validated column data types and ensured consistent date formatting for YTD analysis.

### 2. Data Transformation & Cleaning

- Aggregated sales and profit values by category, region, and shipment type using SQL.

- Used CTEs and window functions to calculate YTD, PYTD, and YoY growth metrics.

- Verified totals and null-handling in profit and quantity fields.

### 3. Data Import into Power BI

- Connected SQL Server to Power BI through a live connection.

- Built data model with relational mapping between orders, products, and geography tables.

- Used DAX to create KPIs (YTD Sales, YTD Profit, YTD Quantity, Profit Margin).

### 4. Dashboard Creation

- Developed an interactive Power BI report featuring:

- KPI summary for YTD Sales, Profit, Quantity, and Profit Margin

- YoY performance comparison with arrows for increase/decrease trends

- Regional, category, and shipping-level breakdowns

- Top and bottom product performance tables

## Dashboard Overview

### Objective:

Assess overall digital sales performance and profitability while identifying top-performing products and underperforming regions for operational improvement.

### KPIs & Metrics:

- **YTD Sales:** $11.53M (▼ -0.83%)

- **YTD Profit:** $1.34M (▲ +4.50%)

- **YTD Quantity:** 107.2K (▼ -7.29%)

- **Profit Margin:** 11.58% (▲ +5.37%)

###  Key Visuals:

- **Sales by Category:** Furniture ($2.52M), Office Supplies ($6.92M), Technology ($2.10M)

- YTD vs PYTD comparison by category with trend arrows

- **YTD Sales by Region:** West (32.22%), East (28.42%), South (23.19%), Central (16.17%)

- **YTD Sales by Shipment Type:** Standard (60.5%), Second Class (19.2%), First Class (15.1%), Same Day (5.2%)

- **Top 5 Products:** Staple Envelope ($57K), Staples ($52K), Easy-Staple Paper ($47K)

- **Bottom 5 Products:** Eldon Jumbo ProFile ($0.38K), Xerox Blank Paper ($0.23K)

## Key Insights

- **Profit Growth Despite Sales Decline:** A 4.5% increase in profit and 5.37% improvement in margin despite a small sales drop (-0.83%) suggests better pricing and cost optimization.

- **Category Performance:** Office Supplies led sales volume but experienced a minor YoY dip (-1.22%), while Furniture showed slight growth.

- **Regional Concentration:** West and East regions contributed over 60% of total revenue — focus required on improving Central and South regions.

- **Shipping Behavior:** Standard Class is dominant, indicating customer preference for low-cost shipping options.

- **Product Mix:** High-performing stationery and office items boosted sales consistency, while certain tech products showed minimal contribution.

## Screenshot

### Digital Sales Performance Dashboard

<img width="1803" height="1016" alt="Digital Sales Performance Dashboard" src="https://github.com/user-attachments/assets/ceec8810-a03c-4a15-b47f-4fdf81e46077" />



