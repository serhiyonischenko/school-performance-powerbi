# School Performance Report (Power BI)

> **Course project** (GoIT Data Analyst, Power BI module). Dataset provided by the course (fictional students and grades). Tools: **Power BI Desktop, Power Query, DAX**.

A 5-page report on a school gradebook: average grades by grade type, class and student, negative grades, month-over-month change, year-to-date average and a forecast. The report interface is in English; Power BI Desktop menus in the screenshots are not shown.

![Academic Performance Overview](images/01_academic_performance_overview.png)

## Task
Build an analytical report from 6 CSV files: show academic performance by grade type, class, department and academic year, add DAX measures and time intelligence, and make the report navigable.

## Data and model
Six CSV files: `grades` (1,700 grades), `students`, `classes`, `teachers`, `subjects`, `periods`. Grade values go up to 12.

**Star schema:** the fact table `grades` is connected to the dimensions `students` (→ `classes`), `teachers`, `subjects`, `periods` and a custom `Calendar` table (many-to-one, single direction).

![Data model](images/05_data_model.png)

## What I did
1. **Power Query:** imported the CSV files, set column types, fixed the date locale (`birth_date`, `en-US`) and kept `zip_code` as text.
2. **Data model:** built the star schema and a `Calendar` table with DAX (`CALENDAR` + `ADDCOLUMNS`).
3. **DAX:** wrote **14 measures** and added **2 Quick Measures** — see [`DAX_measures.md`](DAX_measures.md). They include `CALCULATE` with `REMOVEFILTERS`, ratios with `DIVIDE`, `DATEADD` for the previous month and `TOTALYTD`.
4. **Time intelligence:** month-over-month change and year-to-date average. The Quick Measure for YTD is checked against a manual `YTD_Manual` measure on one chart.
5. **Report design:** one dark-red theme for all pages, page navigation buttons, slicers (*Academic year*, *Grade type*, *Department*), a drill-through page with a back button and a tooltip page.
6. **Analytics:** percentile lines and a forecast on the trend chart.

## Report pages
| Page | What it shows |
|---|---|
| **Academic Performance Overview** | KPI cards (average grade by grade type), average grade by state (map), number of grades by subject type and year, share of grades by type |
| **Class Performance** | 6 KPI cards, grades per class, negative grades by grade type with their share, month-over-month change |
| **Class Details** | Drill-through page: class → student matrix with average grades by grade type |
| **Analytics & Time Intelligence** | Trend with percentiles and forecast, share of grades by subject, monthly vs year-to-date average (Quick Measure vs manual DAX), month-over-month change |
| **MoM%_AG_Details** | Tooltip page with previous-month average and month-over-month change |

![Class Performance](images/02_class_performance.png)
![Class Details](images/03_class_details.png)
![Analytics & Time Intelligence](images/04_analytics_time_intelligence.png)

*The screenshots are taken with the academic year 2025–2026 selected, so KPI values depend on the slicer.*

## Repository
| Path | What it is |
|---|---|
| `powerbi/School_Performance_Report.pbix` | The report file (open in Power BI Desktop) |
| `DAX_measures.md` | All 16 measures and the Calendar table with explanations |
| `images/` | Page screenshots and the data model |

> **Note:** in the `.pbix` the CSV sources point to a local folder (`C:\Users\...\Downloads`), so *Refresh* will not work on another computer, but the imported data is stored inside the file and the report opens and works normally.

*Author: [Serhiy Onischenko](https://github.com/serhiyonischenko)*
