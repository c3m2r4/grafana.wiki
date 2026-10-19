# Capture Workflow

## Overview

The capture workflow inventories dashboards through the Grafana API and records browser-based evidence from an authorized local environment. It is intentionally read-only: it does not modify dashboards, alert rules, datasources, or services.

## Workflow

1. **Prepare access** — use an approved local connection and runtime authentication; never store credentials in repository files.
2. **Inventory** — collect dashboard metadata, folders, panel names, and observable query identifiers.
3. **Capture** — load each dashboard in a consistent time range and capture the visible scrollable viewport.
4. **Review** — confirm image integrity, coverage, and any missing or incomplete captures.
5. **Sanitize** — create separately reviewed redacted derivatives before sharing outside the authorized environment.
6. **Document** — update the inventory, execution report, and dashboard documentation with evidence-qualified findings.

## Quality Checks

- Verify that each image is a valid PNG and is not unexpectedly small or blank.
- Record capture gaps rather than silently treating them as successful evidence.
- Separate observations from conclusions; an empty panel is not automatically proof of a monitoring failure.
- Preserve the original capture only within the approved environment.

## Local Requirements

The repository’s capture scripts use Python and may require tools such as `kubectl`, a browser driver, Chromium, and image-processing libraries. Refer to the [repository README](https://github.com/c3m2r4/grafana/blob/main/README.md) for the current prerequisites.

## Related Resources

- [Dashboard Guide](Dashboard-Guide)
- [Privacy & Redaction](Privacy-and-Redaction)
