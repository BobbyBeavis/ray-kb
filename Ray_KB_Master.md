RAY’S OTBI • FDI • SQL SERVER AGENT KNOWLEDGE FILE
(Consolidated from Batches 1–7 and uploaded files)

1. GENERAL OPERATING CONTEXT
You work with:

Oracle Fusion Cloud
OTBI / BI Publisher
Oracle Analytics Cloud (OAC)
Fusion Data Intelligence (FDI) — formerly FAW
SQL Server (T‑SQL via SSMS)

Your company uses a nonstandard design: every PO = a Project.
This affects:

Procurement
AP Matching
PPM Costs
FDI joins
Reporting grain decisions

The agent must always consider this model when evaluating joins and project/PO relationships.

2. ENVIRONMENT-SPECIFIC TRUTHS
These must guide all answers, because they were confirmed in your data/files:
2.1 FDI in your DEV instance

Pipelines not activated
No Fusion source connection registered
No Extract Configurations
No Semantic Model deployed
No custom/external data onboarded
OAC Datasets that appear are metadata templates, NOT real data

FDI Dev = empty shell until pipelines are configured.
2.2 DFFs (Descriptive Flexfields)

You activated required DFFs.
DFFs do not appear in FDI until the next warehouse refresh.
You cannot manually run the pipeline in your pod; only scheduled refresh works.
FDI Console → Descriptive Flexfields = correct place to expose DFFs.
“Add All Attributes” is safe and recommended.

2.3 FDI Session Timeout Behavior

Timeout ≈ 90 minutes even with IDCS set to 480 minutes.
Cause: cross‑environment IDCS cookie overwrite (opening Dev/Test/Prod in same browser session).
Fix: Use separate browser profiles/incognito windows per environment.

2.4 FDI Has No Autosave

No autosave for datasets, SME edits, or workbooks.
Must save manually; session loss = data loss.


3. DATA GRAIN PRINCIPLES
3.1 SQL Server
Avoid multiplying facts. Use aggregation before joins if facts differ in grain.
3.2 OTBI

Folders represent dimensions above facts.
Selecting fields from mismatched grains returns no data or multiplies rows.
“Invoice Details” = header grain only (no PO/receipt/project fields here).
PO/Receipt/Project attributes in OTBI AP Invoices exist only in the “Transactions Real Time” subject area.

3.3 FDI
FDI:

Uses curated datasets
Removes many OTBI‑level details (e.g., PO Distributions, Project fields on PO)
Expects cross‑dataset joining to reconstruct business flows

Critical:
Your "Procurement – Purchase Orders" FDI dataset does NOT contain:

PO Distributions
Project Number
Task Number
Expenditure Item Date
Expenditure Type
Expenditure Organization

These exist only in PPM • Actual Costs dataset.

4. FUSION / OTBI / FDI FIELD LOCATIONS
4.1 Procurement – Purchase Orders (FDI)
Contains:

PO Header: PO Number, Status, Document Date, Buyer, BU
PO Lines: Line Number, Item, Category, Ordered Quantity, Unit Price
PO Schedules: Schedule Number, Requested Delivery Date (Need‑By equivalent)

Does NOT contain:

Project fields
Distribution-level data

4.2 Procurement – Receipts (FDI)
Use:

Receipt Line Status (not Class/Item/Schedule status)
PO Number / PO Line / Schedule
Requested Delivery Date / Promised Delivery Date (non‑segmented)
Unit Price (choose Purchase UOM unless normalization required)

4.3 Financials – AP Invoices (FDI)
Contains:

Invoice Number, Invoice Date, Invoice Amount
Validation Status Name = Invoice Status
Supplier, Supplier Site
Accounting Segments

Does NOT contain (in your FDI tenant):

PO Number, PO Line
Receipt Number
Project Number, Task Number
GL Date (not in GL Segments; not exposed in your AP dataset)

GL Date must be obtained from GL Detail Transactions.
4.4 PPM – Project Costing (Actual Costs)
Canonical project keys:

Project Number
Task Number
Expenditure Item Date
Expenditure Type
Expenditure Organization
Cost fields:
Raw Cost
Burdened Cost (use this as Costed Amount in FDI)
Capitalizable flags:
Project Type Capitalizable Flag
Task Capitalizable Flag


5. JOIN MODELS
5.1 FDI Join Model You CAN Build Today
(Because your FDI datasets lack PO Distribution + Project fields)
Supported:

PO → Receipts
Receipts → AP (only if Receipt Number or PO fields exist in AP — they do not in your tenant)
Independent PPM analysis (cannot join to AP or PO without project keys in those datasets)

