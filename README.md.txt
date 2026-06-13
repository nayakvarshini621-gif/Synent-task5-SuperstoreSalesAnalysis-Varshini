# 📊 Superstore Sales Analysis

## Project Overview

This project analyzes the Superstore Sales Dataset to evaluate overall business performance and generate actionable business insights. The analysis focuses on revenue trends, product performance, profitability, regional performance, customer segments, and the impact of discounts on profit.

The project follows a structured Data Analytics workflow including Data Cleaning, Exploratory Data Analysis (EDA), Data Visualization, and Business Insight Generation.

---

# Problem Statement

### Task 5: Sales Data Analysis

**Dataset:** Superstore Sales Dataset

### Objective

Analyze business performance using historical sales data and identify key factors affecting revenue and profitability.

### Tasks

* Analyze Monthly Revenue Trends
* Identify Top-Selling Products
* Perform Profit Analysis
* Identify Loss-Making Products
* Analyze Regional Performance
* Analyze State-wise Profitability
* Analyze Customer Segments
* Study Discount vs Profit Relationship
* Generate Business Insights Report

### Expected Output

A comprehensive Business Insights Report containing data-driven findings, visualizations, and strategic recommendations for business improvement.

---

# Dataset Details

The Superstore dataset contains transactional sales records from a retail business.

### Key Features

| Feature        | Description                     |
| -------------- | ------------------------------- |
| Order Date     | Date when the order was placed  |
| Ship Date      | Date when the order was shipped |
| Product Name   | Product purchased by customer   |
| Category       | Product category                |
| Segment        | Customer segment                |
| Region         | Sales region                    |
| State/Province | Customer location               |
| Sales          | Revenue generated               |
| Profit         | Profit earned                   |
| Quantity       | Units sold                      |
| Discount       | Discount provided               |

### Dataset Type

Retail Sales Dataset

### Analysis Type

Business Intelligence and Data Analytics

---

# Approach

The project was completed using a structured Data Analytics workflow.

## 1. Data Cleaning

* Imported dataset using Pandas
* Checked missing values
* Verified data types
* Converted date columns into datetime format
* Created derived columns:

  * Order Month
  * Order Year
  * Ship Month
  * Ship Year
* Removed duplicate records

## 2. Exploratory Data Analysis (EDA)

Performed analysis on:

* Monthly Revenue Trends
* Top Selling Products
* Top Profitable Products
* Loss-Making Products
* Sales by Region
* Top Profitable States
* Customer Segment Analysis
* Discount vs Profit Analysis
* Correlation Analysis

## 3. Data Visualization

Created professional visualizations using:

* Matplotlib
* Seaborn

Visualization Style:

* Pastel Theme
* White Grid Design
* Publication Quality Charts

---

# Results and Key Findings

## Monthly Revenue Analysis

* November generated the highest revenue.
* September and December also recorded strong sales performance.
* January, February, and April recorded comparatively lower revenue.

## Top Selling Products

* Canon imageCLASS 2200 Advanced Copier generated the highest sales.
* A small number of products contribute significantly to total revenue.

## Profit Analysis

* Canon imageCLASS 2200 Advanced Copier generated the highest profit.
* High-performing products contribute substantially to business profitability.

## Loss-Making Products

* Cubify CubeX 3D Printer Double Head Print generated the highest loss.
* Several products require pricing and discount strategy review.

## Regional Analysis

* Western Region generated the highest sales.
* Eastern Region was the second strongest market.

## State Analysis

* California generated the highest profit.
* New York was the second most profitable state.

## Customer Segment Analysis

* Consumer Segment generated the highest sales.
* Corporate Segment contributed significantly to overall revenue.

## Discount vs Profit Analysis

* Higher discounts were associated with lower profitability.
* Excessive discounting negatively impacted profit margins.

## Correlation Analysis

* Sales and Profit showed a positive relationship.
* Discount and Profit showed a negative relationship.

---

# Business Recommendations

1. Increase inventory and marketing efforts before peak sales months.
2. Prioritize high-profit and high-demand products.
3. Review pricing strategies for loss-making products.
4. Optimize discount policies to improve profitability.
5. Expand business initiatives in high-performing regions and states.
6. Strengthen customer retention strategies for the Consumer segment.

---

# Tools and Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook / Google Colab

---

# Project Structure

```text
Superstore-Sales-Analysis
│
├── Sales_Analysis.ipynb
├── README.md
├── requirements.txt
├── images/
├── reports/
│   └── Business_Insights_Report.pdf
└── dataset/
    └── superstore.csv
```

---

# Conclusion

The analysis reveals that business performance is primarily driven by seasonal demand, product profitability, and regional sales performance. While revenue growth positively influences profit, excessive discounting significantly reduces profitability. Strategic focus on high-performing products, profitable regions, and optimized discount policies can improve overall business performance and support sustainable growth.
