# HR Employee Attrition Analytics (Python + SQL + ML + Tableau)

An end-to-end workforce retention and attrition analysis combining **Python, SQLite, and Scikit-learn** for data preparation, SQL cohort aggregation, and predictive modeling with an **interactive Tableau dashboard** for executive exploration.

## Project Architecture (50/50 Backend & BI Split)
- **Data Cleaning & Feature Engineering (Python / Pandas):** Removed constant columns (`EmployeeCount`, `Over18`, `StandardHours`) across **1,470 employee records**, encoded `Attrition_Flag`, and engineered `Tenure_Band` (`0-2 yrs`, `3-5 yrs`, `6-10 yrs`, `10+ yrs`).
- **SQL Cohort Analysis (SQLite):** Ran grouped SQL queries across department, overtime, and compensation segments to quantify attrition risk.
- **Predictive Modeling (Scikit-learn):** Trained a balanced `RandomForestClassifier` pipeline (`OneHotEncoder` + numerical passthrough) and exported top feature importances (`MonthlyIncome`, `Age`, `DailyRate`, `TotalWorkingYears`, `OverTime`) for visualization.
- **Interactive Dashboarding (Tableau):** Built a multi-view `.twbx` dashboard featuring cross-filtering actions (`Use as Filter`) and global filters (`Department`, `Over Time`, `Job Role`).

## Key Findings
- **Overall Attrition Rate:** **16.12%** (237 of 1,470 employees).
- **Overtime Impact:** Employees working overtime show **30.53%** attrition compared to **10.44%** without overtime—spiking to **37.50%** for **Sales + OverTime = Yes**.
- **Early-Tenure Risk:** Employees in their first **0–2 years** experience **29.82%** attrition, dropping to **8.13%** for **10+ years** tenure.
- **Compensation Gap:** Median monthly income for departing employees is **$3,202** versus **$5,204** for retained employees.

## Dashboard Preview
![HR Attrition Dashboard](hr_attrition_dashboard.png)

## Repository Contents
- `HR_Employee_Attrition_Analysis.ipynb` — Google Colab notebook (cleaning, SQLite queries, Random Forest model, exports)
- `HR_Employee_Attrition.csv` — Raw HR dataset (1,470 records)
- `hr_attrition_tableau.csv` — Cleaned and feature-engineered dataset for Tableau
- `hr_feature_importances_tableau.csv` — Top Random Forest feature importances
- `HR_Employee_Attrition_Dashboard.twbx` — Packaged interactive Tableau workbook

## How to Run & Explore
1. **Notebook:** Open `HR_Employee_Attrition_Analysis.ipynb` in Google Colab or Jupyter and run all cells.
2. **Interactive Dashboard:** Open `HR_Employee_Attrition_Dashboard.twbx` in Tableau Desktop or Tableau Reader to filter by `Department`, `Over Time`, and `Job Role` or click any bar to cross-filter views.
