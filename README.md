# Hospital Operations Analysis (Advanced Excel)

![Dashboard](dashboard.png)

**Business problem:** Hospital management wants department-wise patient load, length of stay, waiting time, billing and readmission risk in one tracker they can update daily.

By Arijit Majumder — MBA Data Analytics (EIILM Kolkata), fresher Data Analyst. Learning portfolio project.

## Key insights at a glance

| Metric | Value | What it means for the business |
|---|---|---|
| Patients analysed | 2,400 | Six months of admissions |
| Average length of stay | 4.0 days | Bed-days drive both cost and capacity |
| Average bill | ₹46,722 | Revenue per patient benchmark |
| 30-day readmission rate | 10.3% | Quality signal management watches closely |
| Busiest department | Cardiology (520 patients) | Where staffing pressure is highest |
| Longest average stay | Paediatrics (4.2 days) | Beds blocked longest here |
| Highest average wait | General Medicine (36.7 min) | Patient experience bottleneck |
| Short-stay readmission | 15.8% vs 7.5% | Discharging too early doubles readmission risk |

## How I built this — step by step

1. Defined KPIs with a hospital lens: load, stay, wait, bill, readmission — by department.
2. Built a 2,400-row patient dataset modelled on Kaggle healthcare structures, clearly labelled synthetic.
3. Cleaned and validated: date parsing, stay/bill range checks, department and payment-category consistency.
4. Built the Excel tracker: Patients sheet with formula-driven Bill Band (nested IF) and Stay Flag columns.
5. Added filters, freeze panes and conditional formatting highlighting waits above 90 minutes in red.
6. Built a Summary sheet using COUNTIF, AVERAGEIF and COUNTIFS so department KPIs update automatically when new patients are pasted in.
7. Designed the dashboard visual and verified every number against the CSV.

## Detailed findings and recommendations

### 1. Short stays readmit at 15.8% vs 7.5%

Patients discharged within 2 days return within 30 days at double the rate. Recommendation: discharge checklist + 48-hour follow-up call for short-stay patients.

### 2. Cardiology carries the highest load (520 patients)

Recommendation: protect cardiology staffing and bed allocation first during seasonal surges.

### 3. General Medicine has the longest waits (36.7 min average)

Recommendation: token/appointment smoothing and one extra triage nurse at peak hours.

### 4. Average stay 4.0 days, average bill ₹46,722

Recommendation: track bill per bed-day by department to spot where long stays are not matched by revenue.

### 5. Readmission overall 10.3%

Recommendation: set a department target below 8% and review every readmission case weekly.

### 6. Payment mix matters for cash flow

Cash vs insurance vs govt scheme split decides claim-processing workload. Recommendation: dedicated insurance desk for the highest-claim department.

### 7. The tracker updates itself

Because Summary uses COUNTIFS/AVERAGEIF, staff only paste new rows. Recommendation: lock formula cells and protect the Summary sheet before rollout.

## Files in this repo

| File | Purpose |
|---|---|
| `Hospital_Operations_Tracker.xlsx` | Formula-driven Excel tracker (Patients + Summary) |
| `dashboard.png` | Dashboard screenshot |
| `data/hospital_patients.csv` | Patient data (2,400 rows) |
| `README.md` | This file |

## How to reproduce / run

Open `Hospital_Operations_Tracker.xlsx`. Paste new patient rows into the Patients sheet — Bill Band, Stay Flag and the Summary KPIs calculate automatically. Waits over 90 minutes highlight red.

## Skills demonstrated

- Advanced Excel (COUNTIFS, AVERAGEIF, nested IF)
- Conditional formatting
- Healthcare operations KPIs
- Dashboard design

## What I learned

Excel becomes a real operations tool when the summary is formula-driven. Staff should never retype a KPI that a formula can maintain.

## Limitations and next steps

Synthetic data; no real patient information. Next steps: add doctor-wise load, bed occupancy by date, and a Power BI version for management.

## 60-second interview explanation

"I built a hospital operations tracker in Advanced Excel for 2,400 patients. Average stay was 4 days and readmission 10.3%, but short-stay patients readmitted at 15.8% versus 7.5% — discharging too early is costly. The Summary sheet uses COUNTIFS and AVERAGEIF so KPIs update automatically."

## LinkedIn post draft

2,400 patients. One uncomfortable finding: short-stay discharges readmit at 15.8% — double the rate of longer stays.

Built the whole tracker in Advanced Excel with self-updating department KPIs.

Should hospitals be measured on readmission, not just discharge speed?

#DataAnalyst #Excel #HealthcareAnalytics

## Methodology notes

- Every number in this README was computed directly from the CSV included in this repo; nothing is copied from articles or guessed.
- Data is clearly-labelled realistic synthetic data modelled on Kaggle dataset structures, because real company data is not public. The analysis workflow is identical to working on the real thing.
- Cleaning checks performed: row-count reconciliation, null scan, duplicate ID check, range checks on numeric fields, and category consistency checks.
- Charts were designed for a recruiter scanning in 10 seconds: KPI strip on top, four panels, one colour theme, value labels on bars.
- Recommendations are written the way I would present them to a manager: finding first, number second, action third.
- If this were production data, the next step would be automating refresh and adding row-level security / access control where relevant.
