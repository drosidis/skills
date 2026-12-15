# drosidis/skills

A public Claude Code plugin, `flow`: a development workflow built on GitHub issues, as skills the dev starts by hand (`/brainstorm`, `/prototype`, `/grill-me`, `/to-issues`, `/work-on-issue` and `/setup-prototype`). It is also a showcase of how its author works with AI coding assistants, so it is read by strangers: keep it clear, small and finished.

The repo is both the plugin and its own marketplace, `drosidis`: `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`, whose one entry points at the repo root (`"source": "./"`), with the skills in `skills/`. If an unrelated plugin is ever added, `flow` moves into `plugins/flow/` and the marketplace entry's `source` follows it; until then, keep the flat layout. The plugin's name is its install identity (`/plugin install flow@drosidis`) and the prefix of its skills (`/flow:grill-me`), so it never changes.

## Writing a skill

- A skill is `skills/<name>/SKILL.md`, with `name`, `description`, `argument-hint` and `disable-model-invocation: true` in its frontmatter: every `flow` skill is started by the dev, never by the model. Keep a skill under 500 lines.
- Skills assume nothing about a project's stack, language, domain or layout. What's specific to a project comes from the "Workflow skills" section of that project's CLAUDE.md. Every setting is optional and has a default, and the settings are documented in one place, the "Project settings" section of `README.md` (setting, used by, without it), which skills link to as https://github.com/drosidis/skills#project-settings. A skill lists the settings it reads, with their defaults, in its own "Project settings" section. A new setting goes in the table and in every skill that reads it.
- `flow`'s fixed requirements, not settings: git, GitHub Issues with sub-issues, `gh` 2.94.0 or later and, for `/prototype`, a prototype setup written by `/setup-prototype`.
- Skills call the person running the session "the dev", and refer to each other by short name (`/grill-me`).
- Examples in skills and docs are invented and generic (`Add CSV export`, `#42`). Never name or describe a real project the skills are used in, or its domain: this repo is public, those projects may not be. The one exception is the author's own introduction at the top of `README.md`.

## Checks

- `claude plugin validate .` passes, for both the plugin and the marketplace manifest. The missing-icon warning is accepted.
- To try a change before it's merged, start Claude Code in another project with `claude --plugin-dir D:/source/skills` (or the path to this clone), and `/reload-plugins` after each edit. An installed copy of `flow` runs the released version, not this working tree.

## Versions

`version` in `.claude-plugin/plugin.json` decides when installed copies update: they don't until it changes. Bump it only at a release, never in an ordinary pull request.

## Workflow

- GitHub Issues are the backlog. Each change is a branch and a pull request that the dev reviews and merges. Never merge, never force push, never commit to `main`.
- Commit messages: an imperative title (`Add the prototype skill`), followed by the issue number when there is one (`(#5)`), then a short body and the `Co-Authored-By` trailer.

## Writing

British English, no em dashes, and markdown not hard-wrapped: write flowing paragraphs and let the renderer wrap them. Terse: short sentences and bullets, no restating what the reader can infer.

## Workflow skills

Settings for the `flow` plugin (https://github.com/drosidis/skills#project-settings), when it's used on this repo.

- **Main branch:** `main`
- **Work branches:** `<number>-<short-kebab-title>`, e.g. `42-add-csv-export`, or `<short-kebab-title>` for a change without an issue
- **Commit messages:** see Workflow
- **Checks:** see Checks
- **Glossary:** none
- **Decision records:** none: decisions live in the issues and pull requests, and repo-wide conventions in this file
- **Writing:** see Writing
