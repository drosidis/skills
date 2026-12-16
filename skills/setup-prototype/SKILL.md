---
name: setup-prototype
description: Record how this project mounts, routes, styles, starts and checks prototypes, for /prototype.
argument-hint: '[instructions]'
disable-model-invocation: true
---

Record how throwaway prototypes are mounted, routed, switched, styled, started and checked in this project, so that `/prototype` can build them without knowing anything about the stack. Run it once per project, and again when the project drifts (a new router, a moved app shell, a renamed build script). Write only this project's facts: the rules prototypes follow live in `/prototype`. Write no code: only the setup file.

Arguments: `$ARGUMENTS`

## Project settings

From the "Workflow skills" section of the project's CLAUDE.md (see https://github.com/drosidis/skills#project-settings):

- **Prototype setup:** the file you write. Without it, `PROTOTYPES.md` at the repo root.
- **Main branch:** where the file must be committed for `/prototype` to find it on new `exp/` branches. Without it, the repository's default branch: `gh repo view --json defaultBranchRef --jq .defaultBranchRef.name`.
- **Writing:** rules for the file's prose. Without them, only what CLAUDE.md already says.

## Arguments

Optional free-text instructions for this run, e.g. "the app is in `apps/web`", or how to log in to the running app. They override this skill where the two disagree.

## Starting

1. On an `exp/` branch, stop and say why: `/prototype` works on those branches and never merges them, so a setup written there would be lost with the branch.
2. Read CLAUDE.md, the README, the package manifests, the router and entry files, the app shell, and the lint, format and commit-hook configs. Facts are yours to find: don't ask the dev anything you could look up.
3. If the repo holds several apps, ask which one prototypes go in, and wait. One app per setup.
4. If the setup file exists, this is a rerun: read it first, and keep what still holds.

## The file

A `# Prototype setup` title, one line saying the file is written by `/setup-prototype` and read by `/prototype`, then these `##` headings, with exactly these names and in this order: `/prototype` reads them by name. Under each, the facts and paths in a few lines.

1. **Prototype area:** the folder that holds the prototypes, the one file that mounts it, and how: e.g. a route under `/prototype` added to the router file, behind the app's login, lazily loaded where the app does that. The mount is the only change a prototype makes outside this folder.
2. **Variant routing:** which of the two the project is.
   - An app with routes: each variant is a route under `/prototype/<letter>`, and `/prototype` leads to the first.
   - A site of pages: each variant's pages sit under `/prototype/<letter>/`.
3. **Switcher:** how the switcher is added, inside the prototype area: a component around the prototype routes, rendered within the app's shell, or a script and stylesheet that each prototype page includes.
4. **Model source:** how the switcher shows a variant's model source: the bundler's raw-text import where there is one, otherwise a string in the variant list.
5. **Visual style:** where the look comes from: theme, design tokens, CSS variables, global styles, the app shell. Give paths, so that a sub-agent can read them.
6. **Running the app:** the commands that start it, the prototype area's full URL (with any base path or hash), and where a login comes from when the app needs one (a seed file, an environment variable, a section of the docs). Never the password or token itself: the file is committed.
7. **Commit hooks:** the hooks the project runs on commit, or "none".
8. **Render check:** the one command that proves a variant compiles and loads, e.g. the production build.

## How it runs

1. Fill each heading from the code.
2. Check what you've recorded: every path exists, nothing in the app already uses the `/prototype` route or the prototype folder, the start commands are defined (e.g. as scripts in the package manifest), and the render check runs. If it fails as the project stands, say so: `/prototype` relies on it.
3. Ask about every heading you couldn't fill or check, all at once, in `/grill-me`'s question format (numbered, titled, with your suggested answer, worded so "yes" accepts it), and wait.
4. Without a **Prototype setup** setting, if the repo root is published as it is (a static site served straight from the root), the file would be published with it. Suggest another path, e.g. `docs/PROTOTYPES.md`, and the line for the "Workflow skills" section of CLAUDE.md: `- **Prototype setup:** docs/PROTOTYPES.md`.
5. Show the draft, or on a rerun, the changes against the current file. Once the dev approves, write it, plus that CLAUDE.md line when needed.
6. Never commit. Tell the dev to commit it the project's way, and that `/prototype` finds it on branches started from where it's committed: the main branch, or a branch `/prototype` offers to branch from.

What comes next is the dev's call, usually `/prototype` once the file is committed.
