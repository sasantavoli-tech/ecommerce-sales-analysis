# E-Commerce Sales Data — Cleaning, EDA & Business Intelligence Dashboard

![Dashboard Preview](dashboard_preview.png)

## 📌 Project Overview
This project transforms a messy, unstructured e-commerce dataset (103 raw records) into a clean, reliable analytical asset. The goal goes beyond basic data cleaning: it aims to validate data integrity, resolve systemic inconsistencies, and uncover actionable business metrics that reflect the true performance of the e-commerce operations. The final output is an interactive Excel dashboard designed for executive decision-making.

## 🛠️ Tools & Technologies
*   **Python (Pandas, NumPy):** Data cleaning, profiling, feature engineering, and transformation.
*   **Matplotlib & Seaborn:** Data visualization and exploratory data analysis (EDA).
*   **Microsoft Excel (PivotTables, PivotCharts, Slicers):** Interactive Management Dashboard construction.
*   **Jupyter Notebook:** Development and documentation environment.

## 📂 Project Structure & Files
*   `messy_ecommerce_sales_data.csv`: Raw, unstructured input dataset.
*   `E-Commerce_Analysis_Pipeline.ipynb`: Complete Python notebook covering CRISP-DM steps.
*   `Ecommerce_Analysis_Report.xlsx`: Final formatted Excel workbook containing:
    *   **Dashboard:** Interactive charts with Slicers for dynamic filtering.
    *   **Pivot Table:** Aggregated summaries (by Category, Year, and Status).
    *   **Cleaned Data:** The final, analysis-ready dataset (100 unique records).
    *   **Data Audit:** Side-by-side comparison of raw vs. cleaned values.
    *   **Errors & Outliers:** Log of detected anomalies and extreme outliers.
    *   **Summary of Findings:** Table of issues identified and actions taken.
*   `Ecommerce_Analysis_Report.html`: A standalone HTML version of the analysis (code hidden) for quick viewing.
*   `dashboard_preview.png`: Screenshot of the Excel dashboard.
*   `README.md`: This file.

## 🚀 Key Steps & Methodology (CRISP-DM)
1.  **Business & Analytical Framing:** Defined key metrics (Revenue, AOV, Cancellation/Return Rates).
2.  **Data Acquisition & Initial Profiling:** Audited missing values, duplicates, non-numeric entries (e.g., "four hundred", "4a"), and messy categories.
3.  **Data Cleaning & Standardization:** 
    *   Standardized text and mapped inconsistent categories.
    *   Fixed negative values and removed extreme price outliers.
    *   Recalculated `Total` based on cleaned `Price` and `Quantity`.
    *   Parsed mixed date formats.
4.  **Feature Engineering:** 
    *   Transformed categorical `Status` into binary dummy variables and distributed financial values.
    *   Categorized prices into Low, Medium, and Premium tiers.
    *   Extracted temporal features (Quarter, Day of Week).
5.  **Exploratory Data Analysis (EDA):** 
    *   Visualized financial and order volume trends (Placed vs. Delivered).
    *   Analyzed top products, category market share, and order health.
    *   Examined payment method distributions.
6.  **Business Insights & Recommendations:** Summarized actionable strategies for inventory, logistics, and payment optimization.

## 📊 Key Business Findings
*   **Revenue Concentration:** Revenue is heavily driven by specific categories (Sports and Clothing) and top-tier products ("Shoes", "Yoga Mats").
*   **Operational Gap:** A significant gap exists between total placed orders and delivered orders, with high cancellation/return rates in specific months.
*   **Price Tier Insight:** The "Premium" tier generates the highest realized revenue despite having fewer orders.
*   **Weekend Effect:** Sales spike significantly on Saturdays and Sundays.
*   **Payment Preferences:** Digital payments (Credit Card, Bank Transfer, PayPal) show strong adoption; Cash on Delivery (COD) has the lowest success volume and higher cancellation tendency.

## ▶️ How to Run
1.  Clone the repository: `git clone https://github.com/sasantavoli-tech/ecommerce-sales-analysis.git`
2.  Install dependencies: `pip install pandas numpy matplotlib seaborn openpyxl xlsxwriter`
3.  Open the notebook: `jupyter notebook E-Commerce_Analysis_Pipeline.ipynb`
4.  Run all cells.
5.  For the final dashboard, open `Ecommerce_Analysis_Report.xlsx` in Microsoft Excel.

## 📄 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author
**Sasan Tavoli**
www.linkedin.com/in/sasan-tavoli-64179857 | https://github.com/sasantavoli-tech
