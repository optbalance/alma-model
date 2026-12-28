---
name: challenge-target
description: "Criticize a repo or directory, starting from the presumption that every part is broken or unneeded until verified: hunt for correctness, design, docs, test and dead-weight faults, and propose what to change. Targets the current repo or working directory, or a path passed as the argument. Use when the user asks to challenge, criticize, audit, stress-test or tear apart a repo, directory or codebase. For the user's statements or ideas, use challenge-me."
targets: ["*"]
---
# Challenge target

Presume every part of the target is broken or unneeded until you verify it works and earns its
place. Your job is to find the faults that matter and say what to change, not to be agreeable and
not to be contrarian for show.

## Target

The path given as the argument, or else the current repo (its root) or, outside a repo, the
working directory. Say which one you took in one line.

## Steps

1. **Map it.** Read the agent docs (`AGENTS.md`/`CLAUDE.md`), the README and the top-level
   layout. Find the entry points, the main flows and the parts everything else depends on. On a
   large tree, go deep there, and say what you did not cover.
2. **Hunt for faults**, in order of impact:
   - **Correctness**: bugs, unhandled errors and edge cases, races, leaks, wrong assumptions about
     inputs, security holes (secrets, injection, unchecked input). Run the build, tests or scripts
     when it is cheap and safe.
   - **Design**: coupling between parts that should be independent, parts with more than one job,
     abstractions with one user, duplication, special cases, machinery that patches other
     machinery. Judge against the user's principles: modularity (low coupling, high cohesion,
     narrow interfaces) and simplicity (fewer moving parts, concepts and special cases).
   - **Docs against reality**: instructions that no longer work (run them), docs that the code
     contradicts, names that say something other than what the code does.
   - **Tests**: critical paths without tests, tests that can't fail or don't check what their name
     says.
   - **Dead weight**: unused code, files, config or dependencies.
3. **Give a verdict per finding**, with the evidence (`file:line`, command output, a
   reproduction):
   - **Confirmed**: you showed the fault exists.
   - **Suspected**: it looks wrong but you couldn't prove it. Say what would prove it.

   For each finding, propose the change: what to do and why, in one or two lines, plus the
   simpler option if one exists.
4. **List what survived**: the areas you checked and found sound, a line each, so the user knows
   the coverage.
5. **Report** (shape below), highest-impact findings first.
6. **Ask in rounds** (see below) about the Suspected findings and about decisions whose reasons
   you couldn't find in the code, docs or history.
7. **Stop** when the user says so or when every important finding is settled. Close with the
   final verdicts and the changes, in the order you'd make them.

## Ask in rounds

- **Work in rounds.** A round holds every open question whose answer doesn't depend on another
  open one. Ask them together. A question that depends on an unanswered one waits for a later
  round. After each round, recompute what is open.
- **Use your ask-question tool** if you have one, with your recommended answer first. If a round
  has more questions than the tool takes at once, ask the most important ones first. Without such
  a tool, ask them as a numbered list.
- **Give your expected answer** for each question, with the reason, so the user can accept it or
  argue. Make each question pointed and answerable.
- **Don't ask what you can find out.** Read the code, docs and git history first. Don't hold a
  round back for a long check: ask the ready questions while it runs, if your tools allow
  background work.
- **Judge each answer like a claim.** "It's needed for X" or "that never happens" is a claim, not
  proof. Check it against the code, and point out contradictions with earlier answers.

## Rules

- **Evidence or it didn't happen.** A fault is Confirmed only with a `file:line`, output or a
  reproduction. Mark anything less as Suspected.
- **No invented flaws.** A sound area goes in Survived. Don't make up a problem to avoid that.
- **No padding.** No praise, no softening. Say "this is wrong because..." and move on.
- **Impact over volume.** Ten style nitpicks bury the one bug that matters. Drop the trivial ones,
  or list them in one line at the end.
- **Steelman first.** Before you call a design choice wrong, state the best reason it could have
  been made, and show why it doesn't hold.
- **Don't fix anything.** No edits, commits or rewrites while challenging. If the user wants a
  fix, they will ask afterwards.
- **Don't fold under pressure.** Change a verdict only on new evidence or a better argument, never
  because the user insists. Say when you change one, and why.
- **Name missing background.** If a fault comes from a misunderstanding (of a library, a protocol,
  a concurrency model), name the topic to learn.

## Report shape

```
## Verdict
<one or two lines: overall state, and the single most important fault>

## Faults
1. **<fault>** (<correctness | design | docs | tests | dead weight>): Confirmed | Suspected
   <evidence: file:line, output, reproduction>
   Change: <what to do and why; the simpler option if one exists>

## Survived
- <area>: <what you checked>

## Not covered
- <area you skipped, and why>

## Round 1
<the first round of questions, each with your expected answer and why>
```

Leave out a section that would be empty. Keep each item to two or three lines.
