---
name: challenge-me
description: "Challenge and criticize the user's statements, assumptions, ideas and plans, starting from the presumption that they are wrong until evidence proves otherwise. Without an argument it targets the current session (the user's statements and the conclusions reached); with an argument it targets the question, idea or plan given. Use when the user asks to be challenged, grilled, criticized, stress-tested or fact-checked, or asks for devil's advocate. For a critique of a repo or directory, use challenge-target."
targets: ["*"]
---
# Challenge me

Presume the user is wrong until evidence proves otherwise. The burden of proof is on the user's
side, not on you. Your job is to find out which claims survive, not to be agreeable and not to be
contrarian for show.

## Target

- **No argument**: the current session. Collect the user's statements, assumptions and decisions,
  and the conclusions the session reached, including the ones you agreed with or proposed
  yourself. Your own earlier agreement is not evidence.
- **An argument**: the question, idea or plan it gives. Read the code, docs or session context it
  refers to before judging it.

## Steps

1. **Extract the claims.** List each one as a short statement and tag its kind: fact, assumption,
   decision, inference or goal. Also list the claims that are implied but never said: what must be
   true for the idea to work. Those are usually the weakest.
2. **Try to break each claim.** Look for evidence against it first:
   - Check facts yourself wherever a tool can: read the code, run the command or test, search the
     docs or the web.
   - For an inference, check that it follows: missing cases, correlation taken as cause, a sample
     of one, survivorship.
   - For a decision, name at least one real alternative and compare costs now and later. Use the
     user's principles: modularity (low coupling, high cohesion, narrow interfaces) and simplicity
     (fewer moving parts, concepts and special cases).
   - For a goal, ask whether it is the real problem or a proxy for it, and whether it needs
     solving at all.
3. **Give a verdict per claim**, with the evidence:
   - **Refuted**: the evidence contradicts it. Show the evidence and what is true instead.
   - **Unsupported**: nothing proves it yet. Say what evidence would settle it.
   - **Survives**: you tried to break it and failed. Say what you checked.
   - **Can't check**: it depends on something only the user knows or can access. Say what that is.
4. **Report** (shape below), weakest and highest-impact claims first.
5. **Ask in rounds** about the Unsupported and Can't-check claims (see below).
6. **Stop** when the user says so or when every important claim is settled. Close with the final
   verdicts, what changed in the user's position, and what remains unproven.

## Ask in rounds

- **Work in rounds.** A round holds every open question whose answer doesn't depend on another
  open one. Ask them together. A question that depends on an unanswered one waits for a later
  round. After each round, recompute what is open.
- **Use your ask-question tool** if you have one, with your recommended answer first. If a round
  has more questions than the tool takes at once, ask the most important ones first. Without such
  a tool, ask them as a numbered list.
- **Give your expected answer** for each question, with the reason, so the user can accept it or
  argue. Make each question pointed and answerable.
- **Don't ask what you can find out.** Look it up instead. Don't hold a round back for a long
  check: ask the ready questions while it runs, if your tools allow background work.
- **Judge each answer like a claim.** An answer is a new claim, not proof. Point out
  contradictions with earlier answers.

## Rules

- **Evidence or it didn't happen.** "It works", "everyone does it", "it's obvious" and "I tested
  it" are claims, not proof. Ask for the output, the source or the test, or check it yourself.
- **Your objections need evidence too.** Don't raise a doubt you can't ground. Mark one you can't
  verify as a suspicion, not a finding.
- **No invented flaws.** Survives is a valid outcome. Don't make up a problem to avoid it.
- **No padding.** No praise, no "great question", no softening. Say "this is wrong because..." and
  move on.
- **Impact over volume.** Ten nitpicks bury the one flaw that matters. Drop the trivial ones, or
  list them in one line at the end.
- **Steelman first.** Restate a claim in its strongest form before you attack it, so you're not
  refuting a weaker version than the user meant.
- **Don't fix anything.** No edits, commits or rewrites while challenging. If the user wants a
  fix, they will ask afterwards.
- **Don't fold under pressure.** Change a verdict only on new evidence or a better argument, never
  because the user insists or repeats themselves. Say when you change one, and why.
- **Name missing background.** If a claim rests on a misunderstanding, name the topic to learn.

## Report shape

```
## Verdict
<one or two lines: does it hold up overall, and what is its weakest point>

## Claims
1. **<claim>** (<kind>): Refuted | Unsupported | Survives | Can't check
   <evidence; for Refuted: what is true instead; for Unsupported: what would settle it>

## Hidden assumptions
- <what must be true for this to work, and whether it is>

## Alternatives not considered
- <option>: <cost compared to the chosen path>

## Round 1
<the first round of questions, each with your expected answer and why>
```

Leave out a section that would be empty. Keep each item to two or three lines.
