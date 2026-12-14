# HR Analytics & Workforce Intelligence (Power BI)

An end-to-end HR Analytics graduation project built for the **Digital Egypt Pioneers Initiative (DEPI) — Data Analytics Track**. The project transforms historical HR records (**2012 – 2022**) into an interactive 3-page Power BI dashboard designed to monitor workforce structure, uncover key attrition drivers, and evaluate employee performance and satisfaction.

---

## Dataset Overview
* **Scope:** 1,470 employee records and 6,709 performance reviews across 5 relational CSV tables (covering **2012 – 2022**).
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

## Repository Contents
* **[Graduation_Project.pbix](./Graduation_Project.pbix):** Full interactive Power BI dashboard with the Star Schema data model and DAX measures.
* **[Final Project Report.pdf](./Final%20Project%20Report.pdf):** Complete analytical documentation covering business questions, workforce findings, and HR recommendations.
* **Defense Presentation:** Project walkthrough, methodology, and executive summary slides.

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
