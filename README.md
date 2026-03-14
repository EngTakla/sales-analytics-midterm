# 📦 Wide World Importers — Sales Analytics

> **Midterm Project | Data Analytics Training — Orange Egypt**

A full end-to-end data analytics project on a real-world B2B sales dataset covering 2013–2015.

---

## 📁 Dataset Overview

| File             | Description          | Rows |

| FactSale.csv     | Sales transactions   | 26,397 |
| DimCustomer.csv  | Customer information | 402 |
| DimStockItem.csv | Product catalog      | 672 |
| DimCity.csv      | City & region data   | 13,028 |
| DimDate.csv      | Date dimension       | 1,460 |
| DimEmployee.xlsx | Employee information | 212 |

---

## 🔄 Project Workflow

### 1️⃣ Ask Phase
Defined 5 key analysis areas with SMART questions:
- 📈 **Sales** — Revenue trends, growth rate, seasonality
- 🌍 **Regions** — Top/bottom states, emerging markets
- 🏆 **Products** — Best sellers, growing & declining products
- 👥 **Customers** — Top customers, loyalty, churn
- 💰 **Employees** — Top performers, rising stars

---

### 2️⃣ Prepare Phase
- Understood the relationship between all 6 files
- Identified FactSale as the core fact table
- Confirmed Star Schema structure

---

### 3️⃣ Process Phase — Data Cleaning (Excel & Power Query)

#### FactSale
| Issue | Action | Reason |
|-------|--------|--------|
| Date columns stored as Text | Converted to Date | Enable time-based analysis |
| Negative Profit (566 rows) | Kept + Added `Is_Loss` Flag | Intentional marketing strategy |
| Unknown Customers (9,077 rows) | Kept + Added `Is_Unknown_Customer` Flag | Walk-in / Wholesale — real transactions |
| Irrelevant columns (Tax Rate, Chiller Items, Lineage Key) | Deleted | Not needed for analysis |

#### DimCustomer
| Issue | Action |
|-------|--------|
| Extra header row | Removed |
| Valid From / Valid To | Deleted — not needed |
| Credit Limit stored as Text | Converted to Decimal Number |
| Lineage Key | Deleted |

#### DimStockItem
| Issue | Action |
|-------|--------|
| Extra header row | Removed |
| Photo / Discount columns (all NULL) | Deleted |
| Valid From / Valid To | Deleted |
| Recommended Retail Price as Text | Converted to Decimal Number |

#### DimDate
| Issue | Action |
|-------|--------|
| Fiscal Year / Month columns | Deleted — working on Calendar Year only |
| Day / Day Number columns | Deleted — Date column is sufficient |

#### DimCity
| Issue | Action |
|-------|--------|
| Location (Binary data) | Deleted |
| Sales Territory (all same value) | Deleted |
| Country (all "United States") | Deleted |

#### DimEmployee
| Issue | Action |
|-------|--------|
| Photo / Lineage Key | Deleted |
| Valid From / Valid To (corrupt values) | Deleted |
| First row (all zeros) | Deleted — no Salesperson Key = 0 in FactSale |

---

### 4️⃣ Analyze Phase — Key Findings

#### 📈 Sales
- Revenue grew from **$5.2M → $6.3M** (+20.7% over 3 years)
- Growth driven by **existing customers buying more**, not new customers
- Average invoices per customer increased from **45 → 52**
- Consistent seasonality: **July, April & May are peak months**

#### 🌍 Regions
- **California = 45%** of total revenue ⚠️ High concentration risk
- **Nevada (+38%)** and **Hawaii (+42%)** are fast-growing emerging markets
- California growth is slowing (+6.7%) while small states accelerate

#### 🏆 Products
- Company is fundamentally a **packaging & shipping business**
- **Air Cushion Machine** = top product at **$1.16M**
- Anti Static Bubble Wrap grew **+160%** in 2 years
- Secondary products (T-shirts, USB drives) declining — recommend review

#### 👥 Customers
- **0% Churn Rate** — no customer stopped buying over 3 full years ✅
- All customers belong to only **2 chains**: Wingtip Toys & Tailspin Toys ⚠️
- Tailspin Toys Nevada grew **+151%** 🔥

#### 💰 Employees
- **Sophia Hinton** = top performer at **$1.95M**
- **Jack Potter** = rising star with **+51% growth** in 2 years 🌟

---

### 5️⃣ Share Phase — Power BI Dashboard

#### Data Model
Star Schema with FactSale at the center connected to all 5 dimension tables.

#### DAX Measures
```
Total Revenue = SUM(FactSale[Total Excluding Tax])
Total Profit = SUM(FactSale[Profit])
Total Orders = DISTINCTCOUNT(FactSale[WWI Invoice ID])
Total Customers = DISTINCTCOUNT(FactSale[Customer Key])
Profit Margin % = DIVIDE([Total Profit], [Total Revenue])
Revenue Growth % = DIVIDE([Total Revenue] - CALCULATE([Total Revenue], PREVIOUSYEAR(...)), ...)
Avg Order Value = DIVIDE([Total Revenue], [Total Orders])
Known Customers Revenue = CALCULATE([Total Revenue], FactSale[Is_Unknown_Customer] = "No")
Loss Transactions = CALCULATE(COUNTROWS(FactSale), FactSale[Is_Loss] = "Yes")
```

#### Dashboard Pages
| Page | Visuals |
|------|---------|
| Overview | 4 KPI Cards + Line Chart + Bar Chart + Slicer |
| Sales & Territories | Treemap + Line Chart (Seasonality) + Line Chart (Growth) + Slicer |
| Products | Line Chart + Bar Chart (Revenue) + Bar Chart (Quantity) + Slicer |
| Customers | Line Chart + Scatter Chart + Churn Rate Card + Slicer |
| Employees | Bar Chart + Line Chart + Matrix + Slicer |

---

## 🎯 Key Insight

> *"The company is a successful packaging & shipping business with loyal customers and consistent growth. However, there is a dangerous concentration risk — 45% of revenue comes from one state (California) and all customers belong to only two chains. The future lies in expanding into Nevada, Hawaii & Oregon while focusing on rising sales stars."*

---

## 🛠️ Tools Used

- **Excel & Power Query** — Data cleaning & transformation
- **Power BI** — Data modeling, DAX & dashboard design

---

## 👩‍💼 Acknowledgement

Special thanks to **Eng. Shimaa Gamal** for her guidance and supervision throughout this project.

---

## 📊 Project Type

Midterm Exam | Data Analytics Training Program | **Orange Egypt**
