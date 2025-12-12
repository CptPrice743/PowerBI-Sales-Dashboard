# 📊 Interactive Sales Performance Dashboard

### Overview
This project is a comprehensive business intelligence dashboard designed to analyze sales performance, identify regional trends, and track profitability. The solution transforms raw transaction data into actionable insights, enabling stakeholders to make data-driven decisions regarding product performance and revenue growth.

### Dashboard Preview
![Dashboard Screenshot](./Sales%20Dashboard%20Screenshot.png)
*(Note: Interactive elements include slicers for Month and Payment Mode, and dynamic Top N filtering)*

---

### Tech Stack & Methodology
* **Visualization Tool:** Microsoft Power BI
* **Data Processing (ETL):** Power Query (M Language) for data cleaning, type conversion, and chronological sorting logic.
* **Data Modeling:** Star Schema implementation linking Transaction Data (`InputData`) with Master Data (`Product/Category`).
* **Analytics:** Advanced DAX measures for `Grand Profit`, `Profit %` (using `DIVIDE` for safe division), and dynamic aggregations.
* **UX/UI Design:** Custom wireframe and background layout designed in **Canva** to optimize information architecture and performance.

---

### Key Features
* **KPI Cards:** Real-time tracking of Total Sales, Total Profit, and Profit Margin.
* **Dynamic Slicers:** Interactive filtering by `Month` and `Payment Mode`.
* **Top N Analysis:** Automated identification of the **Top Product** and **Top Category** by revenue.
* **Trend Forecasting:** Time-series analysis of revenue growth across the fiscal year.
* **Custom Sorting:** Implemented specific sort logic to display months chronologically (Jan-Dec) rather than alphabetically.

---

### Repository Structure
```text
PowerBI-Sales-Dashboard
 ├── Sales Dashboard.pbix        # Source file (Power BI Desktop)
 ├── Sales Dashboard.pdf         # Static export for quick viewing
 ├── Sales Dashboard Screenshot.png
 ├── design                      # UX Assets
 │    └── dashboard_layout.png   # Custom background template
 └── README.md
