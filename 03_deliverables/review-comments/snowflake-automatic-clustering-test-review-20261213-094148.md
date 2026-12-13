# Style review: snowflake-automatic-clustering-test.html

- **Reviewed file:** C:\Documentation\Doc-Automation\03_deliverables\snowflake-automatic-clustering-test.html
- **Reviewed on:** 2026-12-13 09:41
- **Guide:** Microsoft Writing Style Guide
- **Findings:** 2 (Must fix: 0, Should fix: 0, Consider: 2)

## Findings

| # | Severity | Location | Original text | Issue | Suggested revision |
|---|---|---|---|---|---|
| 1 | Consider | Overview, paragraph 2 | "how much clustering work is being done" | Passive voice. Prefer active voice. | "how much clustering work the service performs" |
| 2 | Consider | Overview, paragraph 2 | "and rewrite a large volume of data, which increases cost and can slow other workloads." | Long sentence (about 27 words) that can be split without losing meaning. | "and rewrite a large volume of data. This increases cost and can slow other workloads." |

## Questions for the author

- Test Period: the default value is not stated in the story. Confirm it against the product's configuration form.
- Port and Warehouse Name: confirm whether either has a default value.
- Database Name: confirm whether this parameter limits the reported databases or only sets the connection context.
- Username: confirm the minimum Snowflake privileges the account needs to read automatic clustering usage.
- Average measurements (Average credits used, Average data reclustered, Average rows reclustered): confirm the averaging basis, for example per clustering run or per measurement period.
- Data reclustered measurements: the story gives the unit as Number for Total data reclustered and Average data reclustered. Confirm whether a volume unit, such as MB, applies.
- Parameters not listed in the story: DD Frequency and Detailed Diagnosis are not in the story's parameter list, so the document omits them. Confirm whether they apply to this test.
- Alert conditions: the document states that thresholds depend on the configuration form. Confirm the thresholds for each measurement.

## Summary

The draft is ready for the apply step. It has no Must fix or Should fix findings, and its two Consider items are optional wording improvements in the Overview. The main open items are configuration defaults, the averaging basis, and the unit for the data reclustered measurements, which the story does not state.
