# Olist E-commerce Business Analysis

## Project Overview
This project performs end-to-end business analytics on the Brazilian E-commerce Public Dataset by Olist.  
It simulates a production-level data analytics workflow using a multi-table relational dataset to extract actionable business insights related to revenue, customers, delivery performance, and sellers.

## Business Questions
- How is revenue trending over time?
- Which states and product categories generate the most revenue?
- What is the customer repeat purchase behavior?
- How efficient is the delivery performance?
- How concentrated is revenue among sellers?

## Dataset Information
**Source:** Brazilian E-commerce Public Dataset by Olist (Kaggle)  
**Type:** Multi-table relational dataset  

**Core Tables Used:**
- orders
- order_items
- order_payments
- customers
- sellers
- products
- geolocation
- product category translation

## Key Business Metrics
- Total Revenue: R$ 13,591,643.70
- Total Orders: 99,441
- Average Order Value (AOV): R$ 136.68
- Average Orders per Customer: 1.03
- Repeat Customer Rate: 3%

## Key Insights

### Revenue & Sales Trends
- Steady revenue growth from late 2016 to mid-2018
- Highest revenue month: November 2017
- Sharp drop after August 2018 (likely incomplete data)

### Geographical Performance
- São Paulo (SP) is the dominant revenue-generating state
- Revenue concentration in SP is primarily volume-driven

### Product Category Insights
- Top revenue categories: Health & Beauty, Watches & Gifts, Bed & Bath
- Top 10 categories contribute approximately 63% of total revenue
- High-AOV categories show premium segment behavior

### Customer Behavior (RFM Analysis)
- Very low repeat purchase rate (3%)
- Majority of customers fall into the “Lost” segment
- Extremely small base of Loyal and Champion customers
- Marketplace is heavily acquisition-driven with weak retention

### Delivery & Logistics
- Strong negative correlation (-0.94) between late delivery and review score
- Late deliveries significantly reduce customer satisfaction
- Delivery performance varies notably across states

### Seller Marketplace Dynamics
- Strong Pareto distribution: Top 18% of sellers generate 80% of revenue
- Top 5% of sellers generate approximately 53% of total revenue
- São Paulo has the highest seller density and revenue share

## Project Structure
03-olist-ecommerce-analysis/

├── data/
│   ├── raw/
│   └── processed/
├── images/
├── scripts/
├── notes.md
├── README.md
└── requirements.txt


## Skills Demonstrated
- Multi-table data modeling and joins
- Revenue and KPI calculation from transactional data
- Time-series aggregation and trend analysis
- RFM customer segmentation
- Delivery performance analysis
- Seller concentration and Pareto analysis
- Business-oriented insight generation
- Structured documentation of analytical findings

## Author
**Bhola Bahadur Basnet**  
Python Data Analyst | Data Cleaning, EDA & Visualization