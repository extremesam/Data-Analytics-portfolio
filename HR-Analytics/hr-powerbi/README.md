# HR Analytics — Power BI Build Pack (Part 1)

## 1. Load the data (Home ▸ Get Data ▸ Text/CSV, one query each)
| Table | File | Rows | Role |
|---|---|---|---|
| FactEmployee | data/FactEmployee.csv | 460 | one row per employee |
| DimDepartment | data/DimDepartment.csv | 10 | department + function group |
| DimCalendar | data/DimCalendar.csv | 7,671 | 2004–2024, mark as Date table |

Power Query: set `Hire Date`, `Snapshot Date`, `Date` to **Date**; scores, ages, salary to **Whole number**; keep text columns as Text.

## 2. Relationships (Model view)
- DimDepartment[Department] 1 ──▶ * FactEmployee[Department]  (single direction)
- DimCalendar[Date] 1 ──▶ * FactEmployee[Hire Date]  (single direction)

## 3. Sort-by-column (Column tools ▸ Sort by column)
Age Group→Age Group Sort · Tenure Band→Tenure Band Sort · Salary Band→Salary Band Sort · Risk Band→Risk Band Sort · Performance Rating→Performance Sort · Education Level→Education Sort · Business Travel→Travel Sort · Pay Position→Pay Position Sort (after you add that column)
Then paste `DAX_Measures.dax` (columns first, then measures). Create a blank table `_Measures` to hold them.

## 4. Report pages
1. **Executive Overview** — cards: Total Employees, Active, Attrition Rate, Flight Risk Employees, Payroll at Risk, Avg Tenure. Bar: Attrition Rate by Department (colour by `Attrition Colour`). Column: Attrition Rate by hire year (DimCalendar[Year]). Slicers: Department, Location, Gender.
2. **Attrition Drivers** — Attrition Rate by Tenure Band, Salary Band, Job Satisfaction Score, Age Group; matrix Age Group × Department (heat colouring); decomposition tree on Attrition Flag.
3. **Flight Risk (Active only)** — filter page to Employment Status = Active. Donut of Risk Band, scatter Risk Score vs Annual Salary (size = Tenure), table of High/Critical employees with drill-through to an employee card. Cards: Star Performers at Risk, Payroll at Risk.
4. **Pay & Performance** — Compa Ratio by Department, Attrition by Pay Position, Min/Avg/Max salary by Job Role, Performance Rating × Pay Position.
5. **Engagement & Workload** — satisfaction, WLB, overtime, travel, training. Frame as "what does *not* explain attrition."

## 5. Story the data tells (verified on the data)
- 48.5% of the 460 employees have left (223); 237 are active.
- **Early churn:** 0–1 yr tenure attrition 61% vs 36–39% for staff with 4+ yrs. 2023/24 hire cohorts: 59% / 63%.
- **Pay matters:** <90K bands 63% and 90–119K 59% vs 180K+ 33%. Paid >10% below role median: 60% vs 36% when >10% above.
- **Customer Support 66%** is the worst department; Data & Analytics 30% the best.
- **Active flight risk: 73 people (16 Critical), $9.4M payroll, 20 are Exceeds/Outstanding performers.**
- Job satisfaction is non-linear: score 2 → 68% attrition, scores 4–5 → 31–38%.
- Weak or no signal: gender (49% vs 48%), overtime (51% vs 48%), manager rating, work-life balance. Say so on the page; it's a credibility point.

## 6. Data caveats to state in your documentation
- Synthetic dataset; 48.5% attrition is far above real-world norms.
- Tenure ("Years at Company") is measured at **31 Dec 2024** for everyone; there is no exit date, so attrition cannot be trended by month. The hire-year view is a cohort view.
- Risk Score exists for leavers too; all risk KPIs here use active staff only.
- 21 employees have tenure that implies they started work before age 18.
- Salary is in USD in the source (column said "$") although locations are Nigerian.
