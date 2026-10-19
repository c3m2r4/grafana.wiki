# Grafana Dashboard Documentation & Evidence Capture

This wiki documents the `grafana` project: a read-only workflow for inventorying Grafana dashboards, recording observable dashboard configuration, and creating reviewable evidence captures from a local lab environment.

## Project Goals

- Build a clear dashboard inventory with folders, UIDs, panels, and capture status.
- Document panel configuration and query identifiers without overstating runtime coverage.
- Produce consistent screenshots for technical review and reporting.
- Keep source credentials, live values, and identifying lab details out of public documentation.

## Start Here

| Page | What it covers |
| --- | --- |
| [Dashboard Guide](Dashboard-Guide) | How to interpret the inventory and document panels accurately. |
| [Capture Workflow](Capture-Workflow) | Read-only collection, review, and evidence-handling process. |
| [Privacy & Redaction](Privacy-and-Redaction) | Rules for safely sharing dashboards, screenshots, and reports. |
| [Roadmap](Roadmap) | Planned documentation and quality improvements. |

## Repository Resources

- [`README.md`](https://github.com/c3m2r4/grafana/blob/main/README.md) — project scope, requirements, and known limitations.
- [`dashboard-inventory.csv`](https://github.com/c3m2r4/grafana/blob/main/dashboard-inventory.csv) — captured dashboard inventory.
- [`dashboard-documentation.md`](https://github.com/c3m2r4/grafana/blob/main/dashboard-documentation.md) — detailed panel and query observations.
- [`EXECUTION_REPORT.md`](https://github.com/c3m2r4/grafana/blob/main/EXECUTION_REPORT.md) — capture and verification summary.

## Scope & Safety

This project is designed for authorized, read-only observation of a controlled environment. A configured panel or saved query identifies intended monitoring coverage; it does not prove that every datasource returned complete data at capture time.

Before sharing evidence publicly, follow the [Privacy & Redaction](Privacy-and-Redaction) guidance. Do not upload credentials, access tokens, private endpoints, usernames, alert payloads, or unredacted screenshots from live environments.
