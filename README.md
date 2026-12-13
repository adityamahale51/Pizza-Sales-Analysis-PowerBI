# Pizza Sales Performance Analysis – Interactive Power BI Dashboard

![Power BI](https://img.shields.io/badge/BI-Power%20BI-yellow)
![Power Query](https://img.shields.io/badge/ETL-Power%20Query%20(M)-green)
![DAX](https://img.shields.io/badge/Analytics-DAX-blue)

## 1. Project Overview & Business Problem
An interactive, two-page **Power BI Business Intelligence report** analyzing a full year of retail pizzeria sales (**Jan 2015 – Dec 2015**), covering **21K+ customer orders**, **50K pizzas sold**, and **$817.86K in total revenue**.

The objective is to help store and menu managers identify peak ordering days and months, understand customer preferences across pizza categories and sizes, and optimize menu offerings by comparing top-performing items against underperforming SKUs.

---

## 2. Tools & Techniques Used
- **Power Query (ETL & Data Transformation):**
  - Cleaned transactional order timestamps to extract **Day of Week** and **Month** attributes for temporal trend analysis.
  - Standardized pizza category (`Classic`, `Supreme`, `Chicken`, `Veggie`) and size (`Large`, `Medium`, `Small`, `X-Large`, `XX-Large`) dimensions.
- **DAX (Data Analysis Expressions):**
  - Built core KPI measures: **Total Revenue ($817.86K)**, **Average Order Value ($38.31)**, **Total Orders (21K)**, **Total Pizzas Sold (50K)**, and **Average Pizzas Per Order (2.32)**.
  - Created `% of Sales` share measures and `TOPN` ranking filters to isolate the **Top 5** and **Bottom 5** pizzas across Revenue, Quantity, and Order Volume.
- **Dashboard UX & Navigation:**
  - Designed a **2-page interactive layout** with custom bookmark navigation buttons (`Home` ↔ `Worst / Best Seller`), dynamic `Pizza Category` and `Order Date` slicers, and narrative insight callout panels.

---

## 3. Key Analytical Findings
- **Overall Sales Performance:** Generated **$817.86K Total Revenue** from **21K Orders** (**50K Pizzas Sold**), maintaining an **Average Order Value (AOV) of $38.31** and **2.32 Pizzas per Order**.
- **Peak Ordering Windows:** Order volume peaked on weekends—specifically **Friday (3.5K orders)** and **Saturday (3.2K orders)**—while **July (1,935 orders)** and **May (1,853 orders)** recorded the highest monthly demand.
- **Category & Size Dominance:** The **Classic** category led both revenue share (**26.91%**) and volume (**14,888 pizzas sold**), while **Large** pizzas drove **45.89%** of total revenue.
- **Best vs. Worst Performers:**
  - **Top Performers:** *The Thai Chicken Pizza* generated the highest revenue (**$43K**), while *The Classic Deluxe Pizza* led in both total quantity (**2.5K pizzas**) and total orders (**2.3K orders**).
  - **Underperformers:** *The Brie Carre Pizza* ranked lowest across all three metrics (**$12K revenue**, **490 units**, **480 orders**), signaling a clear candidate for menu revision or promotional bundling.

---

## 4. Dashboard Preview

### 1. Home Overview – Trends, Category & Size Breakdown
![Pizza Sales Home Dashboard](pizza_dashboard_home.png)

### 2. Best & Worst Sellers Analysis
![Pizza Sales Best and Worst Sellers](pizza_dashboard_bestsellers.png)

---

## 5. Repository Structure
```text
Pizza-Sales-Analysis-PowerBI/
├── Pizza_Sales_Report.pbix             # 2-page interactive Power BI report
├── pizza_sales.csv                     # Transactional pizza sales dataset
├── pizza_dashboard_home.png            # Home overview dashboard screenshot
├── pizza_dashboard_bestsellers.png     # Best & worst sellers screenshot
└── README.md                           # Project documentation
