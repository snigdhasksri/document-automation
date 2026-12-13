# Jira to documentation pipeline: how to run it

This guide explains how to run the `jira-doc-pipeline` agent, what to pass to it, and what happens after you start it. The agent is defined in `.claude/agents/jira-doc-pipeline.md`.

## What it does

Give the agent a Jira story key. It then:

1. Reads the story summary and description from Jira.
2. Writes a monitoring test reference page as one HTML file.
3. Runs a Microsoft style review on that page.
4. Applies the Must fix and Should fix findings to create a revised page.
5. Commits the output to `main` and pushes to GitHub.

It does not merge anything and does not open a pull request.

## Before you start

- **Atlassian connection.** Run `/mcp` in Claude Code and confirm that `atlassian` is connected. The agent can only read the story if this is signed in.
- **Clean working tree on `main`.** Run `git status` and `git branch --show-current`. The agent stops if the branch is not `main`. Uncommitted changes to unrelated files are not staged, but keeping the tree clean makes the commit easier to read.
- **Remote access.** `origin` must be `https://github.com/snigdhasksri/docautomation.git`, and you must be able to push to it from this machine.
- **Story has enough detail.** The Jira description should describe the test's overview, configurable parameters, and measurements. If it does not, the agent stops and asks you for the missing details.

## How to start it

Run one of these in Claude Code from the repo root, `C:\Documentation\Doc-Automation`.

Ask in plain language:

```
Use the jira-doc-pipeline agent for MON-123
```

Or name the agent and pass the key directly with the Agent tool:

```
Run the jira-doc-pipeline agent with the Jira key MON-123
```

Replace `MON-123` with your story key. The key must be the Jira issue key, such as `PROJ-42`. Do not pass the URL or the story title.

If the agent does not appear, restart Claude Code or run `/agents` to reload agent definitions.

## What happens after you start it

| Step | What the agent does | Output |
|---|---|---|
| 1. Read the story | Gets the story from Jira and derives a kebab-case test name from the summary | None |
| 2. Write the document | Follows `.claude/monitoring-test-doc/SKILL.md` | `03_deliverables/<test-name>-test.html` (pre-review draft) |
| 3. Review | Follows `.claude/style-review/SKILL.md` | `03_deliverables/review-comments/<test-name>-test-review-<timestamp>.md` |
| 4. Apply review | Follows `.claude/implement-review/SKILL.txt`, Must fix and Should fix only | `03_deliverables/<test-name>-test-revised-<timestamp>.html` (final) and `03_deliverables/review-comments/<test-name>-test-review-<timestamp>-applied-<timestamp>.md` (log) |
| 5. Commit and push | Stages only this run's files, commits to `main`, pushes to `origin main` | One commit on GitHub |

The revised HTML file is the final deliverable. The pre-review draft stays in place for reference.

## Where to find the results

- Final document: `03_deliverables/<test-name>-test-revised-<timestamp>.html`
- Review findings: `03_deliverables/review-comments/`
- Application log: `03_deliverables/review-comments/` (the file ending in `-applied-<timestamp>.md`)
- Commit on GitHub: the latest commit on `main` in `snigdhasksri/docautomation`

The agent's final reply lists the document path, commit hash, push result, and counts of applied, skipped, and needs-author-input findings.

## When the agent stops

The agent stops and reports instead of committing partial work in these cases:

- **Story too thin.** The description lacks enough detail. Add the details in Jira, then run the agent again.
- **Not on `main`.** Switch to `main` first.
- **Skill or file step fails.** For example, the review file is missing. Fix the cause, then run the agent again.
- **Findings need you.** A finding is marked needs author input or not found. The commit still happens for the applied findings. Check the log and fix those items in the revised HTML in a later commit if needed.

Because the agent writes files before it commits, a run that stops partway can leave files in `03_deliverables/`. Check `git status` before you run it again, and delete leftover files from the failed run if you don't want them.

## Things to know

- **Commits go straight to `main`.** This is intentional. There is no review branch or pull request step.
- **Consider findings are skipped.** Only Must fix and Should fix findings are applied. To include Consider findings, edit the agent so that step passes `--include-consider`.
- **Output location.** Files go to `03_deliverables/`. The skill's `SendUserFile` delivery step is not used.
- **Not yet tested end to end.** Check the first run's output carefully: the Jira fields, the generated HTML, the review, the commit message, and the push.
