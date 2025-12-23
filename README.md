# 📊 Sales and Profitability Analysis Dashboard (Power BI)

A **Power BI dashboard** designed to analyze **sales performance, profitability, product contribution, and discount impact** across multiple dimensions such as **time, geography, product, and customer segments**.

This project demonstrates **data modeling, DAX measures, interactive visualizations, and business insights generation** using Power BI.

---

## 📌 Project Overview

Understanding sales trends and profitability drivers is critical for business decision-making.
This dashboard provides a **comprehensive view of sales and profit metrics**, enabling stakeholders to:

* Track overall sales and profit performance
* Identify top-performing products and regions
* Analyze the impact of discounts on profit margins
* Perform Pareto (80/20) analysis
* Drill down using interactive slicers and tooltips

---

## ✨ Key Features

* 📈 KPI tracking (Total Sales, Total Profit, Profit Margin)
* 🗓️ Time-based sales analysis (monthly trends)
* 🌍 Country-wise sales performance
* 📦 Product-wise and segment-wise sales analysis
* 🎯 Discount band vs profit margin analysis
* 🔍 Top-N product analysis with slicers
* 📊 Cumulative sales % and 80% Pareto line
* 🧾 Interactive tooltips for detailed insights
* 🌊 Waterfall chart for value contribution analysis

---

## 🧩 Dashboard Pages

### **Page 1 – Overview**

* Key KPIs (Total Sales, Total Profit, Profit Margin)
* Total Sales by Month
* Total Sales by Country

### **Page 2 – Product & Segment Analysis**

* Total Sales by Product
* Total Sales by Segment
* Total Sales by Discount Band
* Profit Margin % by Discount Band

### **Page 3 – Sales Contribution Analysis**

* Sales % Contribution by Product
* Sales % Contribution by Country

### **Page 4 – Top-N & Pareto Analysis**

* Top-N Products (dynamic slicer)
* Total Sales by Product
* Cumulative Sales %
* 80% Pareto reference line
* Total Profit & Profit Margin by Product

### **Page 5 – Waterfall Analysis**

* Step-by-step contribution to final sales/profit value

### **Page 6 – Tooltip Page**

* Detailed product-level insights shown on hover

---

## 📂 Repository Contents

```
Sales_and_Profitability_Analysis/
│
├── Sales and Profitability Analysis Dashboard.pbix
├── README.md
```

---

## ⚙️ Tools & Technologies

* **Microsoft Power BI**
* **DAX (Data Analysis Expressions)**
* **Power Query (ETL)**
* **Data Modeling**
* **Interactive Visualizations**

---

## 📐 Data Modeling & DAX

The dashboard uses custom **DAX measures**, including:

* Total Sales
* Total Profit
* Profit Margin %
* Cumulative Sales %
* Top-N logic
* Dynamic Pareto (80/20) threshold

These measures enable **dynamic filtering, ranking, and comparative analysis**.

---

## 🚀 How to Use the Dashboard

1. Download the `.pbix` file
2. Open it using **Power BI Desktop**
3. Use slicers to:

   * Filter by product, country, or discount band
   * Change Top-N values
4. Hover over visuals to view **tooltips**
5. Drill down for deeper insights

---

## 📈 Business Insights Enabled

* Identify products driving the majority of revenue
* Evaluate discount strategies vs profit margins
* Detect underperforming regions or segments
* Support data-driven pricing and sales decisions

---

## 🌱 Future Enhancements

* Integration with live data sources
* Forecasting using Power BI analytics
* Role-based dashboards
* Exportable summary reports
* Automated refresh via Power BI Service

