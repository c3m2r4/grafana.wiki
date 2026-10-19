# Dashboard Guide

## Purpose

Use the dashboard inventory and documentation files to understand what is configured in the Grafana environment and what was captured during a review.

## Reading the Inventory

Each dashboard record may include:

- **Title and folder** — the dashboard’s logical placement.
- **UID or URL** — a stable reference for authorized local review.
- **Panels** — visualizations and their configured purpose.
- **Query identifiers** — observable metric or log references associated with each panel.
- **Capture status** — whether a screenshot or review record exists.

## Evidence Standard

Describe only what the review demonstrates:

- A dashboard is present and a panel is configured.
- A query or datasource reference is visible in the configuration.
- A capture represents a point in time using the selected time range.

Avoid claims that are not supported by the evidence, such as continuous coverage, guaranteed alert delivery, or complete datasource ingestion.

## Recommended Review Questions

1. Does the dashboard have a documented owner and operational purpose?
2. Are panels named clearly enough for an analyst to interpret them?
3. Are the datasource and query references appropriate for the stated objective?
4. Does the chosen time range provide sufficient context?
5. Has the exported evidence been sanitized for public sharing?

## Related Resources

- [Capture Workflow](Capture-Workflow)
- [Privacy & Redaction](Privacy-and-Redaction)
- [Repository dashboard documentation](https://github.com/c3m2r4/grafana/blob/main/dashboard-documentation.md)
