# HR Salary Analysis Dashboard

An interactive Excel dashboard that analyzes salaries across a 500-employee workforce, built with **Power Query**, the **Power Pivot Data Model**, **DAX measures**, **PivotTables**, **PivotCharts**, and **Slicers**.

> **File:** `Hr_Salary_Analysis.xlsx`

---

## Overview

The project answers common HR and compensation questions:

- How much does the company spend on salaries in total?
- How do average salaries differ by **department**, **location**, **education level**, and **job title**?
- Is there a relationship between **years of experience** and salary?
- How are employees and salaries distributed by **gender**?
- Who are the **top 10 highest-paid employees**?

## Key Numbers

| KPI | Value |
|---|---|
| Total Salaries | 4,962,657 |
| Employees | 500 |
| Departments | 7 (Finance, HR, IT, Marketing, Operations, R&D, Sales) |
| Locations | 7 (Denver, Fort Worth, Houston, Indianapolis, Philadelphia, San Jose, Seattle) |

## Workbook Structure

| Sheet | Purpose |
|---|---|
| **Analysis** | 13 PivotTables that feed the dashboard (KPIs, averages by dimension, gender split, top 10 lists) |
| **DashBoard** | Final interactive dashboard: 7 charts plus slicers |
| **Report** | Reserved for the written report / summary |

## Data Model

The data is loaded with Power Query and modeled in the Excel Data Model with two related tables.

**`Hr Salary`** (fact table)

| Column | Description |
|---|---|
| Employee ID | Unique employee identifier (e.g. `EMP0062`) |
| Name | Employee name |
| Department | Department name |
| Job Title | Employee's job title |
| Gender | Male / Female |
| Age | Employee age |
| Experience (Years) | Years of experience |
| Salary | Salary amount |
| Location | Office location |
| Education Level | High School, BSc, Master, PhD |
| Modified Salary | Adjusted salary column used in some calculations |

**`Job Class`** (lookup table): maps each `Job Title` to a `Job Level`, joined to `Hr Salary` on `Job Title`.

**DAX Measures:** `Employees`, `Departments`, `Locations`, `Salaries`, `Avg_Salary`

## Dashboard Contents

| # | Visual | Type |
|---|---|---|
| 1 | Average salary by location | Bar chart |
| 2 | Average salary by education level | Bar chart |
| 3 | Salary vs. experience correlation | Line chart |
| 4 | Average salary by department | Bar chart |
| 5 | Top 10 jobs by average salary | Bar chart |
| 6 | Salary share by gender | Doughnut chart |
| 7 | Employee share by gender | Doughnut chart |

**Slicers** (filter the whole dashboard): `Department`, `Job Title`, `Job Level`

## Key Findings

- **Departments:** Marketing has the highest average salary (about 1,658), and Finance has the lowest (about 1,223).
- **Locations:** Philadelphia leads (about 1,721), and Indianapolis is lowest (about 1,308).
- **Education:** High School holders show the highest average (about 1,561), and PhD holders the lowest (about 1,289).
- **Job titles:** Marketing Executive is the top-paying role by average salary (about 2,314), followed by Operations Manager (about 1,860).
- **Experience:** Average salary decreases as the experience bucket increases in this dataset, which is worth investigating further.
- **Gender:** Female employees account for about 52% of employees and about 53% of total salaries.

## Tools & Skills Demonstrated

- Microsoft Excel (Power Query, Power Pivot / Data Model)
- DAX measures
- PivotTables & PivotCharts
- Slicers for interactivity
- Dashboard design & data storytelling

## How to Use

1. Open `Hr_Salary_Analysis.xlsx` in **Microsoft Excel 2016 or later** (desktop version; Power Pivot and slicers are not fully supported in Excel Online or other spreadsheet tools).
2. Go to the **DashBoard** sheet.
3. Use the slicers (Department, Job Title, Job Level) to filter all charts.
4. To refresh the data: **Data → Refresh All**. This requires the original data source to be reachable by Power Query.

## Author

**Abdallah Salah**
