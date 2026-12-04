# Week 7 Submission Guide — Track E: Project Management

**Project:** Remote Work Intelligence Platform (RWIP) — 2020 and 2021 survey datasets  
**Prepared by:** Opeyemi Princess Dothan  
**Status date:** 4 December 2026  
**Planning baseline:** 41 working days, provisionally 4 January–1 March 2027

## 1. Project purpose

This submission documents the project-management approach for a proposed Remote Work Intelligence Platform using two annual remote-work survey datasets. It covers initiation, requirements, data inspection and preparation, analysis workstreams, dashboard delivery, testing, documentation, presentation and handover.

This is a project-management planning and control submission. It does **not** claim that the dashboard, machine-learning model, generative-AI assistant or integrated platform has been built, tested, accepted or deployed.

## 2. Main submission files

- `Week_7_Track_E_Project_Management_Submission_v7.docx` — corrected project report.
- `Week_7_Track_E_Project_Management_Workbook_v7.xlsx` — WBS, 41-day schedule, dependencies and CPM, milestones, budget, risks, quality, stakeholders, simulated progress, change log, closure and data profile.
- `RWIP_Week7_Source_Data_Dictionaries_and_Mapping_Register_v3.xlsx` — source dictionaries, exact header comparison, preliminary question crosswalk and safeguards.
- `RWIP_Source_Data_Inspection_and_Validation_Summary.docx` — structural inspection evidence; not application or UAT testing.
- `Week_7_Track_E_Final_Presentation.pptx` — 10-slide presentation.
- `Week_7_Track_E_Presentation_Speaker_Notes.docx` — presentation script.
- `README_Week_7_Track_E.md` — this guide.

## 3. Folder structure

```text
Week 7 – Opeyemi Princess Dothan – Track E/
├── 01 – Project Management Report/
│   └── Week_7_Track_E_Project_Management_Submission_v7.docx
├── 02 – Project Management Workbook/
│   └── Week_7_Track_E_Project_Management_Workbook_v7.xlsx
├── 03 – Data Dictionaries and Mapping/
│   └── RWIP_Week7_Source_Data_Dictionaries_and_Mapping_Register_v3.xlsx
├── 04 – Jira and Confluence Evidence/
│   └── Current screenshots of RWIP Jira issues and Confluence pages
├── 05 – Testing and Validation/
│   └── RWIP_Source_Data_Inspection_and_Validation_Summary.docx
├── 06 – Final Presentation/
│   ├── Week_7_Track_E_Final_Presentation.pptx
│   ├── Week_7_Track_E_Presentation_Speaker_Notes.docx
│   └── Recorded 5–10 minute presentation (still to be recorded)
├── 07 – README and Submission Guide/
│   └── README_Week_7_Track_E.md
└── 08 – Original Source Datasets/
    ├── 2020_rws (1).csv
    └── 2021_rws (1).csv
```

## 4. Data and validation notes

The inspected source files contain 1,507 rows × 73 columns (2020) and 1,512 rows × 109 columns (2021). Missing cells are 1,958 (1.78%) in 2020 and 30,191 (18.32%) in 2021. No missing or duplicate Response IDs were observed within either file.

The two annual files are separate samples. `Response ID` is not a cross-year person key and must not be used to join respondents. Header similarity is only a candidate signal: semantic question equivalence has not yet been approved. Missing values must not be silently recoded as “No”; question-level denominators and eligibility rules must be checked.

The validation summary records structural source-file checks and selected data-quality flags. It is **not** evidence of dashboard, model, AI assistant, integration or user-acceptance testing.

## 5. Schedule, dependencies and budget

The current network plan is 41 working days, provisionally mapped to 4 January–1 March 2027. It assumes Monday–Friday and excludes weekends only; public holidays are not yet excluded. The provisional critical path is:

`S01 → S02 → S03 → S04 → S05 → S06 → S10 → S11 → S12`

The ML, GenAI and dashboard workstreams run in parallel with remote-working analysis and each have five working days of total float before testing. This is not yet a resource-levelled commitment; confirm specialist capacity and the working calendar before sponsor approval.

The illustrative budget is ₦18,400,000. It has **not** been re-estimated for the revised 41-working-day schedule and is not approved funding or actual expenditure.

## 6. Outstanding work before final submission

- Confirm named owners, specialist capacity, public holidays and the schedule baseline with the Sponsor.
- Re-estimate the budget against confirmed resource loading and rates.
- Obtain Data Lead / Research Lead approval of semantic question mappings before comparative analysis.
- Complete the technical workstreams and retain reproducible evidence.
- Run integration, system and user acceptance testing after the components exist.
- Update Jira/Confluence statuses only when supported by actual evidence.
- Record the required 5–10 minute presentation.
- Obtain sponsor acceptance and complete the handover/closure evidence.

**Submission status:** The project-management planning artefacts and source-data inspection evidence are prepared. Technical build, application testing, recorded presentation and sponsor acceptance remain outstanding and must not be represented as complete.
