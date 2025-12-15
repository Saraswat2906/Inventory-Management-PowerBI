# Workshop Management Dashboard (Power BI + PostgreSQL)

## 📊 Project Overview

This project is an advanced, interactive **Business Intelligence dashboard** designed to analyze the performance of a **Workshop Management System**.

It connects **live** to a PostgreSQL database using **DirectQuery**, ensuring all visualizations reflect **real-time, up-to-the-second data**. The dashboard incorporates advanced interaction modeling, dynamic KPI switching using bookmarks, and deep-dive product-level analysis.

---

## 🚀 Key Features

### 1️⃣ Real-Time Data Connectivity
- **DirectQuery Mode**  
  No data is stored inside the Power BI file. All visuals query the PostgreSQL database live.
- **On-Premises Data Gateway**  
  Enables secure querying of a local PostgreSQL database from the Power BI Service.

---

### 2️⃣ Advanced Interactive Analysis
- **Dynamic KPI Panels**  
  Toggle between:
  - **Total Metrics**: Revenue, Profit, Orders  
  - **Average Metrics**: AOV, Avg Profit, Avg Items  
  Implemented using **Power BI Bookmarks** to avoid visual clutter.
- **Product Comparison Tool**  
  Allows users to select up to **5 products** and compare them side-by-side, isolated from global filters.
- **Time Intelligence**  
  Dedicated slicers for:
  - Year
  - Half-Year
  - Quarter
  - Month  
  Powered by a SQL-based **Date Dimension**.

---

### 3️⃣ Visualizations Included
- **Revenue & Profit Trends**  
  Line charts with custom tooltips displaying AOV and Order Count.
- **Seller Performance**  
  Leaderboard highlighting top-performing sellers.
- **Operational Health**  
  Doughnut charts for:
  - Order Status (Completed vs Cancelled)
  - Payment Status & Refund Rates
- **Geographic Distribution**  
  Revenue distribution mapped by customer location.

---

## 🛠️ Data Architecture

The data model follows a **Star Schema** optimized for analytical workloads.

### Fact Tables
- **Orders** – Central transaction table (who, when, from whom)
- **Order_Items** – Line-level transaction details
- **Payments** – Payment transactions and statuses
- **Transaction_Log** – Audit trail for payment hashes

### Dimension Tables
- **Products** – Item details, pricing, and COGS
- **Category** – Product hierarchy
- **Customers** – Buyer demographics and location
- **Sellers** – Vendor/workshop staff information
- **Date Table** – SQL-based view for time intelligence

---

## 📐 Key Measures (DAX)

```DAX
Total Revenue = SUM(Order_Items[total_price])

Total Cost = SUM(Order_Items[quantity] * Products[cogs])

Total Profit = [Total Revenue] - [Total Cost]

AOV (Avg Order Value) = 
DIVIDE([Total Revenue], DISTINCTCOUNT(Orders[order_id]))
