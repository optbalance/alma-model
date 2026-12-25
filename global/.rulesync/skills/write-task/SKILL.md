---
name: write-task
description: "Write a task (feature, refactor, bugfix or spike) that a coding agent or developer can implement without asking questions. Use when the user asks to write, draft, spec or review a task, story, ticket or spec for a change."
targets: ["*"]
---
# Write a task

The reader is a capable agent who has the repo but not this conversation, and who may run
unattended with nobody to ask. Your job is to hand over the **decisions**. The reader can derive
the mechanics.

## Steps

1. Read the project's agent docs (`AGENTS.md`/`CLAUDE.md`, the spec index) and the code the task
   touches. Without this, you can't tell what goes without saying.
2. Pick the type: feature, refactor, bugfix or spike (templates below). A chore (upgrade, rename,
   docs) is a small feature. If the task mixes types, split it. A refactor that is needed before
   a feature is its own task.
3. Resolve the design questions. Ask the user about the ones that change the outcome. Settle the
   rest yourself and say so in a line. Don't hand off a task with blocking open questions.
4. Write it from the template, then do the cut pass.
5. Save it as `~/art-int/output/tasks/<product>/<task>.md`, creating the folders if needed:
   - `<product>`: the project's repo folder name (e.g. `shovel`). If the task isn't about a
     product, drop that folder and save it as `~/art-int/output/tasks/<task>.md`.
   - `<task>`: kebab-case type and title, e.g. `refactor-split-market-trader.md`.
   - If the file exists, ask before overwriting it.
6. Reply with the path and a few lines on the decisions you settled yourself, not the whole task.

## What earns a line

Keep a line only if it does one of these:

- **Decides**: without it, the reader could reasonably do something else (names, signatures,
  ordering, error semantics, where code lives).
- **Pins a contract**: something another part, a user or a later task relies on.
- **Warns of a trap**: a non-obvious thing the reader can't check, e.g. a Dockerfile the agent
  can't build, or data that exists only on the user's machine.

Cut:

- **Project rules**: anything already in the agent docs (test policy, the verify command, protected
  files, conventions). Mention only a task-specific exception.
- **"Same as today", repeated**: state the invariant once, in the acceptance criteria ("behavior
  unchanged, except the intended changes").
- **Long lists a rule can replace**: write "X gets everything except A and B", not every member.
- **Edits the reader will find anyway**: write "update every doc/script that names X", and add only
  the content decisions (what a new section must say).
- **Duplicates**: each fact appears once. An edge case sits next to the rule it qualifies, not in
  a separate section that restates it.
- **Implausible non-goals**: list only scope creep the reader might actually start.

Style: imperative, present tense. Use code names in backticks, short bullets and numbered lists
only where order matters. Aim for one screen; past two, split the task.

## Ticket shape

- The first line is the caption: `# <Type>: <title>`, where the title says the outcome in a few
  words. Nothing comes before it, not even frontmatter.
- Then come the description sections, then `## Acceptance criteria`, then `## Out of scope`, which
  is always last. Nothing comes after `Out of scope`.
- Include a section only if it has content. Never write a heading whose body would be empty,
  "none", "n/a", "TBD" or a restatement of another section. The template sections are a menu, not
  a checklist. Only the caption, the first section and `Acceptance criteria` are required. A ticket
  with three sections is normal.

Where a point goes:

- **Acceptance criteria**: everything a reviewer can check on the result, including invariants
  ("the moved tests pass with unchanged expectations", "the protocol is untouched"). If a point
  states what must stay true, it belongs here.
- **Out of scope**: work the reader might start but must not do.
- **Description sections**: everything else, i.e. the decisions and the facts that guide the
  work. A point is never in two places.

## Templates

Copy the headings of the sections you use. The text in `<...>` says what goes in each one.

### Feature

```
# Feature: <title>
## Goal
<what changes for whom, and why: 1-3 sentences>
## Context
<starting points: files, classes, docs; current behavior worth knowing>
## Design
<decisions: interfaces, data shapes, ordering, errors, config. Numbered if referenced>
## Traps
<non-obvious breakage the reader can't verify>
## Acceptance criteria
<checks on the result, including invariants; commands with expected results; mark manual checks "(user)">
## Out of scope
<scope creep the reader might actually start>
```

### Refactor (no behavior change)

```
# Refactor: <title>
## Goal
<the pain it removes: 1-2 sentences>
## Context
<where the code is now>
## Design
<target structure: modules, dependencies, what moves where (as rules), new seams/APIs>
## Intended behavior changes
<numbered; each with its reason>
## Traps
<non-obvious breakage the reader can't verify>
## Acceptance criteria
<behavior unchanged except the intended changes; tests move with unchanged expectations; an equivalence check (same input, same output); user checks>
## Out of scope
<tempting follow-ups that belong to other tasks>
```

### Bugfix

```
# Bugfix: <title: the wrong behavior>
## Symptom
<what is observed, where, since when, how often; expected vs actual>
## Repro
<minimal steps or input; "not reproduced" if so>
## Evidence
<log lines, stack trace, run ids, trimmed to what matters>
## Cause
<known root cause, or a suspect area plus "confirm the root cause first". If the fix needs a design decision, report it instead of choosing>
## Acceptance criteria
<a regression test that fails before the fix and passes after; repro no longer fails; what must not change>
## Out of scope
<related defects or cleanups not to fix here>
```

### Spike (research, no production code)

```
# Spike: <title: the question>
## Question
<the question, and the decision the answer feeds>
## Known
<what has been tried, ruled out or decided already>
## Options
<candidates, plus "others if you find better ones"; how to judge them: performance, complexity, cost, risk>
## Budget
<timebox or effort cap; where throwaway code may go>
## Acceptance criteria
<report at <path>: findings, options with tradeoffs, recommendation, confidence, follow-up tasks>
## Out of scope
<production code; questions this spike does not answer>
```

## Review mode

When asked to review a task, save the rewrite as in step 5, then reply with a short list of the
cuts and why. Flag contradictions, as well as decisions the task leaves to chance.
