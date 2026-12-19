# Business Process Optimization & Efficiency Dashboard

## Deliverables
- `Business_Process_Optimization_Dashboard.xlsx` — Excel workbook with 150 synthetic task records, KPI formulas, charts, and improvement prompts.
- `process_data.csv` — source dataset for Power BI.
- `Measures_DAX.dax` — DAX measures to create in Power BI.
- `Power_Query_M_Code.txt` — optional Power Query transformation script.
- `PowerBI_Theme.json` — importable report theme.
- `POWER_BI_BUILD_GUIDE.md` — step-by-step report setup.

## Dataset fields
Task ID, Process, Step, Department, Start Time, End Time, Cost (INR), Status, Owner, Duration Hours.

All records and names are fictional sample data for educational/portfolio use.

## KPI definitions
- Total Tasks: count of task-step records.
- Completion Rate: completed task records / total task records.
- Average Step Time: mean duration of a recorded step.
- Total Process Cost: sum of recorded costs.
- Average Cost per Task: total cost / number of task records.
- Pending / In Progress Tasks: counts by status.

Important: the dataset is at task-step record level. Average Step Time is not end-to-end process lead time. Average Cost per Task is not cost per unique end-to-end process.

## AI disclosure
This is an analytics and decision-support dashboard. The recommendations are rule-based prompts; no trained AI model is included. Do not claim predictive AI functionality unless you build and validate a model separately.
