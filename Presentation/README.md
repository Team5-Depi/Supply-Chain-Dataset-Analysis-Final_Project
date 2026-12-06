# Presentation

This directory contains the final graduation project presentation deck, styled in the project's green-and-gold Power BI theme.

## Contents

- `Supply_Chain_Dataset_Analysis_Presentation.pptx`: 25-slide presentation covering:
  1. **Cover:** Project title, "Supply Chain Dataset Analysis & Interactive Dashboard".
  2. **Mind Readers Team (Team 5):** Team roster and leadership.
  3. **Business Problem and Objectives:** Sales & profit tracking, shipping delays, cancellation hotspots, data preparation, and the business purpose.
  4. **Dataset Overview:** Raw (53 cols) → Cleaned (34 cols, 180,519 rows, 0 nulls) across 164 countries, 23 regions, 5 markets, 50 categories, and 11 departments.
  5. **Variables Selected by Domain:** Order, Shipping, Destination, Customer & Product, and Financial fields.
  6. **Project Workflow:** 6-stage end-to-end execution across team members.
  7. **Data Cleaning Code (1/3):** Column drops from the cleaning notebook.
  8. **Data Cleaning Code (2/3):** Row, column, null and duplicate checks, the missing-value report, and text/date conversion.
  9. **Data Cleaning Code (3/3):** IQR outlier check and export of the cleaned CSV.
  10. **Data Preparation:** Missing values, duplicate fields, and the 11 EDA business questions.
  11. **SQL Server Database Design:** `stg_dataco`, `fact_order_items`, and 18 dimensions.
  12. **Snowflake Schema (1/2):** Customer and delivery-status dimensions.
  13. **Snowflake Schema (2/2):** Fact table, order/product/date dimensions, and the shipping-mode and delivery-status keys.
  14. **Core DAX Measures:** Total Sales (`36.78M`), Total Profit (`3.97M`, `12%`), Late Delivery (`57.33%`), and Cancel Rate (`2.00%`) with the DAX functions behind each one.
  15. **DAX Analysis: Sales (Q1–Q2):** Monthly sales trend and leading markets.
  16. **DAX Analysis: Products (Q3–Q4):** Top categories by sales and by profit.
  17. **DAX Analysis: Costs and Delivery (Q5–Q7):** Net sales vs. costs, late delivery by shipping mode, and the delivery-status split.
  18. **DAX Analysis: SLA and Payments (Q8–Q9):** Scheduled vs. real days by SLA, and cancellation by payment type.
  19. **DAX Analysis: Cancellations (Q10–Q11):** Market and category cancellation hotspots.
  20. **Predictive Modeling (3 Targets):** 6-stage leakage-free pipeline, `84.9%` Precision (`Late Delivery Risk`), `R² = 0.392` (`Days for Shipping Real`), and `R² = 0.023` (`Benefit per Order`).
  21. **Predictive Modeling (Model Comparison):** Comparison table of the evaluated models across the three targets.
  22. **Dashboard Overview:** KPI cards, the three dashboard pages, and slicers.
  23. **Insights and Recommendations:** SLA recalibration, cancellation hotspots, top profit drivers, and early-warning alerts.
  24. **Conclusion:** SQL Server + Python cleaning + Power BI/DAX + predictive modeling summary.
  25. **Thank You:** Closing Q&A slide.
