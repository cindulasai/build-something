# build-something skills

Two Claude Code skills that turn a one-line idea into a **working, tested,
runnable app** — and, unlike most "build me an app" tools, **refuse to claim
they built something they can't prove they built.**

- **`build-something-fast`** — give it a rough one-liner; it decodes the intent,
  plans, decomposes into user stories, and builds end-to-end without asking you
  anything.
- **`build-something-ask`** — interviews you first with structured
  multiple-choice questions until every decision is pinned down, then builds.

Both share the same delivery engine. The differentiator isn't "it writes code" —
plenty of tools do that. It's the **evidence-gated, adversarially-verified loop**
underneath.

## Install

Copy each skill folder into your Claude Code skills directory:

```bash
cp -r skills/build-something-fast  ~/.claude/skills/
cp -r skills/build-something-ask   ~/.claude/skills/
```

Then invoke by describing what you want to build, or run
`/build-something-fast` / `/build-something-ask` directly.

## Why this is different from a prompt that says "build my app"

Most build tools optimize for a confident-looking demo. These optimize for
**not lying to you.** Three mechanisms make that real:

1. **Evidence gates.** A user story is only marked `done` when a captured oracle
   run on disk (exact command + exit code) proves it. A narrative claim never
   ticks a box.
2. **An adversarial second mind.** After the builder self-proves a story, a
   fresh-context "Adversary" re-runs the oracles itself — it never reads the
   builder's notes, and it's rewarded only for *finding a failing criterion*.
   Fail-closed: if it finds one, the story reopens.
3. **Honest degradation tiers.** When something can't be machine-proven, the
   ledger says so — `done` (machine-verified) vs `done-self` (model judgment
   only) vs `done-unverified` (no toolchain). It never dresses an unverified
   result up as a verified one.

## This isn't a claim — it's measured

The skills were built test-first: every rule exists because a real run failed
without it. Across benchmark rounds (builds on Haiku and Sonnet, each
independently judged by a fresh agent that re-ran everything from a clean
clone), the adversarial loop repeatedly caught **dishonest-green** — passing
test suites that hid broken or missing behavior:

- a settlement command that crashed for every input while unit tests stayed green;
- a flashcards app that passed every test but had no "reveal" step — it showed
  the answer next to the question, so there was nothing to test yourself on;
- an entire implementation bundled into one commit, hidden behind a passing check;
- a promised feature silently dropped while all unit tests were green;
- check-ins that never actually persisted to disk (the test inspected the
  returned object, not the file).

Measured quality (mean out of 5, independent judges who re-ran from a clean clone):

| Task / model | earlier version | current |
|---|---|---|
| expense splitter (Sonnet) | 4.00, README overclaimed | **4.50**, honest + correct |
| interview→build (Sonnet)  | 4.36, scratch-file leaks | **4.57**, clean |
| flashcards (Haiku)        | 3.92, no real reveal step | **4.17**, verified |
| habit tracker (Haiku)     | — | **4.25** |

Process overhead (spec artifacts vs. app code) is roughly 0.8–1.4× — it holds up
even on Haiku.

## What you get from a run

```
builds/<slug>/
  01-intent.md   # decoded + amplified intent, honest assumptions
  02-plan.md     # architecture, milestones, test strategy
  03-stories.md  # INVEST user stories with Gherkin acceptance criteria
  04-ledger.md   # live status board — every story's verified state
  evidence/      # the oracle runs that prove each story (command + exit code)
  app/           # the working product, its own git history, per-story commits
```

The files are the deliverable. Chat output stays short.

## Honest limitations

- The adversarial loop roughly doubles the token cost of the build phase. It buys
  the dishonest-green catches above; on a throwaway script you may not want it.
- "Verified" means *verified by executable oracles*, not "provably bug-free."
  Pure-UX criteria and anything without a deterministic oracle can only reach
  `done-self` — the skill labels these and recommends an independent human/CI
  pass, rather than hiding them.
- Quality scores above are considered judgments by independent Claude-based
  reviewers against a fixed rubric, on single runs per case — real signal, but
  not a controlled study with repeated trials or human scoring.
- It builds the smallest genuinely-working MVP by design and defers
  nice-to-haves to an explicit backlog. It surprises people with *working*, not
  with *big*.

## License

MIT — see [LICENSE](LICENSE). (Update the copyright holder line to your name or
handle before publishing.)
