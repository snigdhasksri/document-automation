# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A documentation workspace, not a software project. It holds the writer profile, templates, and Claude Code skills used to produce reference pages for application monitoring tests (overview, configurable parameters, measurements). It is a git repository on `main`. There is no build system, package manifest, test suite, or linter, so there are no build, lint, or test commands to run.

## Layout

- `01_myprofile/my-profile.md`: the writer's role, conventions, and open questions. Read it before writing documentation here.
- `02_templates/`: the two skeletons for a test page. `test-document-template.md` is the content outline; `test-document-template.html` is the styled output skeleton with the CSS to reuse.
- `03_deliverables/`: empty. Generated documents are expected to go here.
- `.claude/monitoring-test-doc/SKILL.md`: the `monitoring-test-documentation` skill. It defines the required HTML structure, parameter and measurement table formats, and writing rules.
- `.claude/style-review/SKILL.md`: the `microsoft-style-review` skill. It reviews a document against the Microsoft Writing Style Guide and writes findings to a `review-comments/` folder beside the reviewed file.
- `.claude/implement-review/SKILL.txt`: the `apply-style-review` skill. It takes a review file from `microsoft-style-review` and writes a revised copy of the reviewed document beside it, plus an application log in the `review-comments/` folder. The original document and the review file are never changed. Pass `--include-consider` to also apply Consider findings.

## How the pieces fit together

- The two skills are the authoritative spec. The templates are examples of their output. If a template and a skill disagree, follow the skill and flag the mismatch.
- A test page is one self-contained `<test-name-in-kebab-case>-test.html` file with all CSS inline. The `.md` template is a planning outline for the same content and is not a separate deliverable.
- Style review never edits the reviewed file. It only creates a new timestamped `*-review-YYYYMMDD-HHMMSS.md` file and never overwrites an existing one.
- Applying a review is a separate step. The revised copy and the log are new timestamped files (`*-revised-YYYYMMDD-HHMMSS.*` and `*-applied-YYYYMMDD-HHMMSS.md`), and neither is ever overwritten.
- Both skills name `SendUserFile` as the way to deliver output. That tool is not part of this repo, so confirm with the user how deliverables should reach them.

## Conventions that apply across documents

- Sentence case for headings. Use `<strong>` for field names in tables and for the test name on first mention in the overview.
- Measurement units and parameter names must match across the document and across related tests. Use the exact names the user supplies.
- Do not invent parameters, measurements, defaults, or links. If a value is unknown, say it needs confirmation against the product's configuration form.
- Escape `&`, `<`, and `>` in HTML content.

## Open items (from the writer profile, not yet confirmed)

- The employer and product name to use, if any.
- Preferred output locations for HTML pages and review files. `03_deliverables/` is the only designated output folder.
- Preferred severity labels for style review findings.
