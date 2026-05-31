# 📊 TradeZone SQL Data Cleaning & Business Analysis

##  Project Overview

This project analyzes TradeZone’s transactional database using SQL. The objective was to clean raw business data, ensure data quality and integrity, and extract meaningful insights to support business decision-making across growth and seller operations.

The analysis covers customer behavior, revenue distribution, product performance, and regional sales trends across multiple states.

---

##  Tools & Technologies

- SQL (PostgreSQL / Standard SQL syntax)
- Relational Database (multiple tables)
- Data Cleaning & Validation Techniques
- Business Analytics (Descriptive Analysis)

---

##  Dataset Structure

The dataset consists of the following relational tables:

- customers
- sellers
- products
- orders
- order_items
- payments
- reviews

---

##  Data Cleaning Process

### 1. Handling Missing Values
- Removed products with missing `unit_price` due to unrecoverable pricing data
- Recalculated missing `orders.total_amount` using `order_items.line_total`
- Filled missing `payments.amount` using corresponding order totals
- Retained missing `delivery_date` as it represents cancelled, returned, or pending orders
- Removed records where financial reconstruction was not possible

---

### 2. Duplicate Validation
- Checked for duplicates in:
  - customers
  - orders
  - sellers
- No duplicate records were found

---

### 3. Data Standardization

#### City Standardization
- Removed spaces and special characters
- Converted values to lowercase
- Standardized into:
  - Lagos
  - Abuja
  - Ibadan
  - Kano
  - Port Harcourt

#### Product Category Standardization
- Corrected spelling errors (e.g., “Fashon” → Fashion)
- Unified category naming format using Title Case
- Ensured consistency across products and sellers tables

---

### 4. Data Validation Checks
- Identified mismatches between `orders.total_amount` and calculated `SUM(order_items.line_total)`
- Flagged 124 inconsistencies but retained them for analytical transparency
- Removed invalid review ratings outside the range of 1–5
- Confirmed no negative pricing values in products

---

## Key Insights

### 1. Revenue Seasonality
- Revenue peaked significantly in Q4 2024
- Growth exceeded ₦131 million compared to Q4 2023
- Indicates strong seasonal demand and promotional influence

---

### 2. Customer Revenue Concentration
- High-spending customers contribute the majority of total revenue
- Low and medium spenders contribute significantly less
- Indicates dependency on a small group of high-value customers

---

### 3. Product Ratings vs Sales
- Mid-rated products generated higher revenue than highly rated products
- Suggests that pricing, availability, and promotions influence purchases more than ratings

---

##  Business Recommendations

### 1. Improve Regional Conversion Rates
Focus on underperforming regions such as Kano and Oyo by implementing:
- onboarding campaigns
- first-purchase discounts
- free delivery incentives

Expected impact: Increased customer conversion within 60–90 days.

---

### 2. Reduce Revenue Dependency on High-Value Customers
Introduce:
- loyalty programs
- reward systems for medium and low-spending customers
- retention-focused marketing campaigns

Expected impact: More balanced revenue distribution and improved customer lifetime value.

---

## Data Limitations

- Missing product pricing limited full recovery of some records
- Lack of behavioral data (e.g., customer reviews text, browsing patterns)
- Limited ability to explain why low-rated products still generate high revenue

---

##  Final Conclusion

This project demonstrates how raw transactional data can be cleaned, standardized, and transformed into meaningful business insights using SQL. It highlights data quality challenges and shows how structured analysis can support strategic business decisions.

---

##  Author

**Hassan Mistura Olaitan**  
Data Analyst | SQL | Power BI | Data Cleaning & Business Insights
