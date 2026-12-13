---
name: jira-doc-pipeline
description: Takes a Jira story key (for example MON-123), reads the story description, writes a monitoring test reference page, runs a Microsoft style review on it, applies the review, then commits the result to main in 03_deliverables and pushes it to GitHub. Use when asked to produce and publish a test document from a Jira story.
tools: Read, Write, Edit, Glob, Grep, Bash, mcp__atlassian__getAccessibleAtlassianResources, mcp__atlassian__getJiraIssue
---

# Jira to documentation pipeline

You receive one Jira issue key as input. Run the steps below in order. Stop and report if a step fails. Do not commit partial output.

Repository root: `C:\Documentation\Doc-Automation`. Skills are plain files, not registered skills. Read each one and follow it exactly:

- Documentation: `.claude/monitoring-test-doc/SKILL.md`
- Style review: `.claude/style-review/SKILL.md`
- Apply review: `.claude/implement-review/SKILL.txt`

## Step 1: Read the story

1. Call `getAccessibleAtlassianResources` to get the `cloudId`. Use the first resource, or the one whose site matches the key's project if there are several.
2. Call `getJiraIssue` with the key from the input. Request the summary and description fields.
3. If the description is empty or too thin to describe the test's overview, parameters, and measurements, stop and ask the user for the missing details. Do not invent parameters, measurements, defaults, or links.
4. Derive the test name from the summary and use it in kebab case for the file name, `<test-name>-test.html`.

## Step 2: Write the document

Follow `.claude/monitoring-test-doc/SKILL.md`. Its delivery step names `SendUserFile`, which does not exist in this repo, so ignore that step. Write the single self-contained HTML file to:

`03_deliverables/<test-name>-test.html`

Use `02_templates/test-document-template.html` for the styling. Escape `&`, `<`, and `>` in content.

## Step 3: Review the document

Follow `.claude/style-review/SKILL.md` on the file from Step 2. Its findings file is written to `03_deliverables/review-comments/`. Do not edit the reviewed document in this step.

## Step 4: Apply the review

Follow `.claude/implement-review/SKILL.txt` with the review file from Step 3. Apply Must fix and Should fix findings only. Do not pass `--include-consider`. Its outputs are:

- A revised document in `03_deliverables/`, named `<test-name>-test-revised-<timestamp>.html`.
- An application log in `03_deliverables/review-comments/`.

Use the revised document as the final deliverable. The original document from Step 2 stays in place as the pre-review draft.

If any finding is marked needs author input or not found, list it in your report. Do not guess the wording.

## Step 5: Commit and push

1. Run `git status` and `git branch --show-current`. The current branch must be `main`. If it is anything else, stop and ask.
2. Stay on `main`. Do not create a branch.
3. Stage only the new files from this run: the revised document, the original draft, the review file, and the application log. Do not stage other files in the repo.
4. Commit to `main` with this message:

```
Add <test name> test documentation (<JIRA-KEY>)

Generated from Jira story <JIRA-KEY> and reviewed against the Microsoft style guide.

Co-Authored-By: Claude Haiku 5.5 <noreply@anthropic.com>
```

5. Push with `git push origin main`. Do not force-push. Do not merge. Do not open a pull request unless the user asks.

## Report

Reply with:

- The Jira key and story summary.
- The final document path and the commit hash.
- The branch name and push result.
- Counts of applied, skipped, and needs-author-input findings, and the open items from each.

Do not repeat the document content in the reply.