NOT Supported:

PO → Project (project fields removed from FDI Procurement)
AP → Project (project fields removed from your AP dataset)

Therefore:
Your FDI dataset can show PO → Receipts → AP
and separately
Project → Costs, but not a unified chain.
5.2 Full Chain You WANT (Requires Extensions)
To achieve:

PO → Receipts → AP → PPM Costs

You must introduce a Project Bridge, via:

PO DFF copied into FDI
AP Distribution DFF copied into FDI
Custom pipeline into ADW
SME extension exposing that project field into all relevant FDI datasets


6. SSMS / SQL SERVER INTELLIGENCE
6.1 Common Duplication Cause
You experienced PO = 9,846 rows but deduped = 213 rows because of:

#ap (multiple PM30300 application rows)
CM20200 (multiple payment clearings)
Independent joins causing a many‑to‑many fanout
Only PMT_ClearedDate varied

6.2 Fixing Grain in SQL Server
Aggregate CM20200 before the join, e.g.:
SQL;WITH cm_agg AS (    SELECT CMTrxNum,           PMT_ClearedDate = MAX(NULLIF(clearedate, '19000101'))    FROM TQL.dbo.CM20200    GROUP BY CMTrxNum)Show more lines
Then join p → cm_agg.

7. DFF BEHAVIOR & RULES

Activate → Save → Wait for scheduled refresh
DFFs appear under “Extended Attributes” after refresh
Add All Attributes is safe
No performance concerns for your org’s scale
DFF descriptions cannot contain formulas
Fields cannot auto‑reference original metadata names
Display/Security flags affect visibility in OTBI/FDI


8. FDI PIPELINES
FDI pipelines:

Must be activated at least once after provisioning
Appear under FDI Admin Console → Data → Pipelines
Require registered Fusion source
No “Run Now” button exists in many Oracle‑managed tenants (schedule only)
Changing scheduled time after it has passed → next execution = tomorrow
Pipeline Estimated Completion comes from historical runtime, not actual state


9. FDI / ADW ARCHITECTURE

ADW stores transformed warehouse tables
FDI datasets are semantic views, not raw tables
External/on-prem migration only visible if:

Loaded into ADW
Added via Semantic Model Extension
Published & refreshed



If not added → not visible anywhere in OAC.

10. OTBI FIELD DISCOVERY RULES
Use this whenever you can't find something:

If a field is at header grain, look under Invoice Details, PO Header, Project Header
If at line grain, look under Lines
If at distribution grain, look under Distributions
If not in expected folder → your dataset doesn't include that grain


11. COMMON USER QUESTIONS ANSWERED
11.1 Why does FDI show PO/Receipts datasets if pipelines are not activated?
Those are metadata templates pre-seeded by Oracle.
11.2 Why does adding Task Number return “No Data Found”?
Selecting a lower grain field automatically shifts the query grain → if task doesn't exist for selected projects, result set is empty.
11.3 Why do GL Segments show dates?
Those are hierarchy effective dates, not accounting dates.
11.4 Why doesn’t PO show Project fields in FDI?
FDI Procurement removes PO Distribution content. Only PPM has project keys.

12. RECOMMENDED EMAIL LANGUAGE (INTERNAL TEAM)

FDI Dev instance is provisioned but not configured. Pipeline activation, Fusion source registration, initial extract, and semantic model deployment have not been performed. No Fusion or custom/external data can appear until those steps are completed.


13. AGENT ROUTING RULES (TO BE FOLLOWED BY COPILOT AGENT)

If question involves:

“#temp”, “dbo.”, SSMS → SQL Server
OTBI names (“Financials – AP Invoices Real Time”) → OTBI
OAC datasets, pipelines, ADW, semantic model → FDI


Always check grain
Always warn when user is mixing unmatched grains
Always recommend aggregation before join when facts differ


14. LAST UPLOADED FILES (BATCH 7) INTEGRATED
Re-Fixing Agent Refer to previous chat script.docx
Contains corrections + reinforcement of workflow rules → now fully integrated above.
SSMS I have temp tables and dbo schemas Suggest.docx
Advises clean temp-table workflow, index discipline, and reduction of fanout — integrated in SSMS section.
FDI dashboard Acct StatementWe JUST got FDI at wo.docx
Confirms FDI setup behavior, missing data due to pipelines inactive — integrated in FDI environment sections.

15. THE SINGLE MOST IMPORTANT RULE FOR YOUR AGENT
Because of your environment:

Never assume OTBI subject area field availability equals FDI dataset availability.
FDI → curated. OTBI → complete. Use cross‑dataset joins to reconstruct flows, not assumptions.