Accounts Receivable & Collections Analytics





Project Overview

An end-to-end financial and credit control analytics project analyzing invoice-level accounts receivable data to identify overdue exposure, evaluate aging concentration, and prioritize collections actions. The analysis models a strict historical portfolio snapshot as of 31 December 2024.
• Interactive BI Report: Open / Download Power BI File (`Accounts_Receivable_Collections_Analytics.pbix`)
• Audit & Pivot Workbook: Open / Download Excel File (`Accounts-Receivable.xlsx`)

Dashboard Preview


Power BI Interactive Report (Desktop & Mobile Layouts)


Desktop Executive View (Full Size)	Mobile Responsive View (Full Size)
<img src="./ar_dashboard_desktop.png" alt="AR Desktop Dashboard" width="600"/>
	<img src="./ar_dashboard_mobile.png" alt="AR Mobile Dashboard" width="210"/>


Microsoft Excel Analytical Dashboard (Full Size)

<img src="./ar_dashboard_excel.png" alt="AR Excel Dashboard" width="750"/>

Key Findings (as of 31 December 2024)

• 709 historical invoices were included in the reporting scope (after filtering out 191 future-dated invoices issued in 2025).
• 444 invoices (62.6%) were overdue as of the reporting date.
• 388 invoices (87.4% of all overdue invoices) fell into the 90+ days overdue bucket, indicating severe long-term delinquency concentration.
• 228 invoices were fully paid by the reporting date, and 37 invoices were not yet due.
• Currency Exposure: Overdue volume in the 90+ days bucket is led by EUR (83) and AUD (80), followed by GBP (78), USD (77), and CAD (70).

Business Recommendations

1. Immediate Escalation for 90+ Days Overdue: Prioritize the 388 invoices in the 90+ days category for senior collections review, payment-status verification, and structured recovery action.
2. Preventive Follow-Up on Early Delinquency: Enforce automated reminders for invoices in the 1–30 days (22) and 31–60 days (16) buckets to prevent migration into long-term debt.
3. Account-Level Risk Management: Focus credit review and dunning calls on top delinquent accounts (Globex, Initech, Soylent, Acme, and Umbrella).

Data Dictionary


Field Name	Type	Description
ARID
	Text	Unique invoice identifier (AR20000–AR20899).
Customer
	Text	Customer account name (Acme, Globex, Initech, Soylent, Umbrella).
InvoiceDate
	Date	Date the invoice was issued.
DueDate
	Date	Contractual payment due date (InvoiceDate + 45 days).
Amount
	Decimal	Original billed invoice amount in transaction currency.
Currency
	Text	Invoice currency code (AUD, CAD, EUR, GBP, USD).
Status
	Text	Recorded payment status (Open, Partial, Received).
ReceivedDate
	Date	Date full payment was received (blank if Open or Partial).
Terms
	Text	Contractual payment terms (Net 45).
DaysOverdue
	Integer	Days past DueDate as of 31 December 2024 (0 if paid or not due).
AgingBucket
	Text	Delinquency classification (Not due, 1-30 days, 31-60 days, 61-90 days, 90+ days, Paid by reporting date, Exclude).
HistoricalCheck
	Text	Point-in-time payment validation rule relative to 31 December 2024.
IncludedInReport
	Flag (1/0)	Scope indicator (1 = issued on or before 31 December 2024; 0 = future 2025 record).


Data Quality & Validation Framework (DQ01–DQ12)

Before building KPIs, 12 automated validation checks were executed in Excel:
• Completeness & Integrity (DQ01–DQ10): Verified 900 source records, 0 duplicate/missing IDs, 0 missing customer names, valid dates/amounts, approved currencies (AUD, CAD, EUR, GBP, USD), and status-to-received-date consistency (PASS).
• Historical Cutoff (DQ11): Flagged 191 future invoices issued in 2025 (CHECK) and excluded them from the 31 December 2024 snapshot.
• Aging Reconciliation (DQ12): Reconciled DaysOverdue and AgingBucket counts across Excel PivotTables and Power BI DAX measures (PASS).

Data Limitations & Analytical Scope

• Original Amounts vs. Open Balances: The source dataset records original invoice amounts rather than remaining unpaid balances or partial payment amounts.
• Multi-Currency Integrity: Historical FX rates are unavailable; therefore, monetary amounts are reported strictly by individual currency without cross-currency aggregation.
• Excluded Metrics: Days Sales Outstanding (DSO), true outstanding debt balance, and cash recovery rates are intentionally excluded to avoid misleading financial assumptions.

Repository Structure

• `Accounts_Receivable_Collections_Analytics.pbix` — Interactive Power BI report (Desktop & Mobile layouts) with DAX measures.
• `Accounts-Receivable.xlsx` — Excel workbook containing raw data, DQ01–DQ12 audit log, PivotTables, and dashboard.
• `ar_dashboard_desktop.png` — Power BI Desktop dashboard preview.
• `ar_dashboard_mobile.png` — Power BI Mobile layout preview.
• `ar_dashboard_excel.png` — Excel dashboard preview.

Tools & Skills Demonstrated

• Power BI & DAX: Data modeling, point-in-time filtering, dynamic KPI cards, conditional formatting, and responsive mobile layout.
• Microsoft Excel & Power Query: Data cleaning, rule-based historical classification, PivotTables, and automated QA checks.
• Credit Control & Financial Analysis: AR aging analysis, delinquency risk segmentation, and transparent reporting governance.
