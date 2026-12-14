# HR Analytics & Workforce Insights Dashboard (Power BI)

An end-to-end HR Analytics graduation project built for the **Digital Egypt Pioneers Initiative (DEPI) — Data Analytics Track**. The project transforms raw HR records into an interactive 3-page Power BI dashboard designed to monitor workforce demographics, uncover key attrition drivers, and evaluate employee performance and compensation equity.

---

## Dataset Overview
* **Scope:** 1,470 employee records and 6,709 performance reviews across 5 relational CSV tables.
* **Core Entities:** Employees (`Employee`), Performance Evaluations (`PerformanceRating`), and a dedicated Calendar Table (`Dim_Date`).

---

## Technical Architecture & Modeling
* **Data Modeling:** Built a clean **Star Schema** connecting fact and dimension tables for optimal query performance.
* **Advanced DAX:** Implemented custom DAX measures covering **Attrition Rate**, **Total Payroll**, **Satisfaction Ratings**, and **Training Utilization**, utilizing **Role-Playing Dimensions** via `USERELATIONSHIP()` to handle multiple date relationships seamlessly.
* **Data Preparation:** Cleaned, transformed, and validated all source tables using **Power Query**.

---

## Dashboard Structure (3 Pages)
1. **Executive Workforce Overview:** High-level KPIs tracking headcount, active vs. attrited employees, payroll distribution, and demographic breakdowns.
2. **Attrition Deep-Dive:** Root-cause analysis isolating key turnover drivers including overtime load, business travel frequency, and promotion gaps.
3. **Performance Matrix:** Evaluation of employee ratings, training utilization, job satisfaction, and compensation equity across departments.

---

## Key Analytical Focus Areas
* **Workforce Demographics:** Distribution by department, job role, education level, and tenure.
* **Attrition Drivers:** Quantifying the direct impact of frequent travel, excessive overtime, and delayed promotions on employee turnover.
* **Compensation & Performance:** Identifying pay equity patterns and aligning training utilization with performance scores.

---

## Repository Contents
* **Power BI Dashboard (`.pbix`):** Full interactive report with Star Schema model and DAX measures.
* **Defense Presentation (`.pptx` / `.pdf`):** Project walkthrough, methodology, and executive findings.
* **Analytical Report (`.pdf` / `.docx`):** Detailed documentation of business questions, data findings, and strategic HR recommendations.

---

## Tools & Technologies
* **Microsoft Power BI** (Data Visualization & Interactive Reporting)
* **Power Query** (ETL & Data Cleaning)
* **DAX** (KPI Calculations & Time Intelligence)
* **Star Schema Data Modeling**

---

## Project Team (Team KKAM)
* **Khaled Hossam**
* **Kareem Waleed**
* **Amr Ibrahim**
* **Mohamed Awad**
