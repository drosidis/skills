---
name: to-issues
description: Turn the work settled in the current conversation into a GitHub issue, or a parent issue with sub-issues, each standing on its own for a future Claude Code session.
argument-hint: '[issue number]'
disable-model-invocation: true
---

Turn the work settled in this conversation into GitHub issues: a single issue by default, or a parent issue with sub-issues when the work is large enough to benefit from being done in chunks. `/work-on-issue` later implements them in a fresh session that reads only CLAUDE.md, the issue bodies and the docs they point at, never this conversation. So every body must stand on its own: never write "as discussed". Write no code and no docs.

Arguments: `$ARGUMENTS`

## Project settings

From the "Workflow skills" section of the project's CLAUDE.md (see https://github.com/drosidis/skills#project-settings):

- **Glossary:** the file defining the project's terms and domain rules. Without one, use the terms the code and docs already use, and nothing gets recorded there.
- **Decision records:** where the project's accepted decisions live (e.g. ADRs), how they're cited, and how a changed decision is recorded. Without them, each issue's Decisions section is the record.
- **Checks:** the lint, format, typecheck and test commands. Without them, use those that CLAUDE.md, `package.json` or the README name.
- **Writing:** rules for the prose you write (spelling, punctuation, wrapping). Without them, only what CLAUDE.md already says.

## The issue

- An argument starting with a number (`42`, `#42`) names the issue to use. With none, use the issue this conversation has been about (e.g. the one `/brainstorm` or `/grill-me` read). With no issue at all, you'll create one.
- Read the issue's body and comments, `gh issue view <number> --comments`, to know what the dev originally asked for.

## Before the round

- Work out what the conversation settled and what it left open.
- Read CLAUDE.md, the glossary, the decision records that touch the area, and the code the work will change. Check that every path, module, function and pattern you're going to name exists, and find the existing code the work should copy.
- Decide where each settled decision should be recorded: a new decision record (or one replacing an existing record, the way the project's settings say), the glossary for a term or a domain rule, CLAUDE.md for a project-wide convention, or nowhere when the code says it all.
- Decide the shape:
  - **A single issue** by default, whatever its size.
  - **A parent issue with sub-issues** only when one session would likely run out of context, or the work has a natural checkpoint where it works and can be checked on its own (e.g. the backend, then the UI). Each sub-issue becomes one commit that leaves the app working.
  - Order the sub-issues for execution. When there are decisions to record, sub-issue 01 records them (docs only); with only a few small ones, they go straight into the sub-issues that need them.
  - A problem found along the way that doesn't belong to this work (a security gap, a stale comment elsewhere) gets a separate issue of its own, not a sub-issue.

## The one round

Ask the dev once, before creating anything, in `/grill-me`'s question format (numbered, titled, with your recommended answer, worded so "yes" accepts it):

1. **The shape**, in one line: e.g. "#42 plus 3 sub-issues: 01 Record decisions, 02 Backend, 03 UI", or "#42 as a single issue", plus any separate issue for a problem found along the way.
2. **Every open detail** across all the issues, as one numbered list, each with your suggested answer. Ask only what the dev could answer now. A detail only the session doing the work could know (it depends on code not written yet) goes straight into that issue's Open details with a suggested answer, without asking.

Don't show the issue bodies. Wait for the answers.

## Writing the issues

- Write each answer into the body it affects, as a decision or in Scope, not into Open details. A detail the dev left unanswered stays in Open details with its suggested answer.
- Write each body to a temporary file outside the repo (the session's scratchpad directory) and pass it with `--body-file`; never put long markdown on the command line.
- **The parent, or the single issue:** reuse the conversation's issue. Post its current body as a comment headed "Original description" (`gh issue comment <number> --body-file <file>`), then replace the body (`gh issue edit <number> --body-file <file>`). With no issue, create one: `gh issue create --title <title> --body-file <file>`.
- **Sub-issues**, in order, so GitHub lists them in that order: `gh issue create --parent <number> --title "01 <title>" --body-file <file>`.
- Titles are short imperatives (`Add CSV export`); sub-issue titles are numbered `01`, `02`, ...

## Body format

A parent issue:

```markdown
## Decisions
Every decision the conversation settled, with its reason where no decision record already gives it, and where it gets recorded (a decision record, the glossary, CLAUDE.md, or nowhere).

## Sub-issues
In execution order, one line each on what it does. Which ones are independent of each other.
```

A sub-issue:

```markdown
**Read first:** CLAUDE.md, the decision records (and sections) that apply, any skills to load. Code: the files to change and the existing code to copy.

**Depends on:** sub-issue numbers (`01`), or "nothing".

## Goal
One or two sentences: what's true once this is done, and why it matters.

## Scope
What to change, grouped by concern (data, API, UI, tests, docs). Concrete names and paths; reasoning only where no decision record already gives it. Name the tests it adds or changes: which tests, for which behaviour, following the project's testing conventions.

## Out of scope
What a session might reasonably do here but shouldn't, and which sub-issue does it instead.

## Open details
Only what the session doing the work could know, each with the options and your suggested answer. "None" when there are none.

## Done when
Checks a dev can actually run (requests and their responses, what the UI shows), ending with the project's checks that apply.
```

A single issue: the parent's "Decisions" section, then the sub-issue sections.

- **Recording decisions:** sub-issue 01 (or, for a single issue, its Scope) spells out each decision record, glossary and CLAUDE.md change, so they land in the same pull request as the code. Refer to a new decision record by what it decides ("the decision record written by sub-issue 01"), never by a number: the number is picked when the work runs, so two pieces of work in flight don't claim the same one.
- **A prototype:** when a `/prototype` summary among the issue's comments has a **Reference** (a `proto/` tag and a folder), the sub-issue that builds the UI lists both in "Read first", as a reference, not code to copy: "`proto/42-c`, `src/prototype/c/`: follow its layout, look and data model; build it with the project's own components and rules".
- Put a reminder the dev asks for into the issue where it applies, in both Scope and Done when, so it can't be skipped.
- Cite decision records the way the project's settings say, with a section name when that helps. Don't cite line numbers: they drift.
- Follow the project's writing rules.

## Finishing

Give the dev:
- the links: the parent (or single issue), each sub-issue, and any separate issue;
- anything in the issues that differs from what the conversation said, and why.

What comes next is the dev's call, usually `/work-on-issue <number>`.
