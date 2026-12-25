# Olist E-commerce Business Analysis – Project Notes

## Project Objective
Perform end-to-end business analytics on a real-world multi-table e-commerce dataset to extract actionable insights related to revenue, customers, delivery performance, and sellers.

## Data Modeling Approach

### Revenue Foundation
- Aggregated order items to calculate revenue per order
- Created orders_revenue table and merged it with the orders table
- Calculated Total Revenue, Total Orders, and Average Order Value (AOV)

### Time-Based Analysis
- Built monthly revenue trend table
- Calculated month-over-month growth rates
- Identified seasonality patterns

### Geographical Analysis
- Calculated revenue, order volume, and AOV by state
- Identified São Paulo as the dominant revenue-generating state

### Category Analysis
- Calculated revenue, order volume, and AOV by product category
- Identified top revenue-generating categories and revenue concentration

### Customer Behavior & RFM
- Created customer summary table (orders, revenue, first/last order date)
- Calculated Average Orders per Customer (1.03) and Repeat Customer Rate (3%)
- Built RFM table and segmented customers into:
  - Lost
  - At Risk
  - New Customer
  - Loyal
  - Champion

### Delivery & Logistics
- Calculated delivery days and delay days
- Measured late delivery percentage
- Analyzed delivery performance by state
- Found strong negative correlation (-0.94) between late delivery and review score

### Seller Marketplace Analysis
- Analyzed seller revenue concentration (Pareto analysis)
- Calculated average revenue per seller and performance by state/category
- Tracked active seller count and revenue trend over time

## Key Business Insights
- Marketplace shows strong acquisition but very weak retention
- Revenue is moderately concentrated among top product categories
- Delivery performance has a direct and strong impact on customer satisfaction
- Seller revenue follows a clear Pareto distribution
- São Paulo dominates both in order volume and seller density

## Technical Learnings
- Multi-table joins and relational data modeling
- Aggregation logic for business KPIs
- Time-series grouping and growth calculation
- RFM segmentation implementation
- Business-focused analytical storytelling