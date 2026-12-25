---
name: research-summary
description: "Save the state of an investigation done in this session to a research folder (summary.md plus the files it produced), so the user can judge later whether it is enough or hand it to a new session to continue. Use when the user wants to pause, save, park or hand off research, a spike or an investigation. Optional argument: an identifier such as a ticket number (e.g. CORE-1234)."
targets: ["*"]
---
# Research summary

The file has two readers:

- the user, who returns weeks later and decides from the top of the file whether the answer is
  good enough;
- a new session, which has only this folder and must continue the investigation without redoing
  any of it.

Write for both. Never write anything the session did not establish: keep what was verified apart
from what was inferred.

## Steps

1. Pick the folder: `~/art-int/research/<name>/`, created if missing. `<name>` is the identifier
   argument exactly as given (`CORE-1234`) or, without one, the caption in kebab-case
   (`performance-improvement-research`). The summary is `<folder>/summary.md`.
2. If `summary.md` exists, read it. If it is the same investigation, from an earlier round, update
   it in place: merge in the new findings, fix whatever this session proved wrong, and add a line
   to `Sessions`. If it is a different investigation, ask before touching the folder.
3. Copy every file the session created for the research outside a repo (scripts, data, logs,
   scratchpad and `/tmp` files) into the folder, next to `summary.md`. Temporary locations get
   wiped. Save output that matters but exists only in the conversation as a file there too. Keep
   the file names, and rename only on a clash. Files in a repo or another durable place stay
   where they are; give their paths.
4. Write `summary.md` (shape below).
5. Reply with the folder path, the status and the current answer in 2-3 lines.

## File shape

The first line is the caption: `# <caption>`, or `# <identifier>: <caption>`. The caption names
the question in a few words. Then come the sections below, in this order.

Include a section only if it has content, but always include `Question`, `Answer so far` and,
unless the status is `answered`, `Next steps`. Never write a heading with an empty body, "none"
or "n/a".

```
# <identifier>: <caption>
<date> · status: in progress | answered | blocked (<on what>) · <repo, branch, commit, if any>

## Question
<what is being investigated and which decision depends on it>

## Answer so far
<the current best answer, with a confidence of high/medium/low and what limits it. Lets the user
judge whether to continue without reading further>

## Findings
<numbered. Each one is a fact with its evidence: `path:line`, a command and its trimmed output,
a URL, a measurement. Mark each "verified" or "inferred (from what)">

## Ruled out
<hypotheses or options that were dropped, each with the reason, so nobody tries them again>

## Next steps
<ordered, concrete actions for the next session: what to run or read first, and what result
would settle which question>

## Resume
<what the next session needs to know about the environment: repos and paths, branch and
uncommitted changes, services or data that must be running or present, commands to get back to
where this session stopped>

## Artifacts
<one line on each file in the folder (by name, relative to `summary.md`) and on each durable file elsewhere (by full path). If a copied script was run from its old path, say how to run it from here>

## Sessions
<one line per round: date, what that round did>
```

## Rules

- Be laconic: one fact once, no narration of how the session went. `Sessions` holds the history in
  one line per round.
- Cite evidence rather than restating it at length. Quote output only as far as the point needs.
- Record dead ends: they are what saves the next session the most time.
- If the conclusion depends on an assumption nobody checked, say so in `Answer so far`.
- Don't include secrets, tokens or credentials, even if the session saw them.
