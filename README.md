# Hospital Analytics Dashboard | Power BI Project
https://github.com/anupama2816/Hospital-Analytics-Dashboard/blob/main/Hospital-Analytics-Dashboard/screenshots/Doctor%20Performance.png

An end-to-end Power BI project that turns five raw hospital tables into a single data model and a four-page interactive dashboard. It answers four management questions: **who the patients are, how busy the hospital is, where the money is stuck, and how the doctors perform.**

**Data period:** 2019 – 2023 | **Tool:** Microsoft Power BI Desktop (Power Query, DAX) | **Author:** Anupama

---

## Table of Contents
1. [Project Objective](#project-objective)
2. [Dataset](#dataset)
3. [Data Cleaning & Transformation](#data-cleaning--transformation)
4. [Data Model](#data-model)
5. [DAX Measures & Calculated Columns](#dax-measures--calculated-columns)
6. [Dashboard Pages](#dashboard-pages)
7. [Interactive Features](#interactive-features)
8. [Key Insights & Recommendations](#key-insights--recommendations)
9. [Repository Structure](#repository-structure)
10. [How to Open the Project](#how-to-open-the-project)
11. [Future Improvements](#future-improvements)

---

## Project Objective

A hospital stores patients, admissions, doctors, departments and bills in separate tables, so management cannot easily see the full picture. This project combines them into one Power BI model and builds four dashboards to:

| Page | Goal |
|---|---|
| **Patient Insights** | Understand the patient profile, readmission and chronic-condition rates |
| **Hospital Operations** | Monitor admissions, length of stay and bed occupancy |
| **Financial Performance** | Track billing, collections and outstanding payments |
| **Doctor Performance** | Evaluate doctor workload, rating and experience |

## Dataset

The data was downloaded from a GitHub repository as **5 Excel tables** (about 282,000 rows in total), covering **79,231 patients**, **100,847 admissions**, **1,500 doctors** and **40 departments**.

| Power BI table | Source file (in `data/`) | Rows | Columns | Description |
|---|---|---|---|---|
| `Patients_tbl` | `patients.xlsx` | 79,231 | 12 | Patient profile and outcomes (age, gender, city, state, insurance type, flags) |
| `Encounters_tbl` | `Encounters.xlsx` | 100,847 | 11 | Hospital stays (fact table): dates, department, doctor, length of stay, cost |
| `Billing_tbl` | `billing.xlsx` | 100,847 | 6 | One bill per stay: procedure cost, insurance paid, patient paid, payment status |
| `Doctors_tbl` | `doctors.xlsx` | 1,500 | 6 | Doctor details: specialization, experience, rating |
| `Department_tbl` | `departments.xlsx` | 40 | 5 | Department name, floor, bed capacity, occupancy rate |

**Data types:** text (IDs and categories), integer (age, LOS_days, bed_capacity, 0/1 flags), decimal (costs, ratings, occupancy rate) and date (admit_date, discharge_date). The flag columns store 1 = Yes and 0 = No, so the share of 1s gives rates such as readmission % and chronic patient %.

## Data Cleaning & Transformation

All cleaning was done in **Power Query**.

| Issue found | Column | Fix |
|---|---|---|
| 740 missing values and 9 different spellings (M, F, male, FEMALE …) | `gender` | Proper case, M/F changed to Male/Female, blanks set to *Unknown* |
| 7,907 missing values and mixed spellings (Self-Pay, self pay, Ayushman …) | `insurance_type` | Trim, clean, proper case, merge variants, blanks set to *Unknown* |
| Placeholder scores: -1 (1,282 rows) and 99 (1,308 rows) | `satisfaction_score` | Replaced with null so averages are not distorted |
| Duplicate rows and repeated IDs | All tables | Checked every table and primary key: 0 duplicates |
| Data types and map support | All tables | Set text, number and date types; added `Country = India` |

The Encounters, Billing, Doctors and Department tables had no missing values, so only data types were set there.

## Data Model

The model is a **star schema** with `Encounters_tbl` as the fact table and the other tables as dimensions.

| Relationship | Cardinality | Cross-filter |
|---|---|---|
| Patients → Encounters (`patient_id`) | 1 : many | Both |
| Doctors → Encounters (`doc_id`) | 1 : many | Both |
| Department → Encounters (`dept_id`) | 1 : many | Both |
| Billing → Encounters (`encounter_id`) | 1 : 1 | Both |
| Date_tbl → Encounters (`admit_date`) | 1 : many | Single (active) |
| Date_tbl → Encounters (`discharge_date`) | 1 : many | Inactive |
| Doctors → Department (`dept_id`) | many : 1 | Inactive |

The two inactive relationships are intentional: they avoid ambiguous filter paths in the model.

## DAX Measures & Calculated Columns

All measures are stored in a dedicated table, `calculated_tbl`.

**Main measures**

| Measure | Meaning |
|---|---|
| `total_patients` | Number of patients (count of `patient_id`) |
| `readmission_rate` | Share of patients with `readmit_flag = 1` |
| `chronic_patients` | Share of patients with `chronic_flag = 1` |
| `total_admissions` | Number of hospital stays (rows in Encounters) |
| `average_los` | Average length of stay in days |
| `avg_bed_occupancy_%` | Bed-weighted occupancy: Σ(beds × occupancy) ÷ Σ(beds) |
| `total_admissions_ly` | Admissions in the same period last year (`SAMEPERIODLASTYEAR`) |
| `total_bill`, `total_insurance_paid`, `total_patient_paid`, `total_collected` | Billing and payment totals |
| `outstanding_amount` | Billed minus collected, for bills not marked *Paid* |
| `collection_rate_%`, `insurance_coverage_%`, `avg_cost_per_procedure` | Finance ratios |
| `total_doctors`, `total_encounters`, `avg_doctor_rating`, `avg_experience_years`, `encounters_per_doctor` | Doctor performance |

**Calculated columns and tables**

| Column | Logic |
|---|---|
| `age_group` | 0-17, 18-35, 36-50, 51-65, 65+ (`SWITCH`) |
| `insurence_category` | Government Scheme, Insurance Company, Self Pay, Unknown (`SWITCH` + `IN`) |
| `stay_length` | LOS under 3 days = Short, 3-6 = Medium, 7+ = Long |
| `admission_mode` | Emergency or Non-Emergency from `emergency_flag` |
| `experience_category` | 0-5, 5-10, 10-20, 20+ years |
| `Date_tbl` | Calendar table (`CALENDAR`) with year, month and day |

**DAX functions used:** CALCULATE, DIVIDE, VAR / RETURN, SUMX, SUM, AVERAGE, COUNTROWS, SWITCH, IF, CALENDAR, FORMAT, SAMEPERIODLASTYEAR.

## Dashboard Pages

Every page uses the same layout: header, left navigation, slicer strip, 3 KPI cards and 4 visuals. Theme: dark green header and navigation, soft pink KPI cards and visual panels, hospital image and leaf motif.

| Page | KPI cards | Main visuals |
|---|---|---|
| **Patient Insights** | Total patients (79,231), Readmission rate (24.69%), Chronic patients (40.10%) | Top insurance types, patients by admission type, top cities (treemap), patients by age group |
| **Hospital Operations** | Avg length of stay (4.12 days), Total admissions (100,847), Avg bed occupancy (68.56%) | Top 5 departments by bed occupancy, patients by length of stay, yearly admissions, Decomposition Tree (*Factors influencing admission*) |
| **Financial Performance** | Total billed (11.81 B), Outstanding amount (2.29 B), Insurance payment (7.32 B) | Billing by year, billed amount by payment status, top procedures by billing |
| **Doctor Performance** | Total doctors (1,500), Avg doctor rating (3.73), Total encounters (100,847) | Doctors and rating by specialization, experience vs rating, top doctors by encounters, encounters by experience |

### Screenshots

**Patient Insights**

![Patient Insights](screenshots/Patient%20Insights.png)

**Hospital Operations**

![Hospital Operations](screenshots/Hospital%20Operations.png)

**Financial Performance**

![Financial Performance](screenshots/Financial%20Performance.png)

**Doctor Performance**

![Doctor Performance](screenshots/Doctor%20Performance.png)

## Interactive Features

- **Slicers:** year, month, insurance type, department, floor, payment status, specialization
- **Top N filters:** top 10 cities, top 5 departments, top 5 procedures, top 3 doctors
- **Drill down and up:** year to month on trends; insurance category to individual insurer
- **Cross-filtering:** clicking a visual filters the other visuals on the page
- **Drill-through:** Hospital page (department) → Doctor page
- **Bookmark and Clear All button:** a bookmark with all filters cleared, linked to a *Clear All* button
- **Navigation buttons:** sidebar buttons move between the four pages
- **AI visual:** Decomposition Tree that splits admissions by admission mode, department and age group

## Key Insights & Recommendations

| Finding | Recommendation |
|---|---|
| Admissions grew about 2.8 times, from 10,087 (2019) to 28,221 (2023) | Plan beds, staff and budget for continued growth |
| Cardiology and Hematology run at 97% occupancy, while Urology is at 42% | Rebalance beds and staff toward high-demand departments |
| Only about 0.8 B of 11.8 B billed is in *Paid* status; Overdue, Pending and Disputed bills hold about 11.0 B | Start collection follow-up, beginning with overdue and disputed bills |
| Half of patients are 65+ and 40% have a chronic condition | Strengthen geriatric and chronic-care programs |
| Some of the busiest doctors have low ratings (for example 92 encounters, rated 2.6) | Review workload and training for busy, low-rated doctors |

Other observations: only 6.7% of billed value is in *Paid* status, 24.7% of patients are readmitted, emergency admissions stay at about 32% every year, insurance covers about 62% of billing, and the overall collection rate is about 79%.

## Repository Structure

```
Hospital-Analytics-Dashboard/
├── README.md
├── Healthcare analysis.pbix                    # Power BI report (model, DAX and dashboards)
├── Hospital_Analytics_Power_BI_final.pptx      # Project presentation
├── data/
│   ├── patients.xlsx
│   ├── Encounters.xlsx
│   ├── billing.xlsx
│   ├── doctors.xlsx
│   └── departments.xlsx
└── screenshots/
    ├── Patient Insights.png
    ├── Hospital Operations.png
    ├── Financial Performance.png
    └── Doctor Performance.png
```

## How to Open the Project

1. Install **Power BI Desktop** (free, Windows).
2. Download or clone this repository so the `data/` folder is on your computer.
3. Open `Healthcare analysis.pbix` in Power BI Desktop.
4. If Power BI shows a data source error, go to **Home → Transform data → Data source settings**, click **Change Source** for each file, and point it to the matching file in the `data/` folder.
5. Click **Refresh**, then use the sidebar buttons to move between pages and the slicers to explore the data.

## Future Improvements

- Add **Key Influencers** to explain what drives readmission
- Extend drill-through to more pages, such as patient-level details
- Fix the last-year comparison (`total_admissions_ly`) so it works with year slicers
- Add report-page tooltips and mobile layout

## Author

**Anupama**: BSc Computer Science graduate, building a career in data analytics.

