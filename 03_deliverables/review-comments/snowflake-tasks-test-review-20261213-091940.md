# Style review: snowflake-tasks-test.html

- **Reviewed file:** C:\Documentation\Doc-Automation\03_deliverables\snowflake-tasks-test.html
- **Reviewed on:** 2026-12-13 09:19
- **Guide:** Microsoft Writing Style Guide
- **Findings:** 2 (Must fix: 0, Should fix: 1, Consider: 1)

## Findings

| # | Severity | Location | Original text | Issue | Suggested revision |
|---|---|---|---|---|---|
| 1 | Should fix | Overview, paragraph 2 | "because the effect of a missed run grows with each cycle that it is missed." | Stiff, formal phrasing with a long, repetitive clause | "because the impact of each missed run grows over time." |
| 2 | Consider | Overview, paragraph 3 | "and these should be confirmed against the product's configuration form." | Passive voice; active voice is preferred | "Confirm them against the product's configuration form." |

## Questions for the author

- Database Name: the description says the connection uses this database, but the test reports one set of results for each database in the service account. Confirm whether this parameter limits the reported databases or only sets the connection context.
- Test Period, Port, and Warehouse Name: confirm the default values against the product's configuration form. The Jira story does not state them.
- SSL: the story does not list an SSL parameter. Confirm whether the configuration form includes one.
- Username privileges: confirm the exact privileges the service account needs to collect these measurements.
- Alert thresholds: the story does not state the alert conditions for each measurement. Confirm them against the product's configuration form.
- Measurement names: the story capitalizes the names inconsistently (for example "Total tasks", "Executing Tasks", "Succeeded tasks"). Confirm the exact names shown in the monitoring interface.
- Detailed diagnosis: confirm whether detailed diagnosis is available for the Failed Tasks measurement.

## Summary

The document is close to ready. It follows the required structure, and its parameter and measurement names match the Jira story. The only Should fix item is one stiff sentence in the overview. The Consider item is optional. Most open points are facts the Jira story does not state, and they are listed above for the author to confirm.
