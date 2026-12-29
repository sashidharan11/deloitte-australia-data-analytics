# Deloitte Australia – Data Analytics Virtual Job Simulation

A portfolio case study documenting work completed in the **Deloitte Australia Data Analytics virtual job simulation hosted on Forage**. The exercises use a fictional manufacturing company, Daikibo Industrials, and cover factory telemetry analysis and equality-score classification.

> This is a Forage virtual job simulation. It is not employment, an internship with Deloitte, or a live client engagement.

Official simulation: https://www.theforage.com/simulations/deloitte-au/data-analytics-s5zy

## Project at a glance

| Task | Objective | Tool | Evidence in this repository |
|---|---|---|---|
| Task 1 – Data analysis | Compare machine downtime by factory and machine type | Tableau | Submitted dashboard screenshot (PDF) and a complete preview image |
| Task 2 – Forensic technology | Classify factory/job-role equality scores | Microsoft Excel | Formula-completed portfolio copy of the supplied workbook |

## Task 1 – Factory downtime analysis (Tableau)

The task asks the participant to analyse Daikibo machine telemetry and identify the factory with the most downtime, then examine the machine types contributing most in that location.

The submitted dashboard screenshot contains two views:

- **Downtime per Factory** – compares the `Unhealthy` measure across factories.
- **Downtime per Machine Type** – shows the machine-type breakdown for the factory selected in the first view.

The task brief defines `Unhealthy` as 10 minutes for each unhealthy telemetry status, representing potential downtime since the previous telemetry message. The screenshot shows **LaserWelder** as the largest machine-type bar and **LaserCutter** as the next largest in the displayed breakdown.

**Evidence limits:** The factory labels are truncated in the screenshot, so this repository does not name the highest-downtime factory or claim exact totals. The task asks for the factory chart to filter the machine-type chart, but a static screenshot cannot independently prove that interaction. No editable Tableau workbook (`.twb`/`.twbx`) or raw telemetry dataset was supplied; neither is represented as included.

## Task 2 – Equality-score classification (Excel)

The supplied worksheet contains **37 factory/job-role records** with an equality score. The task asks for a fourth column that classifies each score into three categories. The threshold logic is based on the absolute score:

```excel
=IF(ABS(C2)<=10,"Fair",IF(ABS(C2)<=20,"Unfair","Highly Discriminative"))
```

- **Fair:** absolute score is 10 or less.
- **Unfair:** absolute score is greater than 10 and no more than 20.
- **Highly Discriminative:** absolute score is greater than 20.

### Classification summary

| Classification | Records | Share |
|---|---:|---:|
| Fair | 19 | 51.4% |
| Unfair | 11 | 29.7% |
| Highly Discriminative | 7 | 18.9% |
| **Total** | **37** | **100.0%** |

### Classification by factory

| Factory | Fair | Unfair | Highly Discriminative | Total |
|---|---:|---:|---:|---:|
| Daikibo Factory Meiyo | 4 | 4 | 3 | 11 |
| Daikibo Factory Seiko | 5 | 2 | 3 | 10 |
| Daikibo Berlin | 5 | 3 | 0 | 8 |
| Daikibo Shenzhen | 5 | 2 | 1 | 8 |

**Workbook transparency:** In the supplied source workbook, the formula was present in cells D2 and D3; the remaining classification cells contained values. I checked all 37 labels against the stated thresholds and found no mismatches. For this repository, the same formula has been filled down through D2:D38 in a clearly named portfolio copy so a reviewer can inspect the logic in every row. The classification results have not changed.

These labels describe the exercise's score categories. They do **not** independently establish actual salary differences, a legal finding of discrimination, individual employee outcomes, or the cause of any disparity.

## Skills practised

- Tableau data visualisation and dashboard layout
- Comparing operational downtime across locations and machine types
- Excel `IF` logic and absolute-value threshold classification
- Summarising structured data by category and factory
- Explaining analytical evidence and its limitations

## Repository contents

```text
.
├── README.md
├── analysis/
│   └── findings-and-limitations.md
├── task-1-tableau-downtime/
│   ├── README.md
│   ├── dashboard-preview.png
│   └── dashboard-submission.pdf
└── task-2-equality-classification/
    ├── README.md
    ├── equality-table-submitted.xlsx
    └── equality-table-portfolio-copy.xlsx
```

## Attribution and scope

- Simulation provider: Deloitte Australia
- Simulation platform: Forage
- Fictional company in the exercise: Daikibo Industrials
- Tools used in the submitted work: Tableau and Microsoft Excel

The `Websites.rar` files supplied during review are saved browser-page resources, not analytical deliverables, so they are not included in this public project repository. Only the relevant dashboard evidence and spreadsheet work are represented here. The repository does not imply Deloitte employment or endorsement.
