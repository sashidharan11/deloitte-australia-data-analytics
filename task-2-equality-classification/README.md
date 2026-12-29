# Task 2 – Equality-score classification (Excel)

## Objective

Add an `Equality class` for each factory/job-role equality score using the exercise's three categories.

## Formula logic

```excel
=IF(ABS(C2)<=10,"Fair",IF(ABS(C2)<=20,"Unfair","Highly Discriminative"))
```

- `ABS(score) <= 10`: Fair
- `10 < ABS(score) <= 20`: Unfair
- `ABS(score) > 20`: Highly Discriminative

## Workbooks included

- `equality-table-submitted.xlsx` preserves the uploaded workbook as supplied.
- `equality-table-portfolio-copy.xlsx` is a portfolio-ready copy of the supplied workbook. The source workbook contained the formula in D2 and D3; its remaining class labels were values. I checked all 37 rows against the threshold logic and found no mismatches. In this portfolio copy, the same formula is filled down through D2:D38 so a reviewer can inspect the calculation for every record. The classification labels and totals are unchanged.

## Results

- Fair: 19 records
- Unfair: 11 records
- Highly Discriminative: 7 records

See `analysis/findings-and-limitations.md` at the repository root for the factory breakdown and interpretation limits.
