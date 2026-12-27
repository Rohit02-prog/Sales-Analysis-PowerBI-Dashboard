# Sales Analysis Dashboard (Power BI)

An interactive end-to-end Power BI dashboard analyzing 4 years of European retail sales data (2011–2014) across **4,117 orders** and **8,047 line items**, uncovering revenue drivers, profit margins, regional performance, and root-cause breakdowns using relational data (`ListOfOrders` and `OrderBreakdown`).

## Dashboard Preview

### 1. Executive Sales Overview
<img src="Images/dashboard_overview.png" width="100%" />

### 2. Interactive Root-Cause Analysis (Decomposition Tree)
<img src="Images/decomposition_tree.png" width="100%" />

### 3. Interactive Demo
<img src="Images/demo.gif" width="100%" />

## Business Objective
Enable business stakeholders to monitor sales and profitability at a glance, compare performance across customer segments, shipping modes, and regions, and perform self-service root-cause drill-downs without manual spreadsheet reporting.

## Data Model
- **Tables**:
  - `ListOfOrders` (4,117 rows): Order-level metadata (`Order ID`, `Order Date`, `Ship Date`, `Ship Mode`, `Customer Name`, `Segment`, `Country`, `State`, `City`, `Region`, `lat`, `lon`).
  - `OrderBreakdown` (8,047 rows): Line-item metrics (`Order ID`, `Product Name`, `Category`, `Sub-Category`, `Sales`, `Profit`, `Quantity`, `Discount`).
- **Relationship**: One-to-many (`1:*`) join on `Order ID`.

<img src="Images/data_model.png" alt="Data Model" width="100%" />

## Key Performance Indicators (KPIs)
- **Total Sales**: 2.35M (`2,348,482`)
- **Total Profit**: 283.2K (`283,240`) — **12.1% Overall Profit Margin**
- **Total Orders**: `4,117`
- **Total Quantity Sold**: `30,354` units

## Key Features & Visuals
- **Dynamic Slicers**: Interactive cross-filtering by `Segment`, `Region`, and `Ship Mode`.
- **Multi-Dimensional Analysis**:
  - Monthly sales trend by `Segment`
  - Geographic sales distribution by `State` and `Category`
  - Category & Sub-Category breakdown (100% Stacked Column, Funnel, Donut, and Treemap)
  - Sales by `Ship Mode` and `Region`
- **AI Drill-Down Page**: Dedicated **Decomposition Tree** page explaining `Sum of Sales` across `Region`, `Category`, and `Segment`, connected via page navigation buttons.

## Key Business Insights
- **Regional Dominance**: The **Central** region generated **56.0%** of total revenue (`1.32M`), more than South (`517K`, 22.0%) and North (`516K`, 22.0%) combined. Top countries by sales were **France** (`610K`), **Germany** (`489K`), and the **United Kingdom** (`420K`).
- **Top Customer Segment**: **Consumer** led with **52.6%** of total sales (`1.24M`), followed by Corporate (`738K`, 31.4%) and Home Office (`374K`, 15.9%).
- **Category Profitability Gap**: **Technology** led revenue (`886K`, 37.7%), while **Office Supplies** achieved the highest profit (`125K`, **15.2% margin**) and highest unit volume (`19,902` units). **Furniture** trailed with only a **7.8% margin**.
- **Loss-Making Sub-Category Alert**: While **Bookcases** (`294K` sales, `43.7K` profit) and **Copiers** (`290K` sales, `42.8K` profit) drove top results, **Tables** generated a net loss of **`-20,731`** on `89.5K` in sales.
- **Shipping Preference**: **Economy** shipping accounted for **60.2%** of total sales (`1.41M`), followed by Economy Plus (20.6%), Priority (13.6%), and Immediate (5.6%).
- **Actionable Recommendation**: Audit discounting and shipping costs on **Tables** to stop margin leakage, and prioritize promotional campaigns in high-margin **Office Supplies** and **Technology** across the Central region.

## Tools & Skills Demonstrated
- **Power BI Desktop**: Relational data modeling (`1:*`), interactive KPI dashboards, custom slicers, page navigation buttons, Decomposition Tree (AI visual)
- **Data Analysis**: Profitability & margin analysis, regional/segment breakdown, root-cause exploration

## How to Use
1. Download `Sales_Analysis_Dashboard.pbix` from this repository (raw dataset is available in `Data/sales_dataset.xlsx`).
2. Open the `.pbix` file in **Power BI Desktop**.
3. Use the `Segment`, `Region`, and `Ship Mode` slicers to filter visuals, and click the top-right arrow button to explore the Decomposition Tree page.
