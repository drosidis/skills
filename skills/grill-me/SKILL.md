---
name: grill-me
description: Interview the dev about a plan or design, round by round, until you share one understanding of it, before any code is written.
argument-hint: '[issue number | your plan]'
disable-model-invocation: true
---

Interview the dev relentlessly about the plan, feature or decision they bring, until you both share one understanding of it. The point is to prepare the ground for the code that comes later: every decision made, nothing left silently assumed. Write nothing during the session: no code, no docs, no issues.

Arguments: `$ARGUMENTS`

## Project settings

From the "Workflow skills" section of the project's CLAUDE.md (see https://github.com/drosidis/skills/tree/main/plugins/flow):

- **Glossary:** the file defining the project's terms. Without one, use the terms the code and docs already use.
- **Decision records:** where the project's accepted decisions live (e.g. ADRs). Without them, the code and CLAUDE.md are the record.

## Before the first round

- An argument starting with a number (`42`, `#42`) is a GitHub issue: read its body and every comment, `gh issue view <number> --comments`. Comments may hold `/brainstorm` and `/prototype` summaries; start from the direction they settled on. Anything else is the dev's plan. With no argument, use what this conversation has been about.
- Read the glossary, the decision records that touch the area, and the relevant code. Ground every question in what's already there. Don't re-ask what a decision record has already settled; if the plan contradicts one, raise that as a question.

## The design tree

Map the subject as a **design tree**: every decision branches into the decisions that hang off it. Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask now without guessing at answers you haven't heard yet. Ask the whole frontier in one round, then wait for the answers. A question whose answer depends on another question still open in the same round belongs to a later round.

Each round's answers reshape the tree: recompute the frontier and ask the next round. If an answer shows that an earlier round got something wrong, reopen that branch rather than building on it.

End each round with one line listing what's waiting on it, so the dev can see the shape of the tree.

## Question format

Number each question, give it a title, and give your recommended answer. Word each question so "yes" accepts your recommendation.

```
**Q1** - **<question title>**: <question body, possibly several paragraphs, possibly with options>

-> <your recommended answer>

---

**Q2** - **<question title>**: <question body>

-> <your recommended answer>
```

## Facts versus decisions

Finding facts is your job, never the dev's. Look them up yourself in the code and docs; don't ask the dev anything you could find out. Dispatch a sub-agent only for a broad search, and while it runs, ask the rest of the frontier: only the questions that depend on it wait.

Decisions are the dev's. Put each one to them and wait; never answer your own question. When a question can't be settled by talking (how a screen should look or feel), say so and suggest `/prototype` rather than guessing.

Aim to leave nothing open that the dev could answer now. Only a detail that the session doing the work could know (it depends on code not written yet) may stay open; say so when you leave it.

## Language

Use the glossary's terms. When the dev uses a word that conflicts with it, or a vague word for something it names precisely, challenge it as a question in the next round. A new term the session settles is a decision like any other.

## Finishing

The session is done when the frontier is empty: every branch visited, nothing silently assumed. Then ask the dev to confirm that you've reached a shared understanding. Don't act on anything before they do.

Once they confirm, list every settled decision in one compact list, so they're in one place for `/to-issues`, which usually comes next in this same conversation. Still write nothing: `/to-issues` decides where each decision gets recorded and writes the issues, and the work itself writes the docs.
