# Task 1 – Factory downtime dashboard (Tableau)

## Objective

Analyse Daikibo's machine telemetry to identify the factory with the most potential downtime and the machine types contributing most in that factory.

## Dashboard views

1. **Downtime per Factory** – compares the `Unhealthy` measure across factories.
2. **Downtime per Machine Type** – shows machine-type downtime for the factory selected in the first view.

The task defines the `Unhealthy` measure as 10 minutes for each unhealthy status, representing potential downtime since the previous telemetry message. In the supplied screenshot, LaserWelder is the largest visible machine-type bar, followed by LaserCutter.

## Evidence included

- `dashboard-submission.pdf` – the supplied one-page dashboard screenshot.
- `dashboard-preview.png` – a complete crop of the dashboard for quick viewing.

## Limitations

The screenshot's factory labels are truncated, so the highest-downtime factory is not named here. A static image cannot independently verify the dashboard filter interaction. No Tableau `.twb`/`.twbx` workbook or raw telemetry dataset was supplied; this repository does not claim to contain an editable Tableau workbook.
