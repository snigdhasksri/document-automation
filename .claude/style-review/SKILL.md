---
name: microsoft-style-review
description: Review a document against the Microsoft Writing Style Guide and save the findings as a timestamped markdown file in a review-comments folder. Takes the file path as argument.
argument-hint: <path-to-file>
---

# Microsoft Style Review

Review a document against the Microsoft Writing Style Guide and save the findings as a markdown review file. The reviewed document is never modified.

## Input

The argument is the path to the file to review: `$ARGUMENTS`

- If no argument is given, ask for the file path and stop.
- Resolve relative paths against the current working directory.
- If the file does not exist, report the path that was tried and stop.
- If the file has no readable text, report that and stop.

## Steps

1. Read the whole file. For HTML, review the visible text only: headings, paragraphs, table cells, and list items. Ignore `<style>`, `<script>`, attributes, class names, and other markup.
2. Check the text against the rules below.
3. Record each finding with its location, the original text quoted exactly, the rule it breaks, and a suggested revision.
4. Write the review file as described in Output.
5. Reply with the review file path and the count of findings by severity. Do not repeat the findings in chat.

For HTML files, locate findings by section heading plus paragraph, row, or list item number. Line numbers are not meaningful in markup.

## Severity

- **Must fix:** the text is wrong, internally inconsistent, or ambiguous enough that a reader could follow it incorrectly.
- **Should fix:** the text departs from the style guide's standard word choice, grammar, mechanics, or format.
- **Consider:** a stylistic improvement that is optional.

## Review rules

### Voice and tone
- Write warmly and clearly. Flag stiff or formal phrasing. (Should fix)
- Flag filler and marketing words such as "simply", "just", "easily", "easy", "obviously", "powerful", and "seamless". (Should fix)
- Avoid "please" in instructional text. (Should fix)
- Prefer active voice, especially in instructions. (Consider)
- Use the present tense to describe what the product does. (Consider)

### Word choice
- Use "select" for choosing options and interface elements, not "click", unless a specific control is clicked. (Should fix)
- Use "sign in", "email" (not "e-mail"), "website", "set up" as a verb, and "setup" as a noun. (Should fix)
- Use "use" instead of "utilize". (Should fix)
- Use "for example" instead of "e.g.", "that is" instead of "i.e.", and avoid "etc.". (Should fix)
- Use "through" or "by using" instead of "via". (Should fix)
- Use "to" instead of "in order to". (Should fix)
- Replace "allows you to" with a direct verb such as "lets you". (Consider)
- Avoid "above" and "below" for cross-references. Use "previous", "following", or name the section. (Should fix)
- Use "that" for restrictive clauses and "which" for nonrestrictive clauses. (Consider)
- Use "may" for possibility and "can" for capability. (Consider)
- Avoid "and/or". (Should fix)

### Grammar and punctuation
- Use the serial comma. (Should fix)
- Set em dashes without spaces around them. (Should fix)
- Use a colon only before a list, example, or explanation that follows directly. (Consider)
- Keep list items and table entries parallel in grammar. (Should fix)
- Flag sentences longer than about 25 words that can be split without losing meaning. (Consider)

### Headings and capitalization
- Use sentence case for headings, not title case. (Should fix)
- Capitalize product and proper names as the product does. Do not capitalize generic terms mid-sentence. (Should fix)
- Use one term for one concept throughout, for example not alternating between "member" and "node" for the same thing. (Should fix)

### Numbers, units, and dates
- Spell out zero through nine in running text. Use numerals for 10 and above, and for any number with a unit. (Should fix)
- Use one unit label throughout, matching the unit names used in the document's own tables. (Should fix)
- Do not flag established product notation, such as a ratio like `1:1`, a default like `50000`, or unit names the product uses. (Not a finding)
- Use one date format throughout. (Consider)

### Procedures and lists
- Write procedures as numbered steps, one action per step, starting with a verb. (Should fix)
- Start each bulleted item the same way grammatically. (Should fix)

### Inclusive language
- Use gender-neutral language such as "they" and avoid "guys", "manpower", and "he/she". (Should fix)
- Avoid idioms and terms such as "sanity check", "dummy", "master/slave", "whitelist", and "blacklist". Suggest "quick check", "placeholder", "primary/secondary", "allowlist", and "denylist". (Should fix)

### Technical consistency (scope limit)
- Flag a statement as Must fix only when the document contradicts itself, for example when the same parameter has different defaults in two places, or when a unit differs from the measurement table.
- Do not verify product facts that the document does not state. Where a fact is missing or needs confirmation, list it under Questions for the author.

## Output

- Create a folder named `review-comments` in the same folder as the reviewed file, if it does not already exist.
- Name the review file as the reviewed file's name without its extension, then `-review-`, then a timestamp in `YYYYMMDD-HHMMSS` format, then `.md`. Example: `db2-purescale-members-test-review-20261212-115600.md`.
- Get the timestamp at the moment of writing with `date +%Y%m%d-%H%M%S`.
- Never overwrite an existing review file. Never modify the reviewed file.

Use this format for the review file:

```markdown
# Style review: <file name>

- **Reviewed file:** <path>
- **Reviewed on:** <YYYY-MM-DD HH:MM>
- **Guide:** Microsoft Writing Style Guide
- **Findings:** <total> (Must fix: <n>, Should fix: <n>, Consider: <n>)

## Findings

| # | Severity | Location | Original text | Issue | Suggested revision |
|---|---|---|---|---|---|
| 1 | Should fix | Overview, paragraph 2 | "..." | Uses "e.g." | "for example" |

## Questions for the author

- Items that need a fact the document does not state. Write "None" if there are none.

## Summary

Two or three sentences on overall readiness and the most important patterns.
```

If there are no findings, write the table with a single row that says "No findings" and still create the file.

## Rules for the review

- Quote original text exactly, and keep each quote under 25 words.
- Record one finding per issue. When the same issue occurs in several places, group them into one row and list each location.
- Escape pipe characters inside table cells as `\|`.
- Suggest revisions only for the flagged text. Do not rewrite the whole document.
- Do not flag content the Microsoft Writing Style Guide does not address, such as the choice of table layout, unless it is inconsistent.
