---
name: work-on-issue
description: Implement an issue as a draft pull request, one reviewed commit per sub-issue. Never merges.
argument-hint: <issue number> [instructions]
disable-model-invocation: true
---

Implement one GitHub issue written by `/to-issues`: a single issue, or a parent issue whose sub-issues you work through in order. Each body was written for a fresh session that reads only CLAUDE.md, the body and the docs it points at.

Arguments: `$ARGUMENTS`

## Project settings

From the "Workflow skills" section of the project's CLAUDE.md (see https://github.com/drosidis/skills#project-settings):

- **Main branch:** the branch work starts from and pull requests target. Without it, the repository's default branch: `gh repo view --json defaultBranchRef --jq .defaultBranchRef.name`.
- **Work branches:** how the branch is named. Without it, `<number>-<short-kebab-title>`, e.g. `42-add-csv-export`: the name GitHub itself suggests for an issue's branch.
- **Commit messages:** their shape. Without it, the shape under "Each step".
- **Checks:** the lint, format, typecheck and test commands. Without them, use those that CLAUDE.md, `package.json` or the README name; with none found, say so in the pull request.
- **Decision records:** where the project's accepted decisions live (e.g. ADRs). Without them, the issue bodies and the pull request are the record.
- **Writing:** rules for the prose you write (spelling, punctuation, wrapping). Without them, only what CLAUDE.md already says.

## Arguments

- The first argument is the issue number (`42` or `#42`). Everything after it is the dev's instructions for this run, e.g. answers to open details or "stop after 02". They override this skill where the two disagree.
- With no number, or no such open issue, say so and stop. Never guess.

## Reading the issue

- Read issue bodies only, never comments: comments hold the original request and brainstorm summaries, which later decisions may have overturned.
- `gh issue view <number> --json number,title,body,state,subIssues` gives the issue and its sub-issues; read each sub-issue with `gh issue view <sub-issue number> --json number,title,body,state`.
- With sub-issues, the steps are the open sub-issues, in the order of their numbered titles (`01`, `02`, ...). Without, the issue itself is the one step.
- Read CLAUDE.md and every body before changing anything, so you know where the work is heading.

## Starting

1. Run `git status`. If the working tree isn't clean, stop and say so.
2. The branch is named from the parent (or single) issue's number and title, the way **Work branches** says. If a branch for this issue already exists, switch to it (`git switch <branch>`) and resume. Look for it with that pattern, the number filled in and the title as a wildcard: `git branch --list "<number>-*"` by default, `git branch --list "feat/<number>_*"` for `feat/<number>_<title>`. To resume, skip every sub-issue that already has a commit on it, found by its `(#<sub-issue number>)` in `git log <main branch>..HEAD --oneline`.
3. Otherwise you must be on the main branch: run `git pull --ff-only`, then `git switch -c <branch>`. If you're on another branch, or the pull fails, stop and say why.

## Each step

For each sub-issue in order (a single issue is one step):

1. Read its body, everything its "Read first" names (decision records, skills to load, code), and the code it will change. Bodies can drift from the code; where the drift is small, follow the code. A `proto/` tag in "Read first" is a prototype to follow, not code to ship: read it with `git show <tag>:<path>` (a folder's path lists its files), after `git fetch origin tag <tag>` when it isn't in this clone yet. Never check it out, merge it or cherry-pick it.
2. Settle its open details (below).
3. Do its Scope, and nothing in its Out of scope.
4. Run its "Done when" checks: the project's checks, and requests against the running app where you can make them. Fix what fails. Note any check you can't run (e.g. one needing a logged-in browser) for the pull request.
5. Review the diff: run the `code-review` skill at `medium` on the working tree, or review it yourself if that skill isn't available, and fix what it finds that you agree with. Rerun the checks the fixes affect.
6. Commit. Check `git status` for files that don't belong to this step, stage the rest with `git add`, and commit with a message in the project's shape, by default this one (pass it with `-F` from a temporary file, or a heredoc):
   ```
   <Imperative title> (#<sub-issue number>)

   <A short body: what changed and why, in a few lines.>

   <the Co-Authored-By trailer from this session's attribution instructions>
   ```
   For a single issue, use its own number. Its doc changes may share the commit with the code or get one of their own: your call.

Move on only once the step's commit is made: later steps build on it.

## Open details

- If the dev's instructions cover a detail, follow them.
- Otherwise decide it yourself, without asking: take the suggested answer, unless the code or a decision record shows it's wrong, then pick what fits them best.
- Where the body says a settled detail belongs in a decision record, record it there, as the dev would have.
- Keep a list of every decision you made, for the pull request.

Judgement doesn't stretch to what CLAUDE.md reserves for the dev. Stop before the step when it needs:
- a dependency or tool that no decision record or issue names;
- a design that contradicts an accepted decision record (a new record's territory);
- something its body can't do as written, because the code has moved too far.

## Stopping part-way

Whatever the reason, leave the commits made so far on the branch, push nothing, and report to the dev: the steps done, the one you stopped on and why, and what's left uncommitted in the working tree. A rerun of `/work-on-issue <number>` resumes from the branch.

## Sub-agents

- You may hand a step to a fresh general-purpose sub-agent when that keeps your own context lean. Do small steps (docs only, a few files) inline.
- One at a time, never in parallel: steps share the working tree and build on each other.
- A sub-agent doesn't see this skill. Give it the sub-issue's number and body, the dev's instructions, the project's checks, steps 1 to 5 above, and the rules on open details and stopping. Tell it to stop and report rather than ask the dev, and not to stage or commit anything.
- Ask it to report: the files it changed; each open detail and how it settled it; the checks it ran and their results; the checks it couldn't run; what the review found and what it fixed; anything it stopped on.
- Read its report, rerun the step's checks yourself, then commit (step 6).

## Finishing

1. Run every check once more, across the repo. If anything needs fixing, fix it in one more commit, `Fix <what> (#<number>)`.
2. Push: `git push -u origin <branch>`.
3. Write the pull request body to a temporary file outside the repo (the session's scratchpad directory) and open a draft pull request: `gh pr create --draft --base <main branch> --title "<the issue's title>" --body-file <file>`. The body is the run report, following the project's writing rules:
   - a short summary of the change;
   - each step: what it changed;
   - every open detail you settled: the question, your answer, and where you recorded it (a decision record, or nowhere);
   - the "Done when" checks you couldn't run, as a checklist for the dev;
   - anything that differs from the issues, and why;
   - `Closes #<number>` for the parent and every sub-issue, one per line;
   - the pull request attribution line from this session's instructions.
4. Give the dev the pull request's link and the same points, briefly.

Never merge, never mark the pull request ready for review, and never force push: the dev reviews, marks it ready and merges.
