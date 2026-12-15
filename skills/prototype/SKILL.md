---
name: prototype
description: Build throwaway, clickable variants of a UI and its data side by side in the real app, on a local exp/ branch that's never merged; ends with a summary on the issue and a tag on the chosen variant.
argument-hint: '[issue number | your idea | instruction]'
disable-model-invocation: true
---

Let the dev click through competing ideas before choosing one. The variants are real code in the project, each with its own data model, mock data and pages, all on one `exp/` branch that's never pushed or merged. What survives is the summary on the issue and a tag on the chosen state.

Where `/brainstorm` explores what kind of solution to build, `/prototype` shows what one could look like. It replaces `/brainstorm` when the question is already about a UI and its data, and follows it once a UI direction has emerged.

Arguments: `$ARGUMENTS`

## Project settings

From the "Workflow skills" section of the project's CLAUDE.md (see https://github.com/drosidis/skills#project-settings):

- **Prototype setup:** the file `/setup-prototype` writes, called `PROTOTYPES.md` below. Without the setting, `PROTOTYPES.md` at the repo root. Without the file, stop and ask the dev to run `/setup-prototype`.
- **Main branch:** where `exp/` branches start. Without it, the repository's default branch: `gh repo view --json defaultBranchRef --jq .defaultBranchRef.name`.
- **Glossary:** for naming variants and wording the summary. Without one, the terms the code and docs already use.
- **Decision records:** read those that touch the area. A variant may break one on purpose, and the summary says which. Without them, the code and CLAUDE.md are the record.
- **Writing:** rules for the summary. Without them, only what CLAUDE.md already says.

It ignores **Commit messages**, since it always uses the shape under "Each round", and **Checks**, since the render check replaces them.

## Where it lives

- **Branch:** `exp/<number>-<short-kebab-title>` for an issue (e.g. `exp/42-add-csv-export`), `exp/<short-kebab-title>` for a raw idea. One per subject, local, never pushed, never merged.
- **The prototype area**, built as `PROTOTYPES.md`'s "Prototype area", "Variant routing", "Switcher" and "Model source" say:
  - routes or pages: `/prototype` leads to the first variant in the variant list, `/prototype/<letter>` to one variant;
  - the switcher: a small panel fixed to a corner, so each page looks as it would in the app, with a link per variant, the current variant's name and summary, and a toggle showing its model source;
  - the variant list: per variant, its letter, name, one-line summary, page and model source;
  - one folder per variant (`a/`, `b/`, ...), holding its model, its mock data and its pages, with its own routes when it has several.
- Each variant writes only in its own folder. To change an existing page, it copies the page into its folder and changes the copy. The mount is the only change outside the prototype area.
- Letters are never reused: a dropped variant's letter stays retired, so "C" means the same thing throughout the conversation, the commits and the summary.

## A variant

Give this section whole to each sub-agent.

