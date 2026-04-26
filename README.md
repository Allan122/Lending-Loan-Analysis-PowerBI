# 📊 Financial Risk Analysis - Power BI Dashboard

This repository contains a comprehensive Power BI dashboard designed to analyze and monitor financial risk within a loan portfolio. By transforming raw lending data into interactive visualizations, this project enables risk managers to identify default drivers, optimize underwriting thresholds, and minimize financial exposure.

---

## Repository Contents
- **`Risk_Analysis_Dashboard.pbix`**: The core Power BI file containing the data model, DAX measures, and visualizations.
- **`/Dashboard_Screenshots`**: High-resolution images of the dashboard pages for quick preview.
- **`Dashboard_Export.pdf`**: A static PDF export of the final dashboard layout.

---

## Problem Statement
Lending institutions often struggle to proactively identify high-risk loans hidden within massive datasets. Relying on static, end-of-month reporting leaves leadership blind to rapid shifts in portfolio health. This project solves that by providing a dynamic, macro-level view of loan performance, focusing heavily on the drivers behind "Bad Loans" (defaults and charge-offs).

---

## 🛠️ Tech Stack & Skills Demonstrated
- **Tool:** Power BI
- **Data Prep & ETL:** Power Query (Handling nulls, standardizing formats, creating conditional columns)
- **Data Modeling:** Star Schema design for optimized filtering and performance
- **Calculations:** Advanced DAX (Data Analysis Expressions) for dynamic KPIs and time-intelligence metrics
- **Visual Design:** UX/UI best practices for executive reporting

---

## Dashboard Features & Visualizations
1. **Executive KPI Ribbon:** High-level metrics including Total Loans, Total Funded Amount, and Percentage of Bad Loans.
2. **Risk Grade Distribution:** Analysis of default rates across loan grades (A through G).
3. **Debt-to-Income (DTI) Analysis:** Correlating high DTI ratios with increased default probabilities.
4. **Income vs. Default Matrix:** Evaluating how borrower income brackets impact loan repayment success.
5. **Geographic/Regional Risk:** Mapping risk exposure across different states or regions.

---

## Key Insights & Business Actions

**1. Insight: High Correlation Between DTI, Low Income, and Default Rates**
- **Risk Factor:** Borrowers with Debt-to-Income (DTI) ratios above 40% and those in lower income brackets are the primary drivers of "Bad Loans."
- **Business Action:** Tighten automated underwriting thresholds for Grade E and F loans. Implement dynamic interest rate pricing for applicants crossing the 35% DTI mark.

**2. Insight: Grade-Based Risk Discrepancies**
- **Risk Factor:** Grades E, F, and G show exponentially higher charge-off rates compared to A and B, severely impacting the overall portfolio yield.
- **Business Action:** Re-evaluate the criteria for approving lower-grade loans and consider reducing the maximum loan amount allowable for these tiers.

---

## Architecture Extension (GenAI Automation)
This Power BI dashboard serves as the macro-level analytical hub for this project. The insights generated here laid the foundation for a micro-level automation pipeline built using **n8n** and **LLaMA 3.3 70B**, which handles real-time executive risk alerting and customer-facing loan explanations. 

*(Note: The automation engine is housed in a separate repository).*

---
**Developed by:** Allan Alex
**Program:** AlmaBetter Data Science Master's
**Completion Target:** April 2026
