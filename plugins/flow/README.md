# flow

A development workflow for Claude Code built on GitHub issues: explore a problem, settle every decision with the dev, write the work up as issues that stand on their own, then implement them as a draft pull request. Each step is a skill the dev starts by hand; none of them runs on its own.

## Install

```
/plugin marketplace add drosidis/skills
/plugin install flow@drosidis
```

Skills answer to their short name (`/grill-me`), or to `/flow:grill-me` when another command already uses it.

## Requirements

- git, and the project on GitHub, with GitHub Issues as its backlog.
- The [GitHub CLI](https://cli.github.com/) (`gh`), logged in.

## Skills

| Skill | What it does |
|---|---|
| `/brainstorm [issue number \| your first thoughts]` | Widens before anything is chosen: about three isolated sub-agents each propose options from a different angle, merged into 3 to 5 options that differ in kind, then steered by the dev. Ends with a summary posted on the issue. |
| `/grill-me [issue number \| your plan]` | Interviews the dev about a plan, in rounds of numbered questions with recommended answers, until every decision is made. Writes nothing. |
| `/to-issues [issue number]` | Turns what the conversation settled into one issue, or a parent issue with ordered sub-issues, after one round of questions on the shape and every open detail. Each body stands on its own for a fresh session: goal, scope, out of scope, open details, and checks for when it's done. |

## Project settings

The skills read what's specific to a project from a "Workflow skills" section in its CLAUDE.md. Every setting is optional, and a setting may point at another section of CLAUDE.md instead of repeating it.

```markdown
## Workflow skills

Settings for the `flow` plugin (https://github.com/drosidis/skills/tree/main/plugins/flow).

- **Glossary:** `docs/glossary.md`
- **Decision records:** ADRs in `docs/decisions/`, cited as `ADR-NNNN`; a changed decision gets a new ADR superseding the old one
- **Checks:** see Common commands
- **Writing:** British English, no em dashes, markdown not hard-wrapped
```

| Setting | Used by | Without it |
|---|---|---|
| Glossary | `/brainstorm`, `/grill-me`, `/to-issues` | The terms the code and docs already use. |
| Decision records: where they live, how they're cited, how a changed decision is recorded | `/brainstorm`, `/grill-me`, `/to-issues` | The code and CLAUDE.md are the record, and each issue's Decisions section records new decisions. |
| Checks: lint, format, typecheck and test commands | `/to-issues` | Those that CLAUDE.md, `package.json` or the README name. |
| Writing: rules for prose the skills write | `/to-issues` | Only what CLAUDE.md already says. |
