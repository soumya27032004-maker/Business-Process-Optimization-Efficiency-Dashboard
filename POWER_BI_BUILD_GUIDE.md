# Build the Power BI Dashboard

## 1. Load the sample data
1. Open Power BI Desktop.
2. Select **Get Data → Text/CSV**.
3. Select `process_data.csv` and choose **Transform Data**.
4. Check that Start Time and End Time are Date/Time, Cost (INR) is Decimal/Currency, and Duration Hours is Decimal Number.
5. Select **Close & Apply**.
6. Rename the query/table to `ProcessData` if needed.

## 2. Create measures
1. Select the `ProcessData` table.
2. Choose **Modeling → New measure**.
3. Copy each measure from `Measures_DAX.dax` separately.
4. Format Completion Rate as Percentage, cost measures as Currency (₹), and time measures as Decimal Number.

## 3. Suggested one-page report layout
- Top row: Card visuals for Total Tasks, Completion Rate, Average Step Time (Hours), Total Process Cost (INR).
- Middle left: Clustered bar chart — Axis: Step; Values: Average Step Time (Hours).
- Middle right: Clustered column chart — Axis: Owner; Values: Total Process Cost (INR).
- Bottom left: Donut chart — Legend: Status; Values: Total Tasks.
- Bottom right: Bar chart — Axis: Process; Values: Average Cost per Task (INR) or Total Process Cost (INR).
- Add slicers for Department, Process, Owner, and Status.
- Add a date slicer using Start Time if time-based filtering is useful.

## 4. Apply theme
In Power BI Desktop: **View → Themes → Browse for themes**, then select `PowerBI_Theme.json`.

## 5. Add bottleneck analysis
Use a bar chart sorted descending by Average Step Time (Hours). The slowest average-duration steps are candidates for investigation, not automatically proven bottlenecks. Confirm with process owners and check waiting time, volume, and dependencies.

## 6. Save your report
Save the report as `Business_Process_Optimization_Dashboard.pbix` from Power BI Desktop. This package contains the Power BI-ready source data and report-building assets; a native PBIX file must be generated in Power BI Desktop.

## 7. Portfolio evidence
Capture screenshots of the overview page, lead time chart, owner cost chart, slicers, and insights page. State clearly that the dataset is synthetic.
