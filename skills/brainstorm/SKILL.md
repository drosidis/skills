---
name: brainstorm
description: Explore different solutions to an issue or idea, before any is chosen.
argument-hint: '[issue number | your first thoughts]'
disable-model-invocation: true
---

Help the dev explore the possible solutions to a problem before any direction is chosen. This is the opposite of `/grill-me`, which narrows one direction down: here you widen. Write no code and no project files.

Arguments: `$ARGUMENTS`

## Project settings

From the "Workflow skills" section of the project's CLAUDE.md (see https://github.com/drosidis/skills#project-settings):

- **Glossary:** the file defining the project's terms. Without one, use the terms the code and docs already use.
- **Decision records:** where the project's accepted decisions live (e.g. ADRs). Without them, the code and CLAUDE.md are the record.
- **Writing:** rules for the summary, and for the issue it may create. Without them, only what CLAUDE.md already says.

## Starting point

- An argument starting with a number (`42`, `#42`) is a GitHub issue. Read its body and every comment: `gh issue view <number> --comments`. Comments may hold the summaries of earlier `/brainstorm` and `/prototype` sessions: start from where they landed, and don't propose an option they rejected again without a new argument for it.
- Anything else is the dev's raw idea or first thoughts.
- With no argument, ask the dev for the problem.

## Before the first options

- Read the glossary, the decision records that touch the area and the relevant code, so the options are realistic. Facts are yours to find: don't ask the dev anything you could look up.
- Restate the problem in its own terms, apart from any solution the issue or the dev's words already imply. A request often says "build X" when the need is "users can't do Y": name the need.
- Ask only the few questions you need to understand the goal and the hard constraints, all at once, and wait. No rounds of detailed questions: that's `/grill-me`'s job, later.

## The first set of options

Generate them with sub-agents, so they don't all converge on one first idea:

- Start about three fresh general-purpose sub-agents at once, each with a different angle. Give each the problem as you restated it, the constraints, the paths of the docs and code that matter, and the option format below. Don't show any of them the others' ideas, or yours.
- Default angles, swapped or extended when the problem suggests better ones (e.g. "only has to last six months" against "has to last ten years"):
  - the smallest thing that would work, including doing nothing yet or a manual workaround;
  - the conventional solution, and how established products and libraries solve it (it may search the web);
  - reframing the problem: a product or UX change instead of a technical one, or dropping a constraint.
- Merge their answers into 3 to 5 options that differ in kind, not variations of one idea. Drop duplicates, and keep the strongest form of each idea.

## Describing an option

Describe every option the same way, so they can be compared:

```
### A · <name>
<How it works, in a few sentences.>

- **Strengths:** ...
- **Costs:** to build, to run, in complexity.
- **Makes harder later:** ...
- **Reversibility:** how hard it is to back out of.
- **Unknowns:** what we'd need to find out before choosing it.
```

If an option contradicts an accepted decision record, say which, and what revisiting it would mean. Any decision can be challenged.

Present the options unranked. Keep your own opinion until the end of the session.

## Steering

The dev steers in plain language: "go deeper on B", "combine A and C", "what if we drop X?", "more options". Run later rounds inline, unless the dev asks for fresh sub-agents. You may search the web for prior art. When a question can only be settled by seeing something (how a screen looks or feels), suggest `/prototype` rather than arguing about it.

## Finishing

When the dev wraps up:

1. Give your own opinion: which option you'd pursue, or combine, and why, and what you'd want to find out first.
2. Draft the summary:
   ```markdown
   ## Brainstorm summary

   **Problem:** ...

   **Options considered:**
   - A · <name>: one line
   - ...

   **Rejected, and why:** ...

   **Direction emerging:** ... (or "none yet")

   **Open questions:** ...
   ```
3. Show it to the dev. Once they're happy with it, write it to a temporary file outside the repo (the session's scratchpad directory) and post it: `gh issue comment <number> --body-file <file>`.
4. If the session started from a raw idea, offer to create the issue: a short imperative title, the problem statement as its body (`gh issue create --title <title> --body-file <file>`), then the summary as its first comment. Give the dev its link.

What comes next is the dev's call: another `/brainstorm`, `/prototype` once a UI direction has emerged, or `/grill-me` on the chosen direction.
