# 📊 Sales Performance Dashboard (Power BI)

## Project Overview

This project is a Sales Performance Dashboard created using Power BI with the Superstore Sales dataset. The goal was to analyze sales performance and create an interactive dashboard that helps understand business performance across different regions, product categories, customer segments, and products.

The dashboard allows users to explore the data using filters and quickly identify important business trends.

---

## Project Objective

The main objectives of this project were to:

* Analyze overall sales and profit performance.
* Track important business KPIs.
* Compare sales across regions, categories, and customer segments.
* Identify top-selling products and customers.
* Build an interactive dashboard for easy business analysis.

---

## Tools Used

* Power BI Desktop
* Power Query
* DAX
* Microsoft Excel

---

## Dataset

The project uses the **Superstore Sales Dataset**, which contains around **10,000 sales records**.

Some of the important columns in the dataset include:

* Order Date
* Customer Name
* Region
* Category
* Sub-Category
* Product Name
* Sales
* Quantity
* Discount
* Profit

---

## Data Preparation

Before creating the dashboard, I prepared the data by:

* Checking data types
* Verifying missing values
* Creating a Date Table
* Building relationships between tables
* Creating Year, Month, and Month Number columns for time-based analysis

---

## KPIs

The dashboard includes the following KPIs:

* Total Sales
* Total Profit
* Total Orders
* Total Quantity
* Average Order Value
* Profit Margin

---

## Dashboard Features

The dashboard includes:

* Monthly Sales Trend
* Sales by Category
* Sales by Region
* Sales by Segment
* Profit by Segment
* Top 10 Customers by Sales
* Top 10 Selling Products
* Top Profitable Sub-Categories
* Sales vs Profit Analysis

Users can interact with the dashboard using slicers for:

* Year
* Region
* Category
* Segment

---

## DAX Measures

Some of the DAX measures created in this project include:

```DAX
Total Sales = SUM('Superstore Orders'[Sales])

Total Profit = SUM('Superstore Orders'[Profit])

Total Orders = DISTINCTCOUNT('Superstore Orders'[Order ID])

Total Quantity = SUM('Superstore Orders'[Quantity])

Average Order Value =
DIVIDE([Total Sales],[Total Orders],0)

Profit Margin % =
DIVIDE([Total Profit],[Total Sales],0)
```

---

## Key Insights

From the dashboard, I found that:

* Technology generated the highest sales.
* West region achieved the highest overall sales.
* Consumer was the highest-performing customer segment.
* Copiers generated the highest profit among all sub-categories.
* The dashboard makes it easy to identify business trends and compare performance across different dimensions.

---

## Dashboard Preview

### Executive Dashboard

(Add your dashboard screenshot here)

### Product Analysis

(Add your dashboard screenshot here)

### Customer Analysis

(Add your dashboard screenshot here)

---

## What I Learned

Working on this project helped me improve my skills in:

* Power Query
* Data Cleaning
* DAX
* Data Modeling
* Dashboard Design
* Business Analysis
* Data Visualization

---

## About Me

**Mohammed Hassan**

📧 Email: [hassanvantim@gmail.com](mailto:hassanvantim@gmail.com)

I'm currently building projects in Power BI, SQL, Python, Excel, and Tableau to strengthen my skills as a Data Analyst.
