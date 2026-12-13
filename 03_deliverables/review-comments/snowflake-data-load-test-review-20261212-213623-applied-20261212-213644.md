# Review application log: snowflake-data-load-test.html

- **Review file:** C:/Documentation/Doc-Automation/03_deliverables/review-comments/snowflake-data-load-test-review-20261212-213623.md
- **Reviewed document:** C:/Documentation/Doc-Automation/03_deliverables/snowflake-data-load-test.html
- **Revised document:** C:/Documentation/Doc-Automation/03_deliverables/snowflake-data-load-test-revised-20261212-213644.html
- **Applied on:** 2026-12-12 21:36
- **Results:** Applied: 0, Skipped: 2, Not found: 0, Needs author input: 1

## Changes

| # | Severity | Location | Before | After | Result |
|---|---|---|---|---|---|
| 1 | Must fix | Measurements, row "Failed data loads", Description | "The number of data loads that failed to load their data." | Rewrite the description to state how this measure differs from Failed loads. | Needs author input |
| 2 | Consider | Overview, paragraph 3 | "For each database in the service account that is being monitored, the test reports the number of loads in each state" | "For each database in the service account, the test reports the number of loads in each state." | Skipped (Consider finding, --include-consider not given) |
| 3 | Consider | Overview, paragraph 3; Measurements, row "Load in progress" | "and in progress loads" | "and load in progress" | Skipped (Consider finding, --include-consider not given) |

## Open items

- Finding 1 (Must fix): the suggested revision is a description, not replacement text, and the difference between Failed loads and Failed data loads is not stated in the source story. Needs author input. The revised document keeps the original wording.
- Story lists "Total Loads" and "Total loads" as separate measurements. The document lists it once. Confirm.
- "Scheduled tasks" is listed as a measurement for this test. It matches a measurement in the Snowflake Tasks test (KAN-14). Confirm it belongs here.
- Defaults for Test Period, Port, and Warehouse Name, and the minimum privileges for Username, are not in the story. The document defers these to the product's configuration form.
- DD Frequency and Detailed Diagnosis are not listed in the story and are not in the document. Confirm.
