# Report

This directory contains the unified final graduation project report for the Supply Chain Dataset Analysis project.

## Contents

- `Supply_Chain_Dataset_Analysis_Report.pdf`: 29-page report written to the IEEE SRS format, covering:
  - **1. Introduction:** purpose and project goal, scope & methodology, references, and an overview of the workflow.
  - **2. Overall description:** product perspective (dataset and preparation, the SQL Server Snowflake schema with `stg_dataco`, `fact_order_items` and 18 dimension tables, and the bilingual HTML web application), the 11 analytical questions plus the 3 prediction questions, stakeholder analysis, and risks & mitigation.
  - **3. Specific Requirements:** the four green-themed Power BI dashboard pages (`Overview`, `Sales & Profit`, `Shipping & Cancel Rate`, `Predictive`) with a figure for each, the user flow, tools and technologies, and design principles.
  - **4. Supporting information (appendixes):**
    - **Project Planning:** team roles.
    - **Exploratory Data Analysis & Key Findings:** overall KPIs and all 11 business questions paired with their Power BI visuals and empirical answers.
    - **Predictive Modeling:** leakage-free 6-stage pipelines (`StandardScaler`, `OneHotEncoder`, `Forward SequentialFeatureSelector (cv=3)`, `GridSearchCV`), confusion matrix, tuned decision trees, actual vs. predicted plots, and model-comparison tables across the three targets (`Late Delivery Risk`, `Days for Shipping Real`, `Benefit per Order`), including the Random Forest / Gradient Boosting comparison.
    - **Conclusion and Business Recommendations:** early warning alerts (~85% Precision), SLA recalibration, COGS/carrier data enrichment, and key variables to monitor.
