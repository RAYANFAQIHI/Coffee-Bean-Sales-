# Saudi Coffee Bean Sales – Data Analysis & Machine Learning ☕
<img width="1281" height="723" alt="Screenshot 2025-12-02 145436" src="https://github.com/user-attachments/assets/6b6673ff-09e6-4780-b8b2-d5710f900fc4" />

This repository contains an end-to-end data analysis and machine learning project on **Saudi coffee bean sales**.  
The goal is to explore the dataset, extract business insights, build a prediction model, and visualize the results with an interactive **Power BI dashboard**.

---

##  Dataset Overview

The dataset represents coffee bean sales across different cities in Saudi Arabia.

Main columns used:

- `Date`
- `Customer_ID`
- `City`
- `Category`
- `Product` (Brazilian, Colombian, Costa Rica, Ethiopian, Guatemala)
- `Unit Price`
- `Quantity`
- `Sales Amount`
- `Used_Discount`
- `Discount_Amount`
- `Final Sales`

---
 https://www.kaggle.com/datasets/halaturkialotaibi/coffee-bean-sales-dataset
##  Project Objectives

- Clean and preprocess the raw sales data.
- Detect and handle:
  - Missing values
  - Duplicates
  - Outliers
- Perform **Exploratory Data Analysis (EDA)** to answer questions such as:
  - Which city has the highest total `Final Sales`?
  - Which product is the best-selling overall?
  - How do sales differ between 2023 and 2024?
  - Which customers generate the highest revenue?
- Build a **regression model** to predict `Final Sales` based on:
  - `Unit Price`
  - `Quantity`
  - `Discount_Amount`
- Design a **Power BI dashboard** to present the main KPIs and insights in a clean, coffee-themed layout.

---

##  Tech Stack

**Programming & Analysis**

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

**Visualization & Design**

- Power BI (interactive dashboard)
- Figma / design tools (for branding and cover image)

---

## 📊 Main Insights & KPIs

The analysis and dashboard focus on:

### 1. Key Metrics (Cards in Power BI)

- **Total Final Sales**  
- **Total Quantity Sold**
- (Optional) Number of Orders, Number of Cities, Number of Customers

### 2. Product Performance

- Best-selling coffee products by `Final Sales`
- Comparison of product performance across cities
- Donut/Bar charts showing the share of each product

### 3. City Insights

- Total `Final Sales` per city
- Which cities generate the most revenue
- Stacked column charts showing the mix of products in each city

### 4. Time Analysis

- Comparison between 2023 vs 2024
- Monthly trends in `Final Sales` (if used)

### 5. Machine Learning

A simple **Linear Regression** model is trained to predict `Final Sales` using:

- `Unit Price`
- `Quantity`
- `Discount_Amount`

Evaluation metrics:

- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)
- R² Score

---

##  Repository Structure

```text
.
├── Saudi_coffee.ipynb      # Main Jupyter Notebook: cleaning, EDA, ML
├── saudi_coffee.py         # Optional Python script version of key logic
├── /images                 # Screenshots, dashboard previews, cover images
└── README.md               # Project description (this file)
