# Review application log: snowflake-tasks-test.html

- **Review file:** C:\Documentation\Doc-Automation\03_deliverables\review-comments\snowflake-tasks-test-review-20261213-091940.md
- **Reviewed document:** C:\Documentation\Doc-Automation\03_deliverables\snowflake-tasks-test.html
- **Revised document:** C:\Documentation\Doc-Automation\03_deliverables\snowflake-tasks-test-revised-20261213-091951.html
- **Applied on:** 2026-12-13 09:19
- **Results:** Applied: 1, Skipped: 1, Not found: 0, Needs author input: 0

## Changes

| # | Severity | Location | Before | After | Result |
|---|---|---|---|---|---|
| 1 | Should fix | Overview, paragraph 2 | "because the effect of a missed run grows with each cycle that it is missed." | "because the impact of each missed run grows over time." | Applied |
| 2 | Consider | Overview, paragraph 3 | "and these should be confirmed against the product's configuration form." | "Confirm them against the product's configuration form." | Skipped (Consider finding, --include-consider not given) |

## Open items

- Database Name: confirm whether this parameter limits the reported databases or only sets the connection context.
- Test Period, Port, and Warehouse Name: confirm the default values against the product's configuration form.
- SSL: confirm whether the configuration form includes an SSL parameter. The Jira story does not list one.
- Username privileges: confirm the exact privileges the service account needs to collect these measurements.
- Alert thresholds: confirm the alert conditions for each measurement against the product's configuration form.
- Measurement names: confirm the exact capitalization shown in the monitoring interface (the story capitalizes the names inconsistently).
- Detailed diagnosis: confirm whether detailed diagnosis is available for the Failed Tasks measurement.