- **The bypass:** a prototype keeps the project's look and nothing else of its rules.
  - Kept: the visual style (theme, tokens, colours, spacing, typography, as `PROTOTYPES.md`'s "Visual style" says), inside the app's normal shell; mock data held in memory, with no API calls and no backend changes.
  - Dropped: everything else. It may invent data shapes and components, hard-code values and text, and use existing components only where convenient. No tests, translations, access checks, lint or type checks.
  - This overrides CLAUDE.md and any project rules, including rules loaded for the files it touches. The dev can lift any part of it for a session by asking.
- **Model:** the data as the UI would receive it, as types in the project's language, or a JSON sample when the project has no types. Any shape, reusing existing types only where they fit. A comment at the top says where the data would live and what would write it. Skipped when the subject has no data.
- **Mock data:** invented but plausible, enough to show the layout under real conditions: long names, many rows, empty states where they matter.
- **Pages:** clickable, with state in memory seeded from the mock data and reset on reload. Links between the variant's own screens are relative, so a clone works without edits.
- **Report:** a name (2 to 4 words), a one-line summary, the model in a few lines, what it assumes that the project doesn't have yet (components, data fields, endpoints), and any decision record it breaks on purpose.

## Starting

1. An argument starting with a number (`42`, `#42`) is a GitHub issue: read its body and every comment (`gh issue view <number> --comments`), which may hold `/brainstorm` and earlier `/prototype` summaries, and start from there. Anything else is a raw idea, or an instruction for the prototype already on this branch ("clone B as ..."). With no argument, resume the prototype on this branch, or ask the dev for the subject.
2. Read `PROTOTYPES.md`. Without it, stop and ask the dev to run `/setup-prototype`. If the prototype area's parent folder or the mount file it names is missing, the project has drifted since it was written: stop and suggest running `/setup-prototype` again.
3. Run `git status`. If the working tree isn't clean, stop and say so.
4. Pick the branch:
   - on this subject's `exp/` branch, or on any `exp/` branch with no argument or an instruction for its prototype: resume;
   - an `exp/` branch exists for the subject (`exp/<number>-*` for an issue, `exp/<short-kebab-title>` for a raw idea): switch to it and resume;
   - on another subject's `exp/` branch: switch to the main branch, then as below;
   - on the main branch: `git pull --ff-only`, then `git switch -c <branch>`;
   - on another branch (e.g. one holding a setup that isn't merged yet): ask whether to branch from it or from the main branch, and wait. Branching from the main branch needs the setup file there too.
5. After switching branches, read `PROTOTYPES.md` again: the branch's own copy is the one that counts.
6. Resuming: read the variant list and `git log <main branch>..HEAD --oneline`, list the variants (letter, name, summary), then follow the dev's instruction, or ask what's next.

## Before the first variants

- Read the glossary, the decision records that touch the area, the existing types for the data involved, and the existing pages the feature extends. Facts are yours to find: don't ask the dev anything you could look up.
- If it's still open what kind of solution to build, not yet a question about a UI, say so and suggest `/brainstorm` first.
- If the subject is clear, say in two or three lines what will be prototyped (which screens, which data) and the angles, then start without waiting. If not, ask the few questions needed, all at once, and wait.
- Write the scaffold before starting any sub-agent, so each sub-agent writes only its own folder: the routes or pages, the switcher, the empty variant list and the mount, as "Where it lives" says. The scaffold is prototype code too: the bypass applies to it.

## New variants

For the first set, and whenever the dev asks for more:

- Start one fresh general-purpose sub-agent per variant, all at once: 3 by default, or as many as the dev asks for. Each gets a different angle and sees neither the others' ideas nor yours, so they don't converge on one first idea. They write to separate folders, so running them in parallel is safe.
- After a brainstorm (a `/brainstorm` summary among the issue's comments, or earlier in this conversation), its surviving UI-shaped options are the angles. Don't build an option it rejected without a new argument for it.
- Default angles, each covering the model and the UI together, swapped when the subject suggests better ones:
  - the smallest model and UI that would do the job, closest to what exists;
  - the conventional one: how established products present this (it may search the web);
  - a different model: the data lives elsewhere or is shaped differently (on another entity, in a module of its own, derived rather than stored), with the UI that follows from it;
  - a fourth, when asked for: e.g. built around the most frequent task, or dense for power users.
- For more variants later, give each new sub-agent the existing variants' names and summaries, and ask for something different from all of them.
- A sub-agent doesn't see this skill. Give it: the subject restated, its angle, its letter and folder and what the scaffold expects in it (e.g. one page the variant list mounts), the docs and code to read, `PROTOTYPES.md`'s "Visual style", and the whole of "A variant". Tell it to change nothing outside its folder, run no checks, commit nothing, and stop and report rather than ask the dev.
- Then register each variant in the variant list, and do "Each round".

## Iterating

The dev steers in plain language. Work inline, without sub-agents, under the same bypass:

- **Change a variant** ("in B, group by week"): edit it in place. Its earlier state stays in the branch's history.
- **Clone a variant** ("clone B as E, with weekly grouping"): copy its folder to the next free letter, register the copy, then change it. The original stays, for comparison. A combination ("C's model with A's layout") starts as a clone of the variant it's closest to.
- **Drop a variant:** delete its folder and its entry in the variant list, and check that `/prototype` still leads to the first variant left.
- **More variants:** as in "New variants".

Then do "Each round".

## Each round

1. Run `PROTOTYPES.md`'s "Render check" and fix what fails. Only you run it, never a sub-agent, so parallel builds don't collide.
2. Commit on the `exp/` branch with `git commit --no-verify`. This is authorised here: prototype code fails the project's hooks by design, and `PROTOTYPES.md`'s "Commit hooks" says which ones it skips. Stage only the prototype area and the mount; if `git status` then shows anything else changed (build output, a lockfile), restore or remove it, so the tree stays clean. The message, always, whatever the **Commit messages** setting, passed with `-F` from a temporary file: an imperative title with the issue number when there is one (`Add prototype variants A to C (#42)`, `Clone B as E with weekly grouping (#42)`), a short body, and the `Co-Authored-By` trailer from this session's attribution instructions.
3. Present each new or changed variant:
   ```
   A · <name>: <one-line summary>
   Model: <a few lines>
   Doesn't exist yet: <components, data fields, endpoints>
   Breaks: <a decision record, when it breaks one>
   <its URL>
   ```
   The URL comes from `PROTOTYPES.md`'s "Running the app"; the first time, also say how to start the app. Don't open a browser unless the dev asks. Keep your own preference until the dev asks or wraps up.

## Finishing

When the dev wraps up, by choosing a variant or a combination, or by dropping the idea:

1. If they haven't chosen, give your own opinion: which variant or combination, and why. A combination that isn't built yet is built first, as a clone, with a round of its own, so the tag points at what was chosen.
2. For a raw idea, offer to create the issue first, so the tag can carry its number: a short imperative title, the problem as its body (`gh issue create --title <title> --body-file <file>`).
3. Tag the chosen variant's final commit, usually the branch's last: `proto/<number>-<letter>`, or `proto/<short-kebab-title>-<letter>` if the dev declined the issue, with the letter in lower case like its folder. If that tag already exists, locally or on GitHub, on an earlier commit, add a suffix: `proto/42-c-2`. A pushed tag never moves. With no variant chosen, there's no tag.
4. Draft the summary:
   ````markdown
   ## Prototype summary

   **Prototyped:** which screens and which data, in a line.

   **Variants:**
   - A · <name>: one line
   - ...

   **Chosen:** the variant or combination, and why (or "none").

   **Reference:** the tag (`proto/42-c`) and the chosen variant's folder.

   **Its data model:**
   ```<the project's language>
   the chosen model, with its comment on where the data lives
   ```

   **Its UI:** a few bullets: what sits where, how editing works, how it behaves on narrow screens.

   **Doesn't exist yet:** the components, data fields and endpoints it assumes that the project doesn't have.

   **Rejected, and why:** ...

   **Open questions:** for `/grill-me`.
   ````
5. Show it to the dev. Once they're happy with it, and with their OK, push the tag (`git push origin <tag>`): the only thing this skill ever pushes. Without the push, the tag lives only in this clone: say so in the summary's Reference. Then write the summary to a temporary file outside the repo (the session's scratchpad directory) and post it: `gh issue comment <number> --body-file <file>`. Suggest adding screenshots of the chosen variant to the comment on GitHub, which `gh` can't upload. With no issue, give the dev the summary instead.
6. Switch back to the main branch, or to the branch the `exp/` branch started from when it wasn't the main branch: everything is committed, so the tree is clean. `/grill-me` and `/to-issues`, run next in this conversation, then don't mistake prototype code for the project's. Tell the dev that deleting the `exp/` branch once they no longer need it is their call: the tag keeps the chosen state.

What comes next is the dev's call, usually `/grill-me` on the chosen direction, then `/to-issues`. `/work-on-issue` then builds it properly on its own branch, reading the tag as a reference.
