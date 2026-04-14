# 📊 Power BI Sales Dashboard – Superstore

## 🚀 Project Overview
This project focuses on building an interactive Power BI dashboard using the Superstore dataset. It helps analyze sales performance, profit trends, and business insights for better decision-making.

---

## 🎯 Objective
- Analyze sales and profit performance  
- Identify trends over time  
- Build an interactive dashboard  
- Provide business insights  

---

## 🗂️ Dataset
- Dataset: Superstore Sales Data  
- Source: Kaggle  
- Features:
  - Sales, Profit, Quantity, Discount  
  - Category, Sub-Category, Region, Segment  
  - Order Date, Ship Date  

---

## 🧹 Data Cleaning (Power Query)

- Converted **Order Date** and **Ship Date** to Date format using Locale  
- Changed **Postal Code** to Text  
- Removed duplicates  
- Cleaned and trimmed text fields  

### ➕ Feature Engineering
- **Shipping Days** = Ship Date - Order Date  
- **Delivery Speed**:
  - Fast (≤ 3 days)  
  - Medium (4–7 days)  
  - Slow (> 7 days)  

---

## 📊 KPI Metrics (DAX)

```DAX
Total Sales = SUM(Sales)
Total Profit = SUM(Profit)
Total Orders = DISTINCTCOUNT('Table'[Order ID])
Total Quantity = SUM(Quantity)
Avg Discount = AVERAGE(Discount)
```


## 📈 Visualizations

- 📈 **Sales Trend (Line Chart)** – Shows sales over time  
- 📊 **Profit by Sub-Category (Bar Chart)** – Identifies loss-making areas  
- 📊 **Sales by Category (Column Chart)** – Category comparison  
- 🥧 **Sales Distribution (Pie/Donut Chart)** – Region/Segment contribution  
- 📉 **Discount vs Profit (Scatter Plot)** – Relationship analysis  
- 🟩 **Treemap** – Hierarchical sales distribution  
- 📋 **Matrix Table** – Detailed view (Category vs Region)  
- 🎯 **Gauge Chart** – Performance vs target  

---

## 🎛️ Dashboard Features

- KPI Cards (Sales, Profit, Orders, Quantity, Discount)  
- Interactive Filters (Region, Category, Segment)  
- Time-series analysis  
- Clean and consistent color theme  
- Business-focused insights  

---

## 💡 Key Insights

- Technology category generates higher sales  
- Furniture shows lower profitability  
- High discounts lead to reduced profit  
- Sales show growth trend over time  

---

## 🧪 Elevate Lab – Day 4 Task

This project is part of **Elevate Labs Data Analytics Internship – Task 4: Dashboard Design**

### 🎯 Task Objective
Design an interactive dashboard for business stakeholders using Power BI or Tableau.

### 📚 Key Learnings
- Choosing the right KPIs  
- Building interactive dashboards  
- Applying data visualization best practices  
- Generating business insights  

---

## 🛠️ Tools Used

- Power BI  
- Power Query  
- DAX  
- Excel  

---

## 📌 Conclusion

The dashboard provides a comprehensive view of business performance and helps stakeholders make data-driven decisions.

---

## 👩‍💻 Author

**Yaswinipriya Sesetti**  
Aspiring Data Analyst
