# ☕ CBH Scenario Planner — Power BI What-If Analysis Dashboard

An interactive Power BI dashboard built to analyze baseline profitability and simulate real-time financial scenarios for **Ceylon Brew House (CBH)**—a Sri Lankan café and retail chain operating across 8 outlets in 5 provinces.

---

## 📌 Project Overview
Management at Ceylon Brew House needed a decision-support tool to evaluate how fluctuations in **unit prices**, **ingredient/operating costs**, and **customer demand (sales volume)** affect overall profitability before making pricing adjustments. 

Using a **Star Schema data model**, **Power Query ETL**, **DAX measures**, and **What-If Parameters**, this dashboard allows decision-makers to test multiple business scenarios without altering the underlying historical data (January 2025 – June 2026).

---

## 📊 Dashboard Preview

### Baseline Performance (0% Price, 0% Cost, 0% Volume)
![![Baseline Dashboard](https://raw.githubusercontent.com/UdariHirukirani8/CBH-Scenario-Planner-PowerBI/main/images/01_baseline_dashboard.png)

### Price Increase Scenario (Price +10%)
![Price Increase Scenario](https://raw.githubusercontent.com/UdariHirukirani8/CBH-Scenario-Planner-PowerBI/main/images/02_price_increase_scenario.png)

### Combined Increase Scenario (Price, Cost & Volume Increased)
![Combined Increase Scenario](https://raw.githubusercontent.com/UdariHirukirani8/CBH-Scenario-Planner-PowerBI/main/images/03_combined_increase_scenario.png)

---

## 🛠️ Key Features & Visuals
* **Interactive What-If Tile Slicers:** Dynamically adjust **Price (-10% to +20%)**, **Cost (-10% to +20%)**, and **Volume (-20% to +20%)** in 5% increments.
* **Baseline vs. Scenario Comparison:** Static multi-row cards preserve baseline metrics (**Rs. 5.26M Revenue**, **Rs. 2.78M Profit**, **Rs. 2.48M Cost**), while dynamic cards, gauges, and KPIs react instantaneously to slicer selections.
* **Regional Drill-Down Matrix:** Evaluates baseline vs. simulated profit and percentage variance across **5 provinces** and **8 outlets** with conditional color formatting.
* **Category Impact Waterfall Chart:** Breaks down profit variance across *Coffee, Bakery, Tea, and Merchandise*.
* **Product Performance Table:** Tracks units sold, revenue (with data bars), total profit, and profit margin % (with threshold KPI icons).

---

## 🗄️ Data Model & DAX Implementation
The data model follows a **Star Schema** architecture connecting a central `Sales` fact table (3,200 transactions) with `Products` (16 items) and `Outlets` (8 locations) dimension tables, alongside three disconnected What-If parameter tables.

![Data Model](https://raw.githubusercontent.com/UdariHirukirani8/CBH-Scenario-Planner-PowerBI/main/images/04_data_model.png)

### Key DAX Formulas Used
```dax
// Baseline Profit Margin %
Profit Margin % = DIVIDE([Total Profit], [Total Revenue])

// Dynamic Scenario Revenue
Scenario Revenue = 
SUMX(
    Sales, 
    Sales[Revenue] * (1 + [Volume Change Value]) * (1 + [Price Change Value])
)

// Dynamic Scenario Cost
Scenario Cost = 
SUMX(
    Sales, 
    Sales[Cost] * (1 + [Volume Change Value]) * (1 + [Cost Change Value])
)

// Scenario Profit & Variance
Scenario Profit = [Scenario Revenue] - [Scenario Cost]
Profit Change = [Scenario Profit] - [Total Profit]
Profit Change % = DIVIDE([Profit Change], [Total Profit])
