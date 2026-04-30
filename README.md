# Hospital-emergency-dashboard
Hospital Emergency Room Dashboard — Excel Analytics An interactive Excel dashboard analyzing hospital emergency room patient data across 2023–2024. Built to identify patient flow patterns, operational bottlenecks, wait time trends, and department referral performance — enabling data-driven decisions for hospital management.

TOOLS & TECHNOLOGIES
Microsoft Excel          Primary dashboard and reporting tool
Power Query              Data cleaning and transformation
Power Pivot              Data modeling — relationships between tables
DAX                      Custom measures (avg wait time, satisfaction score, admission rate)
Pivot Tables & Charts    Dynamic visualizations driven by slicers

DATASETS
Type: Hospital Emergency Room patient records
Period: 2023 – 2024
Total Patients: 9,216
Reporting: Monthly — dashboard updates dynamically based on month and year selected
Fields: Patient ID, age group, gender, admission status, wait time (minutes), satisfaction score, department referral, date

DATA MODEL AND CLEANING
Built relational data model in Power Pivot connecting multiple data tables
Cleaned and transformed raw records using Power Query — standardized date formats, removed inconsistencies, and ensured data quality across 9,216 patient records
Created DAX calculated measures for:
Average Wait Time (minutes)
Average Patient Satisfaction Score (out of 10)
Admission Rate %
Patient count by age group, gender, and department referral

DASHBOARD FEATURES
Year slicer — toggle between 2023 and 2024
Month slicer — filter any month (Jan–Dec) to view monthly performance
KPI cards — Total Patients, Avg Wait Time, Patient Satisfaction Score (updates with slicer)
Admission Status table — Admitted vs Not Admitted count and % of total
Patients attended within time — Donut chart showing 61% delay vs 39% within time
Patients by Gender — Male vs Female split (237 vs 227 in sample month)
Patients by Age Group — Bar chart across 7 age bands (0–4 to 70–79)
Department Referral breakdown — Horizontal bar showing referrals to General Practice, Orthopedics, Physiotherapy, Gastroenterology, Cardiology, Neurology, Renal

KEY BUSINESS INSIGHTS
- 61% of patients experienced delays — majority are not being attended within expected time
- Average wait time is ~35 minutes — indicates moderate but improvable ER throughput
- Patient satisfaction score is 5.09/10 — room for significant improvement in patient experience
- Admission rate is nearly 50/50 — 231 admitted vs 233 not admitted in sample month
- 252 patients referred to "None" — largest referral group, suggesting many cases are handled without specialist involvement or data is incomplete
- General Practice (91) and Orthopedics (67) are top referral departments — highest specialist load
- Age group 30–44 and 45–59 have highest patient volume — working-age adults are the primary ER users
- Gender split is nearly equal — 237 male vs 227 female, no significant gender skew

Author
Mohd Adnan
Data Analyst | Power BI | SQL | Excel
📧 md.adnan0070@gmail.com
