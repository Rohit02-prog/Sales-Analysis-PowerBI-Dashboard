# Sales Analysis Dashboard (Power BI)

An interactive end-to-end Power BI dashboard built to analyze sales performance, profitability, order volume, and regional/category drivers using relational order data (`ListOfOrders` and `OrderBreakdown`).

## Dashboard Preview

### 1. Executive Sales Overview
[images/dashboard_overview.png]

### 2. Interactive Root-Cause Analysis (Decomposition Tree)
[images/decomposition_tree.png]

## Business Objective
Enable stakeholders to monitor overall sales and profit health, compare performance across customer segments, shipping modes, and regions, and drill down into key revenue drivers without manual spreadsheet reporting.

## Data Model
- **Tables**: `ListOfOrders` (order-level metadata: `Order ID`, `Ship Date`, `Ship Mode`, `Segment`, `Country`, `State`, `Region`) and `OrderBreakdown` (line-item metrics: `Category`, `Sub-Category`, `Sales`, `Profit`, `Quantity`).
- **Relationship**: One-to-many (`1:*`) join on `Order ID`.

[images/data_model.png]

## Key Features & Visuals
- **Executive KPIs**: Total Sales (`[e.g., $X.XXM]`), Total Profit (`[e.g., $XXXK]`), Total Orders (`[e.g., X,XXX]`), and Total Quantity (`[e.g., XX,XXX]`).
- **Dynamic Slicers**: Cross-filtering by `Segment`, `Region`, and `Ship Mode`.
- **Multi-Dimensional Analysis**:
  - Sales trend over time by `Ship Date` hierarchy (Year → Quarter → Month → Day) and `Segment`
  - Geographic sales distribution by `State` and `Category`
  - Category & Sub-Category breakdown (100% Stacked Column, Funnel, Donut, and Treemap)
  - Sales by `Ship Mode` and `Region`
- **AI Drill-Down Page**: Dedicated **Decomposition Tree** page explaining `Sum of Sales` across `Region`, `Category`, and `Segment`, linked with page navigation buttons.

## Key Business Insights
- **Top Performing Segment**: `[e.g., Consumer segment drove XX% of total sales]`
- **Category & Sub-Category Drivers**: `[e.g., Technology led profit margins, while Furniture had high sales but lower profit]`
- **Shipping & Regional Trends**: `[e.g., Standard Class accounted for XX% of orders; West region led overall revenue]`
- **Recommendation**: `[e.g., Optimize discount strategy in low-margin sub-categories and focus marketing on top-performing regions]`

## Tools & Skills Demonstrated
- **Power BI Desktop**: Data modeling, interactive dashboards, page navigation buttons, Decomposition Tree
- **Data Analysis**: KPI tracking, trend analysis, geographic & category segmentation

## How to Use
1. Download `Sales_Analysis_Dashboard.pbix` from this repository.
2. Open it in **Power BI Desktop** (free from Microsoft).
3. Use the `Segment`, `Region`, and `Ship Mode` slicers to filter visuals, and click the navigation button to explore the Decomposition Tree.
