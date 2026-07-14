# Brazilian Marketplace Sales & Logistics Analytics

## Project Overview

This project is an end-to-end Power BI portfolio project focused on analyzing sales, customers, payments, logistics performance and customer satisfaction for a Brazilian e-commerce marketplace.

The goal was to build a professional business intelligence solution that transforms raw transactional data into executive dashboards, business KPIs and actionable insights.

The report includes multiple analytical views:

- Executive Overview
- Sales Performance
- Customer Analytics
- Logistics Performance
- Key Insights

---

## Business Problem

A marketplace company needs to monitor its commercial and operational performance across different business areas.

The available data includes orders, customers, sellers, products, payments, delivery dates and customer reviews. However, without a centralized analytical model, it is difficult to answer key business questions such as:

- How much revenue is the marketplace generating?
- Which product categories drive the most revenue?
- Which customer states concentrate most sales and customers?
- What is the average order value?
- How many customers purchase more than once?
- What percentage of delivered orders arrive late?
- Which regions have longer delivery times?
- Do delivery delays affect customer satisfaction?

This Power BI solution was designed to answer these questions through a structured data model, DAX measures and interactive dashboards.

---

## Dataset

The project uses the **Brazilian E-Commerce Public Dataset by Olist**, a public dataset containing marketplace order data from Brazil.

The dataset includes information about:

- Orders
- Order items
- Customers
- Sellers
- Products
- Payments
- Reviews
- Delivery timestamps
- Product category translations

The original data consists of multiple CSV files that simulate a relational marketplace database.

---

## Tools Used

- **Power BI Desktop**
- **Power Query**
- **DAX**
- **Data Modeling**
- **Markdown**
- **GitHub**

---

## Data Model

The project uses a dimensional modeling approach with fact and dimension tables.

### Fact Tables

- `fact_orders`
- `fact_order_items`
- `fact_payments`
- `fact_reviews`

### Dimension Tables

- `dim_customers`
- `dim_products`
- `dim_sellers`
- `dim_date`
- `dim_category_translation`

### Main Relationships

- `dim_customers[customer_id]` → `fact_orders[customer_id]`
- `fact_orders[order_id]` → `fact_order_items[order_id]`
- `fact_orders[order_id]` → `fact_payments[order_id]`
- `fact_orders[order_id]` → `fact_reviews[order_id]`
- `dim_products[product_id]` → `fact_order_items[product_id]`
- `dim_sellers[seller_id]` → `fact_order_items[seller_id]`
- `dim_date[Date]` → `fact_orders[order_purchase_date]`

The model was designed to avoid metric inflation caused by incorrect many-to-many joins or uncontrolled table merges.

---

## Dashboard Pages

### 1. Home

Landing page with navigation buttons to the main report sections.

![Home](images/home.png)

---

### 2. Executive Overview

This page provides a high-level summary of marketplace performance, including revenue, orders, customers, average order value, review score and late delivery rate.

Key visuals include:

- Monthly revenue and orders trend
- Revenue by product category
- Revenue by customer state
- Orders by status
- Category performance summary

![Executive Overview](images/executive_overview.png)

---

### 3. Sales Performance

This page focuses on commercial performance and revenue drivers.

Key visuals include:

- Revenue and average order value trend
- Revenue by product category
- Revenue share by product category
- Payment value by payment type
- Top 10 category performance table

![Sales Performance](images/sales_performance.png)

---

### 4. Customer Analytics

This page analyzes customer behavior, geographic concentration and customer recurrence.

Key visuals include:

- Total customers
- Repeat customers
- One-time customers
- Repeat customer rate
- Revenue and customers by state
- Revenue vs customers by state
- Customer recurrence analysis

![Customer Analytics](images/customer_analytics.png)

---

### 5. Logistics Performance

This page analyzes delivery performance and logistics efficiency.

Key visuals include:

- Delivered orders
- Late orders
- Late delivery rate
- On-time delivery rate
- Average delivery days
- Average delay days
- Late delivery rate by customer state
- Average delivery days by customer state
- Review score by delivery performance bucket
- Seller logistics performance by state

![Logistics Performance](images/logistics_performance.png)

---

### 6. Key Insights

This page summarizes the main findings from the analysis.

![Key Insights](images/key_insights.png)

---

## Key KPIs

