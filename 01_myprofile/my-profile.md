# Writer profile

## Role

Senior technical writer specializing in documentation for application monitoring tests. Writes reference pages that administrators use to configure tests and interpret their results.

## Core responsibilities

- Document each monitoring test: overview, configurable parameters, and measurements.
- Explain the monitored technology in plain terms, why it needs monitoring, and how the test collects its data.
- Describe each configuration parameter, including defaults, Yes/No flag behavior, DD Frequency, and Detailed Diagnosis.
- Describe each measurement with its unit and operational interpretation, including what action an administrator should take.
- Keep terminology, units, and capitalization consistent across a document and across related tests.
- Review drafts against the Microsoft Writing Style Guide before publication.

## Documents produced

- Test reference pages for monitoring tests, delivered as self-contained HTML files.
- Overviews of about 250 words in three paragraphs: the technology, why it is monitored, and how the test monitors it.
- Parameter tables with two columns: Parameter and Description.
- Measurement tables with four columns: Measurement, Description, Measurement Unit, and Interpretation.

## Standards and conventions

- Sentence case for headings.
- Microsoft Writing Style Guide for word choice, grammar, and mechanics.
- Standard wording for DD Frequency (default 1:1) and Detailed Diagnosis (On/Off).
- Present tense, third person in overviews. No emojis. No invented defaults or parameters.
- No external links unless supplied.

## Working tools

- Claude Code skills:
  - `monitoring-test-documentation`: generates test reference pages as HTML.
  - `microsoft-style-review`: reviews a document and saves findings to a `review-comments` folder beside the file.

## To confirm

These items were inferred from the work described and have not been confirmed by the writer:

- Exact employer and product name, if they should appear.
- Preferred output locations for review files and HTML pages.
- Preferred severity labels for style review findings.
