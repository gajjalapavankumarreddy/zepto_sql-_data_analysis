# 🛒 Zepto Inventory & Sales Data Analysis using SQL

## 📌 Project Overview

This project performs **Exploratory Data Analysis (EDA), Data Cleaning, and Business Analysis** on a Zepto grocery products dataset using **PostgreSQL**.

The objective is to extract meaningful business insights such as:

- Product availability
- Discount analysis
- Revenue estimation
- Inventory analysis
- Category-wise performance
- Best-value products

This project demonstrates practical SQL skills required for **Data Analyst**, **Business Analyst**, and **Data Science** roles.

---

# 📂 Dataset Information

The dataset contains information about grocery products available on Zepto.

### Columns

| Column | Description |
|---------|-------------|
| sku_id | Unique Product ID |
| category | Product Category |
| name | Product Name |
| mrp | Maximum Retail Price |
| discountPercent | Discount Offered (%) |
| availableQuantity | Quantity Available |
| discountedSellingPrice | Selling Price after Discount |
| weightInGms | Product Weight (grams) |
| outOfStock | Stock Status |
| quantity | Pack Quantity |

---

# 🛠 Technologies Used

- PostgreSQL
- SQL
- pgAdmin
- Data Cleaning
- Exploratory Data Analysis (EDA)

---

# 📊 Project Workflow

## 1. Database Creation

- Created Zepto table
- Defined appropriate data types
- Added Primary Key

---

## 2. Data Exploration

Performed various exploratory queries including:

- Total number of products
- Sample records
- Null value detection
- Unique product categories
- Products in stock vs out of stock
- Duplicate product names

---

## 3. Data Cleaning

The dataset was cleaned by:

- Removing products with zero MRP
- Removing invalid records
- Converting prices from **Paise to Rupees**
- Verifying cleaned data

---

# 📈 Business Analysis Queries

## Q1. Top 10 Best Value Products

Find products offering the highest discount percentage.

**Insight:**
- Identifies products providing maximum customer savings.

---

## Q2. High MRP Products That Are Out of Stock

Find premium products unavailable for purchase.

**Insight:**
- Helps identify inventory shortages for expensive products.

---

## Q3. Estimated Revenue by Category

Calculate estimated revenue using:

Revenue = Discounted Selling Price × Available Quantity

**Insight:**
- Reveals highest revenue-generating product categories.

---

## Q4. Premium Products with Low Discount

Find products where:

- MRP > ₹500
- Discount < 10%

**Insight:**
- Identifies premium products maintaining higher profit margins.

---

## Q5. Categories with Highest Average Discount

Calculate average discount percentage for every category.

**Insight:**
- Shows categories providing maximum customer offers.

---

## Q6. Best Value Products by Price per Gram

Calculate:

Price per Gram = Selling Price / Weight

**Insight:**
- Helps customers compare products based on value for money.

---

## Q7. Product Weight Classification

Products are grouped into:

- Low (<1000g)
- Medium (<5000g)
- Bulk (≥5000g)

**Insight:**
- Useful for inventory segmentation.

---

## Q8. Total Inventory Weight by Category

Calculate total inventory weight using:

Weight × Available Quantity

**Insight:**
- Helps understand warehouse space utilization.

---

# 📌 Key SQL Concepts Used

- SELECT
- WHERE
- ORDER BY
- GROUP BY
- HAVING
- DISTINCT
- CASE WHEN
- Aggregate Functions
- UPDATE
- DELETE
- Data Cleaning
- Numeric Calculations

---

# 📷 Sample Insights

✔ Top discounted products

✔ Category-wise revenue

✔ Inventory weight analysis

✔ Stock availability

✔ Duplicate product detection

✔ Premium product analysis

✔ Average discount comparison

✔ Price-per-gram analysis

---

# 🚀 Learning Outcomes

Through this project, I gained hands-on experience in:

- Writing advanced SQL queries
- Data cleaning techniques
- Exploratory Data Analysis (EDA)
- Business problem solving using SQL
- Aggregate functions and grouping
- Conditional statements (CASE)
- Inventory analysis
- Revenue estimation
- Real-world retail data analytics

---

# 📁 Repository Structure

```
Zepto-SQL-Data-Analysis/
│
├── dataset/
│   └── zepto.csv
│
├── SQL Scripts/
│   └── zepto_analysis.sql
│
├── README.md
└── Screenshots/
```

---

# 🎯 Skills Demonstrated

- PostgreSQL
- SQL Queries
- Data Cleaning
- Data Exploration
- Business Analytics
- Inventory Analysis
- Revenue Analysis
- Retail Data Analytics
- Data Interpretation
- Problem Solving

---

# 📌 Future Improvements

- Build interactive Power BI Dashboard
- Perform Customer Purchase Analysis
- Category-wise Sales Dashboard
- Monthly Revenue Trends
- Profit Margin Analysis
- Inventory Forecasting