| KPI | Description |
|---|---|
| Total Revenue | Total revenue calculated from order item prices |
| Total Orders | Number of unique orders |
| Total Customers | Number of unique customers |
| Average Order Value | Revenue divided by total orders |
| Average Item Price | Revenue divided by total order items |
| Total Payment Value | Total value paid by customers |
| Average Review Score | Average customer review score |
| Delivered Orders | Delivered orders with valid delivery information |
| Late Orders | Delivered orders that arrived after the estimated delivery date |
| Late Delivery Rate | Percentage of delivered orders that arrived late |
| On-Time Delivery Rate | Percentage of delivered orders delivered on time or early |
| Repeat Customer Rate | Percentage of customers with more than one order |

---

## Main DAX Measures

```DAX
Total Revenue =
SUM(fact_order_items[price])

Total Orders =
DISTINCTCOUNT(fact_orders[order_id])

Total Customers =
DISTINCTCOUNT(dim_customers[customer_unique_id])

Average Order Value =
DIVIDE([Total Revenue], [Total Orders])

Average Item Price =
DIVIDE([Total Revenue], [Total Order Items])

Late Delivery Rate Corrected =
DIVIDE(
    [Late Orders Corrected],
    [Delivered Orders With Delivery Data]
)

Repeat Customer Rate =
DIVIDE(
    [Repeat Customers],
    [Total Customers]
)
```

---

## Key Insights
1. Revenue concentration by category

Revenue is highly concentrated in a limited group of product categories. The Top 10 categories contribute around 66% of total revenue, showing that marketplace performance depends strongly on a few key commercial segments.

2. Geographic concentration

Customer activity and revenue are highly concentrated in a small number of Brazilian states, especially SP, which leads both revenue and customer volume.

3. Low customer recurrence

The marketplace shows a low repeat customer rate, close to 3%. Most customers purchase only once, suggesting an opportunity to improve retention and loyalty strategies.

4. Strong overall logistics performance

Around 93% of delivered orders arrive on time, while approximately 7% are delivered late.

5. Delivery delays and satisfaction

Orders with stronger delivery delays tend to show lower review scores, suggesting that logistics performance has a direct impact on customer satisfaction.

---

## Business Recommendations


1. Prioritize commercial strategies around the product categories that generate the highest revenue.
2. Strengthen retention and loyalty initiatives to increase repeat purchases.
3. Monitor customer states with higher late delivery rates and longer delivery times.
4. Evaluate seller logistics performance in states with higher delivery risk.
5. Use review score patterns to identify operational issues affecting customer satisfaction.
6. Investigate low-recurrence behavior to identify potential post-purchase improvement opportunities.

## Data Preparation and Modeling Notes

During the development process, several data quality and modeling decisions were made:

- Monetary columns were corrected to avoid inflated revenue and payment values.
- A dedicated calendar table was created for time intelligence.
- Order delivery metrics were calculated using purchase, delivered and estimated delivery dates.
- Delivered orders with missing delivery data were excluded from logistics rate calculations.
- Product categories were translated using the category translation table.
- Measures using item-level context were created to avoid incorrect results when analyzing categories or sellers.
- Validation pages were used to confirm that revenue, orders, customers and logistics metrics were not inflated.

## Limitations

- The dataset is historical and anonymized.
- Revenue is calculated using item-level price and does not include all business costs.
- Payment value and item revenue may differ due to freight, payment structure or order-level differences.
- Customer recurrence is estimated using customer_unique_id.
- Some products have missing or unknown categories.
- Logistics analysis focuses on delivered orders with valid delivery dates.
- The dataset represents a specific historical marketplace context and should not be interpreted as current market performance.

## Skills Used

- Power BI dashboard development
- Data modeling
- Star schema / dimensional modeling
- Power Query data transformation
- DAX measure creation
- Time intelligence
- KPI design
- Data validation
- Business analysis
- Customer analytics
- Sales analytics
- Logistics analytics
- Dashboard storytelling
- Portfolio documentation

## Repository Structure

powerbi-marketplace-analytics/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── docs/
│   ├── business_case.md
│   ├── data_model.md
│   ├── dax_measures.md
│   └── insights_report.md
│
├── images/
│   ├── home.png
│   ├── executive_overview.png
│   ├── sales_performance.png
│   ├── customer_analytics.png
│   ├── logistics_performance.png
│   └── key_insights.png
│
├── powerbi/
│   └── marketplace_analytics.pbix
│
└── README.md



## How to Use

1. Download or clone this repository.
2. Open the .pbix file located in the powerbi/ folder.
3. Review the dashboard pages using the navigation buttons.
4. Use slicers to filter by year, customer state, seller state, order status or product category depending on the report page.

## Project Status

Completed as a Power BI portfolio project.

## Author

Daniel Molina
Computer Science and Artificial Intelligence Engineer
Data / BI / Analytics Portfolio Project