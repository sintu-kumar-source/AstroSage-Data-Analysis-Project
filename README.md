# AstroSage Call Centre Performance & Data Analysis

## Dashboard Preview

![AstroSage Dashboard](AstroSage_Dashboard.webp.png)

**Project type:** Data Analysis | **Data period:** December 2023 – January 2024  
**Prepared by:** Sintu Kumar

## Project Overview

This project analyses AstroSage call-centre data to understand interaction volume, operational performance, customer satisfaction, revenue and guru-level performance. It includes an Excel analysis workbook, project documentation and a presentation summarising the findings and a proposed ₹1 crore investment allocation.

The analysis uses the supplied AstroSage dataset and the feedback-corrected calculations documented in the project files. The workbook retains the original raw-data sheet and uses a separate cleaned-data sheet for analysis.

## Project Files

| File | Description |
|---|---|
| `AstroSage_Data_Analysis.xlsx` | Excel workbook containing the raw and cleaned data, question-wise analysis, calculation evidence, dashboard and feedback change log. |
| `AstroSage_Project_Documentation.docx` | Written answers, methodology, findings and references to supporting analysis sheets. |
| `AstroSage_Project_Presentation.pptx` | Presentation of the problem statement, methodology, key findings, recommendations and investment allocation. |

## Key Questions Covered

- What is the structure of the dataset, including its tables and attributes?
- How should missing and inconsistent values be checked and prepared for analysis?
- How does call volume change by day, month and hour?
- What are the operating costs and revenue by consultation type?
- How many repeat callers are there, and what share of calls do they represent?
- How do ratings vary by month, consultation type, platform and guru?
- What is the relationship between call duration and customer satisfaction?
- How can workload, service quality and operational performance be monitored through a dashboard?
- How could a proposed ₹1 crore investment be allocated across improvement areas?

## Selected Findings

The following figures are reported in the submitted documentation and presentation:

| Metric | Finding |
|---|---:|
| Total dataset records | 28,027 |
| Call records | 8,508 |
| Average daily call volume | 250.24 |
| Highest monthly call volume | 8,090 (December 2023) |
| Lowest monthly call volume | 418 (January 2024) |
| December 2023 operating cost (astrologer earnings for Call records) | ₹73,925.84 |
| Repeat callers | 1,277 |
| Repeat-call share (calls after each repeat caller's first call, divided by 8,508 Call records) | 57.35% |
| Average rating | 2.93 |
| Correlation between call duration and rating | Approximately -0.0005 |
| Feedback-benchmark average calls per agent per day | 1.86 |

These figures are included as reported project results; refer to the workbook and documentation for definitions, formulas and calculation evidence. In particular, the 1.86 calls-per-agent-per-day figure follows the teacher-feedback benchmark of 8,366 eligible calls, 132 agents and 34 calendar dates. The workbook separately records 8,508 Call records and 111 distinct guru IDs.

## Data Preparation and Methodology

The project documentation describes the following preparation steps:

1. Kept the raw data sheet unchanged.
2. Created a cleaned-data sheet for further analysis.
3. Removed `_id`, `user`, `guru`, `isWhiteListUser`, `queue` and `statementEntryId` from the cleaned data, as specified in the feedback.
4. Checked missing and inconsistent values and checked for duplicate rows; no duplicate rows were found.
5. Created a cleaned `timeDuration` field using the available start and end time data.
6. Checked for common spreadsheet formula errors and retained genuine missing values as blanks where appropriate.

The analysis uses spreadsheet functions including `COUNTIF`, `SUMIF`, `SUMIFS`, `AVERAGE`, `AVERAGEIFS`, `CORREL`, `FILTER` and `QUERY`, as documented in the workbook.

## Excel Dashboard

The workbook includes an AstroSage call-centre performance dashboard covering demand, customer satisfaction, revenue and guru performance. Its native Excel slicers include:

- Date
- Website
- Consultation Type

The workbook's feedback change log states that the dashboard's KPI cards and charts are connected to the slicer-driven calculation ranges. Open the workbook in **desktop Microsoft Excel** to use the native slicers; they may not appear or function in Google Sheets or preview applications.

## Investment Allocation

The presentation proposes the following allocation of ₹1 crore:

| Area | Proposed allocation |
|---|---:|
| AI & Automation | ₹30,00,000 |
| Agent Training & Development | ₹20,00,000 |
| Workforce & Workload Management | ₹20,00,000 |
| Quality Monitoring & Customer Feedback | ₹15,00,000 |
| Data Analytics & Dashboard | ₹10,00,000 |
| Contingency / Continuous Improvement | ₹5,00,000 |
| **Total** | **₹1,00,00,000** |

This is a proposed allocation presented in the project, not a claim that the dataset proves the causal impact of any one investment option.

## How to Review the Project

1. Start with `AstroSage_Project_Documentation.docx` for the questions, written answers and methodology.
2. Open `AstroSage_Data_Analysis.xlsx` to review the source data, cleaned data, question-wise calculations, dashboard and feedback change log.
3. Open `AstroSage_Project_Presentation.pptx` for a concise overview of the findings and recommendations.

## Notes and Limitations

- The analysis covers the supplied data period of December 2023 to January 2024; January is a partial-month comparison in the presentation.
- The dataset supports descriptive analysis, but it does not establish that hiring, training or technology changes caused particular outcomes.
- The presentation notes that no separate AstroGuru benchmark was included in the supplied files, so no unsupported numeric comparison is claimed.
- Refer to the relevant workbook sheets for detailed calculations and scope definitions, especially where the teacher-feedback benchmark differs from raw-data counts.

---

*Created as the project README for the AstroSage portfolio repository.*
