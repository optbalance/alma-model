# Task: set up a 4-line "cozy" status bar in this harness

You are running inside an AI coding harness (CLI agent). Configure its status bar / status line
to show the layout below. If this harness has no status-bar mechanism, say so and stop.

## Step 0 — ground rules for discovery

- Check each thing once, directly (`command -v <tool>`, read the documented config path, read the
  input). If it is not there, record it as **unavailable** and move on.
- Do not scan the whole filesystem (`find /`, `locate`), do not install packages, and do not retry
  the same lookup in other ways. A missing tool or field is an answer, not a problem to solve.
- In particular, git may not be installed on this host. That is fine: the bar shows "no git"
  (see Definitions). Do not look for git anywhere beyond `command -v git`.

## Step 1 — discover before building (do not skip)

1. Find this harness's status-bar mechanism in its docs/config (e.g. a command it runs, a
   template, a plugin hook). Note where its config lives and any existing status-bar script.
   Back up anything you will replace.
2. Capture the REAL data the harness passes to the status bar (e.g. temporarily tee stdin to a
   file in a temp directory) and inspect it. Do not guess field names from memory.
3. Find where the harness stores the session transcript/log, and check whether per-request token
   usage (input, cache read, cache write, output) is recorded there.
4. Find out how the harness handles compaction:
   - whether auto-compaction is enabled, and where that setting lives (config file, env var,
     settings command);
   - which settings change the trigger point (e.g. an explicit auto-compaction window or a
     percentage override), and whether the default trigger point is documented or exposed in
     the status-bar input;
   - what any usage percentage in the status-bar input is relative to: the full model window or
     the auto-compaction window. Check it against the token counts in the captured input. If it
     is relative to the auto-compaction window, it reveals that window's size;
   - how much the harness reserves, i.e. how far below the auto-compaction window it triggers.
     Compare with past automatic compactions in your transcripts, but only those made by the
     current harness version and model: defaults change between versions;
   - how a compaction (automatic or manual) is recorded in the transcript (a marker line, a
     summary entry, a new transcript file), so you can count them.
5. Report which of the fields below are available, which can be derived, and which are
   impossible. For an impossible field, show "?" (or the fallback text the layout names).
   Never invent a value.

## Step 2 — the layout

```
Line 1: ☕ <model> · ♨ <effort/reasoning level> · 🏡 <working dir, $HOME shown as ~> · 🌿 <git branch | "no git">
Line 2: 🪟 window  🎫 <context now> / <window size> tokens · ⟳ <context now> / <~autocompact threshold | ?> before autocompact | ⟳ no autocompact · 🗜 <n> compactions
Line 3: 🍂 step    📖 read <n> · ✎ write <n> · ✉ out <n> · 👣 <steps> steps
Line 4: 🧺 session 📖 read <n> · ✎ write <n> · ✉ out <n> · 🪙 ≈ $<price>
```

Example:
```
☕ Model X 1.0 · ♨ medium · 🏡 ~/projects/my-app · 🌿 main
🪟 window  🎫 50.1k / 1.0M tokens · ⟳ 50.1k / ~367.0k before autocompact · 🗜 2 compactions
🍂 step    📖 read 48.0k · ✎ write 2.1k · ✉ out 16 · 👣 12 steps
🧺 session 📖 read 556.2k · ✎ write 31.7k · ✉ out 9.0k · 🪙 ≈ $0.32
```

Example early in a session, when the threshold can't be estimated yet:
```
🪟 window  🎫 8.0k / 1.0M tokens · ⟳ 8.0k / ? before autocompact · 🗜 0 compactions
```

Example in a folder that is not a git repository (or on a host without git), with auto-compaction
turned off:
```
☕ Model X 1.0 · ♨ medium · 🏡 ~/scratch · 🌿 no git
🪟 window  🎫 50.1k / 1.0M tokens · ⟳ no autocompact · 🗜 0 compactions
```

## Definitions (these matter; follow them exactly)

- **Step** = one API request to the model. NOT one tool call: one request can make several
  parallel tool calls, or none (a final text reply is still a step).
- **read** = input tokens served from the prompt cache.
- **write** = input tokens written to the cache + uncached (fresh) input tokens.
  If the provider has no prompt caching, read = 0 and write = all input tokens; say so.
- **out** = output tokens (including reasoning/thinking tokens if the provider counts them there).
- **Line 3 (step)** = usage of the most recent request only, followed by the step count:
  `👣 <steps> steps` = number of steps in the session: unique request ids (see pitfall 3),
  including sub-agent/sidechain requests and requests made before any compaction.
- **Line 4 (session)** = sums over every request in the session, including sub-agent/sidechain
  requests if the harness logs them separately, and including requests made before any
  compaction. Session "read" grows roughly as steps × context size, because each step re-reads
  the whole context. That is expected, not a bug.
