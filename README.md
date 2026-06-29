# 🛒 Retail Business Intelligence System
### End-to-End Data Analysis | Python | SQL | MySQL | Power BI | Excel

![Python](https://img.shields.io/badge/Python-3.13-blue)
![MySQL](https://img.shields.io/badge/MySQL-9.7-orange)
![PowerBI](https://img.shields.io/badge/PowerBI-Dashboard-yellow)
![Status](https://img.shields.io/badge/Status-Completed-green)

---

## 📌 Project Overview
A complete **Retail Business Intelligence System** built to analyze sales performance, 
identify profit drivers, and uncover business insights from 9,994 orders across 4 regions 
and 3 product categories using Python, MySQL, Power BI, and Excel automation.

---

## 🎯 Business Problem
A retail company wanted to understand:
- Which region generates the highest revenue?
- Which product category is most profitable?
- Are discounts hurting profits?
- What is the year-over-year sales growth trend?
- Which products generate the most profit?

---

## 📊 Key Business Insights
| Insight | Finding |
|---|---|
| 🏆 Top Region | West — $7,25,457 in sales |
| 💰 Most Profitable Category | Technology — $1,45,454 profit |
| ⚠️ Profit Killer | 40%+ discount = avg loss of $106 per order |
| 📈 YoY Growth | Sales grew 51% from 2014 to 2017 |
| 🥇 Top Product | Canon imageCLASS 2200 — $25,199 profit |
| 🚨 Loss Alert | Company losing $99,558/year due to high discounts |

---

## 🛠️ Tools & Technologies
| Tool | Purpose |
|---|---|
| Python 3.13 | Data analysis & visualization |
| Pandas & NumPy | Data cleaning & manipulation |
| Matplotlib & Seaborn | Static visualizations |
| Plotly | Interactive charts |
| MySQL | Database storage & SQL queries |
| SQLAlchemy | Python-MySQL connection |
| Power BI | Interactive dashboard |
| openpyxl | Automated Excel report generation |
| GitHub | Version control |

---

## 📁 Project Structure
Retail-BI-Analysis/

│

├── Retail_BI_Analysis.ipynb    # Main analysis notebook

├── Retail_BI_Report.xlsx       # Automated Excel report

├── superstore_dashboard.pbix   # Power BI dashboard

├── Sample - Superstore.csv     # Dataset

└── README.md                   # Project documentation

---

## 🔍 Analysis Performed

### 1️⃣ Exploratory Data Analysis (EDA)
- Loaded 9,994 rows × 21 columns dataset
- Checked null values — **zero missing values found**
- Converted date columns to datetime format
- Extracted Year and Month for time-series analysis

### 2️⃣ Python Visualizations
- 📊 **Bar Chart** — Sales by Region
- 📊 **Grouped Bar** — Sales vs Profit by Category  
- 🗺️ **Heatmap** — Region × Category performance
- 📈 **Line Chart** — Yearly sales trend (Plotly interactive)
- 🔵 **Scatter Plot** — Discount vs Profit relationship
- 📊 **Horizontal Bar** — Top 10 most profitable products

### 3️⃣ MySQL SQL Queries
```sql
-- Key queries written:
1. Sales & Profit by Region
2. Category-wise analysis with avg discount
3. Year-over-year sales trend
4. Top 10 most profitable products
5. Customer segment analysis
6. Discount impact analysis (CASE WHEN)
```

### 4️⃣ Power BI Dashboard
- 💰 KPI Cards — Total Sales, Profit, Quantity
- 📊 Bar Chart — Regional performance
- 🥧 Pie Chart — Category breakdown
- 📈 Line Chart — Yearly trend
- 🔽 Slicer — Interactive region filter

### 5️⃣ Excel Automation Report
- Auto-generated formatted Excel report using `openpyxl`
- Includes Region summary, Category analysis, Discount impact
- Color-coded headers and professional formatting

---

## 💡 Business Recommendations
1. **Cap discounts at 20%** — orders with 40%+ discount lose $106 on average
2. **Focus on West region** — highest sales potential, invest more in marketing
3. **Promote Technology products** — highest profit margin category
4. **Review Furniture pricing** — high sales but only 2.5% profit margin
5. **Target Home Office segment** — highest average order value ($240)

---

## 📈 Dataset
- **Source:** Superstore Sales Dataset (Kaggle)
- **Records:** 9,994 orders
- **Period:** 2014–2017
- **Features:** 21 columns including Sales, Profit, Discount, Region, Category

---

## 👩‍💻 Author
**Tanisha Shekhawat**  
B.Tech — Information Technology | CGPA: 8.1  
📧 tanishashekhawat69@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/tanishas19)  
🐙 [GitHub](https://github.com/tanisha-shekhawat32)

---
⭐ **If you found this project helpful, please give it a star!** ⭐
