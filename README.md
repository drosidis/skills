# skills

These are the Claude Code skills I use to work with an AI coding agent the way a careful team works: explore before choosing, settle every decision before writing code, write the work down so anyone could pick it up, then build it in small, checked steps that I review and merge. They come as one plugin, `flow`: a development workflow built on GitHub issues.

I built them while developing [AdAisle](https://adaisle.com), found them just as useful on my other projects, and extracted them into this repo. It's a living set: I keep updating it as I refine how I work with AI.

My background is in full-stack web applications. My current stack is React, Node.js, MongoDB, Terraform and AWS, with TypeScript over JavaScript wherever I can, and that's the stack the skills are tested on. They don't depend on it, though: everything specific to a project comes from its settings.

## Install

In Claude Code:

```
/plugin marketplace add drosidis/skills
/plugin install flow@drosidis
```

Skills answer to their short name (`/grill-me`), or to `/flow:grill-me` when another command already uses it.

Requirements:
- git, and the project on GitHub, with GitHub Issues as its backlog.
- The [GitHub CLI](https://cli.github.com/) (`gh`) 2.94.0 or later, the first with sub-issues, logged in.

## The workflow

```mermaid
flowchart LR
    start([An idea or an issue]) --> brainstorm["/brainstorm<br>widen: options"]
    start --> grill
    brainstorm --> grill["/grill-me<br>narrow: decisions"]
    grill --> issues["/to-issues<br>write it down"]
    issues --> work["/work-on-issue<br>build it"]
    work --> pr([A draft pull request,<br>reviewed and merged by the dev])
```

Each step is a skill the dev starts by hand; none of them runs on its own.

| Skill | What it does |
|---|---|
| `/brainstorm [issue number \| your first thoughts]` | Restates the problem as a need, then has about three isolated sub-agents propose options from different angles: the smallest thing that would work, the conventional solution, a reframing. Merges them into 3 to 5 options that differ in kind, each described the same way (strengths, costs, what it makes harder later, reversibility, unknowns), and posts a summary on the issue. |
| `/grill-me [issue number \| your plan]` | Interviews the dev about one direction until nothing is left silently assumed. Questions come in rounds: each round asks every question whose prerequisites are already settled, each with a recommended answer, worded so "yes" accepts it. Writes nothing. |
| `/to-issues [issue number]` | Turns what the conversation settled into one issue, or a parent issue with ordered sub-issues, after one round of questions on the shape and every open detail. Each body stands on its own: goal, scope, out of scope, open details, and checks for when it's done. |
| `/work-on-issue <issue number> [instructions]` | Implements the issue on its own branch, one sub-issue at a time: checks, a code review and a commit for each, then a draft pull request whose body reports every decision it made on its own. Never merges; run it again to resume after a stop. |

### An example

The dev opens issue #42, "Let users export their orders".

1. `/brainstorm 42` comes back with four options: a CSV download, a scheduled email, an API endpoint, and pointing users at the reports they already have. The dev drops the email and the API, and the summary goes on the issue.
2. `/grill-me 42` takes three rounds: which columns, which filters, how large an export can get, what happens with a slow one. Every answer is the dev's.
3. `/to-issues` rewrites #42 with its decisions and adds three sub-issues: 01 records the decisions, 02 builds the backend, 03 the UI.
4. `/work-on-issue 42` makes branch `42-export-orders`, works through 01 to 03 with a commit each, and opens a draft pull request. The dev reviews it, marks it ready and merges it.

### Why it works this way

- **The dev decides; the agent finds facts.** Anything the agent can look up in the code or docs, it looks up. Anything that is a choice goes to the dev, with a recommendation, and the agent waits.
- **Widen before narrowing.** Options come from sub-agents that can't see each other's ideas, so they don't all converge on the first one that came to mind. Narrowing happens later, in `/grill-me`.
- **The issue is the handoff.** `/work-on-issue` runs in a fresh session that never sees the conversation where the work was planned: only the project's CLAUDE.md, the issue bodies and the docs they point at. So every issue must stand on its own, and work that would overflow one session is split into sub-issues.
- **Decisions land with the code.** When the work settles a decision worth keeping, its first sub-issue records it in the project's docs, in the same pull request as the code.
- **Small, reviewed, resumable steps.** One commit per sub-issue, each checked and reviewed before it's made. If the run stops part-way, the commits stay, and running it again resumes where it stopped.
- **The agent never merges.** It opens a draft pull request; the dev reviews it, marks it ready and merges it.
- **Everything is on GitHub.** Brainstorm summaries are issue comments, plans are issue bodies, and the pull request lists every decision the agent made on its own, so the reasoning outlives the chat.
- **Skills stay generic; projects configure them.** Branch names, checks, where decisions are recorded and writing rules come from a short section in the project's CLAUDE.md, each with a sensible default (see [Project settings](#project-settings)).

## Project settings

The skills read what's specific to a project from a "Workflow skills" section in its CLAUDE.md. Every setting is optional, and a setting may point at another section of CLAUDE.md instead of repeating it.

```markdown
## Workflow skills

Settings for the `flow` plugin (https://github.com/drosidis/skills#project-settings).

- **Main branch:** `main`
- **Work branches:** `<number>-<short-kebab-title>`
- **Commit messages:** see Conventions, Commit messages
- **Glossary:** `docs/glossary.md`
- **Decision records:** ADRs in `docs/decisions/`, cited as `ADR-NNNN`; a changed decision gets a new ADR superseding the old one
- **Checks:** see Common commands
- **Writing:** British English, no em dashes, markdown not hard-wrapped
```

| Setting | Used by | Without it |
|---|---|---|
| Main branch | `/work-on-issue` | The repository's default branch on GitHub. |
| Work branches | `/work-on-issue` | `<number>-<short-kebab-title>`, e.g. `42-add-csv-export`: the name GitHub itself suggests for an issue's branch. |
| Commit messages | `/work-on-issue` | An imperative title ending with `(#<issue number>)`, a short body, and the `Co-Authored-By` trailer. |
| Glossary | `/brainstorm`, `/grill-me`, `/to-issues` | The terms the code and docs already use. |
| Decision records: where they live, how they're cited, how a changed decision is recorded | `/brainstorm`, `/grill-me`, `/to-issues`, `/work-on-issue` | The code and CLAUDE.md are the record, and each issue's Decisions section records new decisions. |
| Checks: lint, format, typecheck and test commands | `/to-issues`, `/work-on-issue` | Those that CLAUDE.md, `package.json` or the README name. |
| Writing: rules for prose the skills write | `/to-issues`, `/work-on-issue` | Only what CLAUDE.md already says. |

## Planned

- `/prototype`: throwaway, clickable variants of a UI and its data model, side by side on a branch that is never merged ([#5](https://github.com/drosidis/skills/issues/5)).
- A git guard: a hook that stops the agent committing to the main branch or force pushing ([#6](https://github.com/drosidis/skills/issues/6)).

## Licence

[MIT](LICENSE)
