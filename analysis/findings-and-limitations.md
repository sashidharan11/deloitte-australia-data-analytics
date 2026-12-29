# Findings and limitations

## Task 1 – Factory downtime (Tableau)

### What the submitted dashboard shows

- A factory-level comparison using the `Unhealthy` downtime measure.
- A machine-type comparison for the factory selected in the dashboard.
- In the supplied screenshot, **LaserWelder** has the largest visible machine-type bar, followed by **LaserCutter**.

### Evidence limits

- The screenshot's factory category labels are truncated. The exact highest-downtime factory cannot be read confidently, so no factory name is claimed.
- Exact totals are not printed as data labels in the supplied screenshot; this repository does not claim precise values.
- The task asks for the factory chart to filter the machine-type chart, but that interaction cannot be independently tested from a static image.
- The evidence supplied is a PDF screenshot. No Tableau workbook or raw telemetry dataset was provided for this repository.

## Task 2 – Equality-score classification (Excel)

The source worksheet contains 37 factory/job-role records. The class labels were independently checked against the thresholds using the absolute equality score:

- `ABS(score) <= 10`: Fair
- `10 < ABS(score) <= 20`: Unfair
- `ABS(score) > 20`: Highly Discriminative

| Class | Count | Share |
|---|---:|---:|
| Fair | 19 | 51.4% |
| Unfair | 11 | 29.7% |
| Highly Discriminative | 7 | 18.9% |

### By factory

| Factory | Fair | Unfair | Highly Discriminative | Total |
|---|---:|---:|---:|---:|
| Daikibo Factory Meiyo | 4 | 4 | 3 | 11 |
| Daikibo Factory Seiko | 5 | 2 | 3 | 10 |
| Daikibo Berlin | 5 | 3 | 0 | 8 |
| Daikibo Shenzhen | 5 | 2 | 1 | 8 |

### Workbook validation note

The uploaded source workbook contained formulas in D2 and D3 only; the remaining class labels were stored values. All 37 stored labels matched the threshold logic with zero mismatches. The workbook included here is a portfolio copy in which the same formula is filled through D2:D38 for auditability. It preserves the same 37 classification results.

### Interpretation limits

These are classifications of the equality scores supplied in the exercise. They do not establish actual salary differences, identify individual employees, prove unlawful discrimination, or explain the cause of any score.
