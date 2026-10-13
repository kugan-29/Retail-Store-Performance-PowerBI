<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&color=0:0f0c29,50:302b63,100:24243e&height=150&section=header&text=&fontSize=80&fontColor=F2C811&animation=Stars&fontAlignY=38&desc=📊%20Retail%20Store%20%Performance%20Dashboard&descSize=30&descColor=00F5D4&descAlignY=50" width="100%"/>

<div align="Left">

## 📖 Overview
A Power BI dashboard built on 1,650 retail records, using MySQL for data analysis and DAX for measures.

## 🔗 View the Dashboard

- [Download Power BI file (.pbix)](Retail_Store_Performance.pbix) (open in Power BI Desktop)
- [View dashboard (PDF)](retail_analysis_dashboard.pdf)
- [SQL queries](retail_analysis.sql)

## 😀 View the Work
  ![Dashboard](dashboard.png)

## 🛠️Tools
<p>
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black"/>
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/>
  <img src="https://img.shields.io/badge/DAX-FF6F00?style=flat-square"/>
</p>

- **SQL (MySQL):** data profiling, store and category analysis, below-average records

- **Power BI:** interactive dashboard connected to the MySQL database

- **DAX:** measures for Total Sales, Avg Sales, Below Avg Records, Sales per Football

## 📊 Dataset
1,650 records (Jan to Dec 2025) across 4 stores (A, B, C, D) and 3 categories (Grocery, Electronics, Home & Lifestyle). Columns: store, region, category, product, date, quantity sold, sales amount, customer footfall, inventory units, inventory value, inventory turnover.

## ✨ Key Findings
- 1,221 of 1,650 records (74%) are below the average sales amount, because a few high-value records pull the average up.
- Footfall and sales show almost no relationship (correlation about 0.08), so high traffic alone does not guarantee higher sales.
- Electronics contributes about 84.5% of total sales. Store C has the highest sales (about 22.6M).

## 📈 Files
- `Retail_Store_Performance.pbix`: Power BI dashboard
- `retail_analysis.sql`: SQL queries
- `Retail_Store_Performance_1650.csv`: dataset
- `dashboard.png`: dashboard screenshot

## Author

**Kugan J**
Data Analyst | SQL · Power BI · Excel · Python
[LinkedIn](https://linkedin.com/in/kugan-j) · [Portfolio](https://kugan-29.github.io/portfolio)
