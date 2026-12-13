# Style review: snowflake-data-load-test.html

- **Reviewed file:** C:/Documentation/Doc-Automation/03_deliverables/snowflake-data-load-test.html
- **Reviewed on:** 2026-12-12 21:36
- **Guide:** Microsoft Writing Style Guide
- **Findings:** 3 (Must fix: 1, Should fix: 0, Consider: 2)

## Findings

| # | Severity | Location | Original text | Issue | Suggested revision |
|---|---|---|---|---|---|
| 1 | Must fix | Measurements, row "Failed data loads", Description | "The number of data loads that failed to load their data." | The description does not say how this measure differs from "Failed loads", so a reader could treat the two as the same count. | Rewrite the description to state how this measure differs from Failed loads. Needs author input. |
| 2 | Consider | Overview, paragraph 3 | "For each database in the service account that is being monitored, the test reports the number of loads in each state" | Sentence is about 30 words and can be split without losing meaning. | "For each database in the service account, the test reports the number of loads in each state." |
| 3 | Consider | Overview, paragraph 3; Measurements, row "Load in progress" | "and in progress loads" | The overview uses "in progress loads" while the measurement is named "Load in progress". Use one term for the concept. | "and load in progress" |

## Questions for the author

- The story lists "Total Loads" and "Total loads" as two separate measurements, both as Number. The document lists it once. Confirm that this is correct.
- The measurement "Scheduled tasks" is listed for this data load test. It matches a measurement in the Snowflake Tasks test (KAN-14). Confirm that it belongs to this test.
- The story does not give defaults for Test Period, Port, or Warehouse Name, or the minimum privileges for Username. The document says these should be confirmed against the product's configuration form.
- The story does not list DD Frequency or Detailed Diagnosis as parameters. The document omits them, as the Snowflake Tasks test does. Confirm this.
- Finding 1 needs the difference between Failed loads and Failed data loads from the product documentation.

## Summary

The document follows the required structure and uses consistent units ("Number") throughout. The one finding that matters is the unclear difference between "Failed loads" and "Failed data loads", which the author must resolve before publication. The two Consider items are optional polish.
