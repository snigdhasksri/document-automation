# Style review: snowflake-tasks-test.html

- **Reviewed file:** C:\Documentation\Doc-Automation\03_deliverables\snowflake-tasks-test.html
- **Reviewed on:** 2026-12-12 21:30
- **Guide:** Microsoft Writing Style Guide
- **Findings:** 3 (Must fix: 0, Should fix: 0, Consider: 3)

## Findings

| # | Severity | Location | Original text | Issue | Suggested revision |
|---|---|---|---|---|---|
| 1 | Consider | Overview, paragraph 1 | ", so that recurring data work, such as loading, transforming, or cleaning up data, runs without an external scheduler." | Sentence is about 37 words and can be split without losing meaning. | ". Recurring data work, such as loading, transforming, or cleaning up data, then runs without an external scheduler." |
| 2 | Consider | Overview, paragraph 2 | ", because the impact of a missed run grows with each cycle that it is missed." | Sentence is about 34 words and can be split without losing meaning. | ". The impact of a missed run grows with each cycle that it is missed." |
| 3 | Consider | Measurements table, Measurement column (rows 1, 2, 3, 4, 5, 6, 7) | "Executing Tasks" | Measurement names use mixed capitalization: "Total tasks", "Succeeded tasks", "Canceled tasks", and "Scheduled tasks" use sentence case, while "Executing Tasks", "Skipped Tasks", and "Failed Tasks" use title case. The names are supplied from the source story, so confirm the product's capitalization before changing them. | Confirm the product's capitalization, then use it for all seven measurement names. |

## Questions for the author

- Test Period: the default value is not stated in the source. Confirm it against the configuration form.
- Port: the default port is not stated in the source. Confirm it against the configuration form.
- Warehouse Name: confirm whether the parameter is required and whether it has a default.
- Database Name: confirm how this parameter relates to the per-database reporting described in the overview and table.
- Username: confirm the minimum privileges the service account needs to collect the measurements.
- Overview: confirm the alert conditions and default thresholds for each measurement.
- The source lists no DD Frequency or Detailed Diagnosis parameters. Confirm whether the configuration form includes them, and add rows if it does.
- Measurements Skipped Tasks, Canceled tasks, and Scheduled tasks: confirm the interpretation guidance against the product's behavior.
- Failed Tasks: confirm whether detailed diagnosis is available for this measurement.

## Summary

The draft is structurally complete and uses the required headings, tables, and escaping. It has no Must fix or Should fix findings. The three Consider items are optional: two long sentences in the overview and mixed capitalization in the measurement names, which come from the source story. Most open items are facts the source does not state, such as defaults and privileges, and they need confirmation against the product's configuration form before publication.