- **Context now** = full input of the latest request (read + write from line 3).
- **Line 2, three separate measures. Do not mix their denominators:**
  1. **Window**: `🎫 <context now> / <window size> tokens`. Line 2 shows no percentage, no
     progress bar and no usage-based colouring.
  2. **Autocompact frame**: `⟳ <context now> / <threshold> before autocompact`, where threshold
     is the context size (in tokens) at which auto-compaction triggers. If auto-compaction is
     turned off, show `⟳ no autocompact`. Otherwise show an approximate threshold, prefixed
     with `~`, from the first source that works:
     - the threshold itself, if the harness exposes it;
     - the auto-compaction window minus the harness's reserve. Take the window from the input
       if it is there. If not, derive it from a usage percentage that is relative to it:
       window ≈ context now × 100 / percentage, using the token count that percentage is based
       on. If the percentage is a whole number, only a range is known: use the full model window
       or the roundest size (100k, then 50k, then 10k steps) inside that range, so the number
       doesn't jitter between refreshes;
     - a setting the user made explicitly (an auto-compaction window or a percentage override),
       minus the reserve where it applies.
     If the reserve is unknown, use the window itself as the threshold and say so in your report.
     Show `⟳ <context now> / ? before autocompact` if none of these works, or while the
     percentage is below 5% (rounding makes the estimate too coarse). A usage percentage that is
     relative to the full model window says nothing about the threshold; don't derive one from it.
  3. **Compactions**: `🗜 <n> compactions` = number of compactions in the current session,
     automatic and manual counted together in one counter. 0 if none happened. Show "?" if the
     harness doesn't record them in a form you can count.
- **Branch**: read it live from git for the harness's working directory (from the input data,
  not the script's own cwd):
  - `command -v git` fails → `no git`;
  - `git --no-optional-locks -C <dir> branch --show-current` prints a name → that name;
  - prints nothing (detached HEAD) → `git --no-optional-locks -C <dir> rev-parse --short HEAD`;
  - either command fails (not a repo) → `no git`.
  Send git's stderr to /dev/null. Never let a git failure break or delay the rest of the bar.
- **Price**: prefer the harness's own cost figure. If it has none, compute from the model's
  published per-token prices (with separate cache-read / cache-write rates), and state which
  prices you used and their date. Prefix it with ≈.
- Numbers: 1234 → 1.2k, 1234567 → 1.2M; integers below 1000.

## Style ("cozy", warm-hearth palette, 256-colour ANSI)

- ember 173 (model), moss 143 (effort, steps, compactions), amber 214 (dir, out), sage 108
  (branch), lilac 140 (read, autocompact frame), rose 174 (write), cream 223 (window segment,
  price), bark-grey 242 (separators " · ", the "window"/"step"/"session" labels, and the
  "no git" / "no autocompact" fallback texts). Bold the model and the price.
- Line 2: the three segments (window, autocompact frame, compactions) each use one colour
  throughout (cream, lilac, moss), so they read apart at a glance. Do not colour parts of a
  segment differently, except the grey "no autocompact" fallback.
- Row labels: lines 2–4 are an icon, one space and a name ("window", "step", "session"),
  padded with spaces to the same width so the values line up:
  `🪟 window  `, `🍂 step    `, `🧺 session `. 🎫 marks the token counts on line 2.
- Omit a segment entirely if its value is unavailable (e.g. the harness exposes no effort level),
  rather than printing an empty segment. Exceptions: the branch segment always shows (a branch,
  a short hash, or "no git"), and the autocompact and compactions segments use the fallbacks
  defined above.

## Pitfalls we already hit (avoid them)

1. **Locale**: decimal-comma locales print "1,2k" / "$0,32". Force a C numeric locale
   (e.g. `LC_NUMERIC=C`) for number formatting.
2. **Empty fields shifting values**: in bash, `IFS=$'\t' read` collapses consecutive tabs, so an
   empty field shifts all later values. Use a non-whitespace separator (e.g. \x1f) or parse each
   field separately.
3. **Duplicate log lines**: one API request may be logged as several transcript lines (streaming
   chunks, one per content block). Deduplicate by the request/message id before summing or
   counting steps.
4. **Partial output**: the step's output count can be low while the response is still streaming.
   That is fine; it updates on the next refresh.
5. **Mixed denominators**: a ratio against the autocompact threshold next to "X / window
   tokens" looks wrong at a glance. Keep the window and the autocompact frame as separate
   segments, each with its own denominator.
6. **Hunting for git**: on hosts without git, some agents searched the disk for a git binary
   in a loop. `command -v git` failing means "no git". Stop there.

## Constraints

- Performance: the bar refreshes often. It must render in under 200 ms on a 10 MB transcript;
  measure it. Prefer a plain full rescan if it meets that budget. Only if it doesn't, cache
  totals (e.g. by transcript size/offset); the cache must then include the compaction count.
- Dependencies: prefer what's already installed (shell + jq, or the harness's native language).
  git is optional; the script must work without it.
- Keep data reading (top) separate from rendering (bottom), so the layout is reusable.

## Done when

- You have run the script against the captured real input and against a large transcript, and
  shown the rendered output (colours stripped) plus timing.
- You have shown line 1 in a directory without git (expect "🌿 no git").
- You have shown line 2 with the window, the autocompact frame (`~<number>` by default, `?` early
  in a session, and "no autocompact") and the compaction count, and stated where each value
  comes from.
- If the threshold is derived from a percentage, you have shown that it stays the same as the
  context grows (simulate several context sizes with their rounded percentages).
- You have listed each field as: native / derived / unavailable, and stated the definitions you
  used for read/write if the provider's token categories differ from the ones above.
