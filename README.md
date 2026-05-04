
# 🛒 Customer Behaviour Analysis

An end-to-end **Data Analytics project** covering the full pipeline — from raw data cleaning to SQL-based business analysis and an interactive Power BI dashboard — built on a retail/e-commerce dataset of **5,000 customers**.

---

## 📌 Project Overview

In the e-commerce industry, understanding customer behaviour is key to driving revenue, improving retention, and optimising marketing strategies. This project answers critical business questions such as:

- Which product categories generate the highest revenue?
- Do discounts actually increase purchase value?
- Which customer segments are most valuable?
- How does seasonality affect sales?
- Are subscribed customers more profitable?

---

## 🗂️ Dataset

| Property | Details |
|----------|---------|
| **Type** | Retail / E-commerce |
| **Nature** | Structured (Tabular) |
| **Level** | Customer Transaction Level |
| **Records** | 5,000 customers |
| **Numerical Features** | Age, Purchase Amount, Previous Purchases |
| **Categorical Features** | Category, Payment Method, Season, Gender |

### Key Columns
`Customer ID` · `Age` · `Gender` · `Item Purchased` · `Category` · `Purchase Amount (USD)` · `Location` · `Season` · `Review Rating` · `Subscription Status` · `Shipping Type` · `Discount Applied` · `Previous Purchases` · `Payment Method` · `Frequency of Purchases`

---

## 🔧 Tech Stack

| Tool | Purpose |
|------|---------|
| **Python (Pandas)** | Data loading, EDA, cleaning |
| **SQL Server** | Business analysis queries |
| **Power BI** | Interactive dashboard |
| **SQLAlchemy / pyodbc** | Python → SQL Server connection |

---

## 🐍 Phase 1 — Exploratory Data Analysis (Python)

### Steps Performed:
1. **Data Loading** — Imported dataset using `pd.read_csv()`
2. **Initial Exploration** — `df.head()`, `df.info()`, `df.describe()`, `df.isnull().sum()`
3. **Data Consistency Check** — Corrected mismatched Item ↔ Category mappings using a dictionary
4. **Missing Value Handling:**
   - `Size` → domain-aware logic (Electronics/Accessories → "Not Applicable", Footwear → "Free Size", Clothing → mode)
   - `Review Rating` → product-level mean (advanced imputation)
   - `Purchase Amount` → product-level mean
   - `Previous Purchases` → filled with `0` (implies no prior purchase)
5. **Duplicate Handling** — Identified and removed duplicates by `Customer ID`
6. **Column Standardisation** — Lowercased and replaced spaces with underscores for SQL compatibility
7. **Data Export** — Pushed cleaned data to SQL Server via SQLAlchemy

---

## 🗄️ Phase 2 — Data Analysis (SQL Server)

### Business Questions Answered:

| # | Question |
|---|----------|
| 1 | Which category generates the highest revenue? |
| 2 | Are discounts actually increasing purchase value? |
| 3 | What is the total revenue by gender? |
| 4 | Which customers used a discount but spent above average? |
| 5 | Top/Bottom 5 products by average review rating |
| 6 | Average purchase: Standard vs Express shipping |
| 7 | Do subscribed customers spend more? |
| 8 | Top 5 products with highest discount usage % |
| 9 | Customer segmentation: New / Returning / Loyal |
| 10 | Top 3 most purchased products per category |
| 11 | Are repeat buyers more likely to subscribe? |
| 12 | Revenue contribution by age group |

### Key Findings:
- **Electronics** leads revenue at **$486K**, far ahead of other categories
- Customers **with discounts** have a higher average purchase ($219 vs $182)
- **Subscribed customers** average spend is **$270** vs $165 for non-subscribers
- **51+ age group** contributes the highest revenue (~$399K)
- **Loyal customers** (3,085) dominate the customer base vs 561 new customers

---

## 📊 Phase 3 — Power BI Dashboard

### Dashboard 1 — Overview
- KPI Cards: Total Customers, Unique Items, Average Rating, Total Spend, Average Spend
- Revenue by Gender (Donut Chart)
- Revenue by Category (Bar Chart)
- Shipping Mode Analysis
- Revenue by Season
- Payment Method Distribution

### Dashboard 2 — Product & Location Analysis
- Top 5 & Bottom 5 Items by Rating
- Top 5 & Bottom 5 Items by Revenue
- Top 5 & Bottom 5 Locations by Revenue

### Filters Available:
`Category` · `Gender` · `Discount Applied` · `Subscription Status`

---

## 🚀 Getting Started

### Prerequisites
```bash
pip install pandas sqlalchemy pyodbc
```

### Run the EDA Notebook
```bash
jupyter notebook notebooks/data_analyst_portfolio_project.ipynb
```

### Export to SQL Server
Update the connection string in the notebook with your SQL Server credentials, then run the export cell.

### Open Power BI Dashboard
Open `dashboard/Customer_behaviour_analysis.pbix` in Power BI Desktop.

---

## 💡 Business Insights Summary

- **Prioritise Electronics** — highest revenue driver by a wide margin
- **Double down on discount strategy** — discounted purchases yield 20% higher average spend
- **Retain subscribers** — they spend 63% more on average than non-subscribers
- **Target 51+ age group** — highest revenue contributors
- **Focus on New York & LA** — top revenue-generating locations

---

## 🙋 Author

**Rajdip Dutta**
Aspiring Data Analyst | Python · SQL · Power BI
[LinkedIn](https://www.linkedin.com/in/rajdip-dutta07/) 

---
<img width="1346" height="737" alt="Screenshot 2026-05-04 142248" src="https://github.com/user-attachments/assets/63f0d016-70f6-406f-a84c-4ee21223095e" />

<img width="1356" height="732" alt="Screenshot 2026-05-04 142306" src="https://github.com/user-attachments/assets/5207ad53-caf5-4285-b16f-e8fa2d66ef1d" />
