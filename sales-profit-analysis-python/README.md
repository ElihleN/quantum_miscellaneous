# Superstore Sales Analysis (Python Data Analysis Project)

## Project Overview

This project presents a comprehensive sales and profit analysis of a retail superstore dataset. The goal of the analysis is to identify key business insights, profitability drivers, loss-making products, and actionable recommendations to improve overall company performance.

The analysis includes data cleaning, feature engineering, exploratory data analysis (EDA), visualization, correlation analysis, and a final executive business summary.

This project demonstrates real-world data analyst skills including business thinking, statistical analysis, and data storytelling.

---

## Business Problem

Retail companies generate large volumes of sales data but often lack clear insights into:

* Which products generate the most profit
* Which products cause losses
* Which regions perform best
* How discounts affect profitability
* How sales and profit evolve over time

This project answers these questions using data analysis.

---

## Dataset

Dataset: Superstore Sales Dataset

Source: Kaggle

Records: 9,994 rows
Features: 21 columns

Key variables include:

* Sales
* Profit
* Discount
* Quantity
* Category
* Region
* Customer Name
* Order Date
* Ship Date

---

## Tools and Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## Project Workflow

### 1. Data Cleaning

* Removed duplicate records
* Checked for missing values
* Converted date columns to datetime format

### 2. Feature Engineering

Created new features:

* Order Year
* Order Month
* Shipping Time
* Profit Margin

---

### 3. Exploratory Data Analysis

Analyzed:

* Sales by Category
* Sales by Region
* Sales trends over time
* Profit by Category
* Profit by Region

---

### 4. Profit Analysis

Identified:

* Most profitable categories
* Least profitable categories
* Loss-making products

Key finding:

Furniture generates high sales but low profit.

Technology generates highest profit.

---

### 5. Loss-Making Product Analysis

Identified top products causing losses.

Example:

Some products caused losses exceeding $8,000.

Business impact:

These products reduce overall profitability.

---

### 6. Customer Analysis

Identified top customers contributing the most revenue.

Insight:

A small number of customers contribute a large portion of total sales.

---

### 7. Shipping Analysis

Calculated average shipping time by shipping mode.

Insight:

Standard shipping takes longest.

---

### 8. Correlation Analysis

Analyzed relationships between:

* Sales
* Profit
* Discount
* Quantity

Key finding:

Discount has negative correlation with Profit.

This means excessive discounts reduce profitability.

---

## Key Business Insights

Technology is the most profitable category.

Furniture has low profit margin.

West region generates highest profit.

Some products consistently generate losses.

Higher discounts reduce profit.

Sales and profit increased over time.

---

## Business Recommendations

Focus on Technology category to increase profit.

Reduce or review loss-making products.

Optimize discount strategy.

Focus on high-value customers.

Improve performance in low-profit regions.

Optimize shipping efficiency.

---

## Conclusion

The company is profitable overall but can significantly improve profitability by optimizing product strategy, reducing losses, and improving operational efficiency.

This analysis demonstrates how data can be used to support business decision-making.

---

## Project Structure

```
superstore-sales-analysis

│
├── data
│   └── superstore_sales.csv
│
├── notebook
│   └── sales_analysis.ipynb
│
├── images
│   └── charts.png
│
└── README.md
```

---

## Skills Demonstrated

* Data Cleaning
* Exploratory Data Analysis
* Data Visualization
* Business Analysis
* Correlation Analysis
* Feature Engineering
* Business Recommendations
* Data Storytelling

---

## How to Run This Project

Install dependencies:

```
pip install pandas numpy matplotlib seaborn
```

Run notebook:

```
jupyter notebook sales_analysis.ipynb
```

---

## Portfolio Purpose

This project is part of my Data Analyst portfolio to demonstrate my ability to analyze real-world business datasets and generate actionable insights.

---
