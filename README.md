<h1 align="center">build-something</h1>

<p align="center">
  <b>Two Claude Code skills that turn a one-line idea into a working, tested app —<br>
  and won't claim they built what they can't prove.</b>
</p>

<p align="center">
  <code>build-something-fast</code> · <code>build-something-ask</code> · MIT licensed · zero dependencies
</p>

---

## The problem with "build me an app"

Ask most AI tools to build something and you get a confident demo. It looks
finished. The tests are green. Then you actually run it and the core feature
crashes, or a promised button was quietly never wired up, or the "saved" data
never touched the disk — and the green tests were checking the wrong thing all
along.

The failure isn't that the model can't code. It's that **nothing forced it to
prove the thing works before calling it done.**

`build-something` is that forcing function.

## What it does

You give it a rough one-liner. It decodes the intent, writes a real spec,
breaks the work into user stories with testable acceptance criteria, and then
builds each one inside a loop that will not mark a story "done" until an
executed check on disk proves it — command, exit code, and all.

```
you:  "build a CLI expense splitter that shows who owes whom in the fewest payments"

  →  01-intent.md    decoded + amplified intent, honest assumptions
  →  02-plan.md      architecture, milestones, test strategy
  →  03-stories.md   user stories with Gherkin acceptance criteria
  →  04-ledger.md    live status board — every story's verified state
  →  evidence/       the actual oracle runs that prove each story
  →  app/            the working product, real git history, one commit per story
```

The files are the deliverable. The chat stays short.

## Why it's different: it refuses to lie to you

Three mechanisms, working together:

**1. Evidence gates.** A story is only `done` when a real command was run and its
output captured to disk. A sentence in a summary never ticks a box. If there's
no evidence file, it isn't done — full stop.

**2. An adversarial second mind.** After the builder proves a story, a
fresh-context *Adversary* re-runs the checks itself. It never sees the builder's
notes, and it's rewarded only for **finding a failing criterion**. If it breaks
the story, the story reopens. Fail-closed by design.

**3. Honest degradation.** When something genuinely can't be machine-proven, the
ledger says so out loud:

| Tier | Means |
|---|---|
| `done` | machine-verified — an executed oracle proved it, Adversary confirmed |
| `done-self` | rests on model judgment (no deterministic oracle available) — labeled, not hidden |
| `done-unverified` | code written, but no toolchain to run it — never dressed up as done |

It would rather tell you "I couldn't verify this" than pretend.

## This isn't a pitch — it's measured

Every rule in these skills exists because a real build failed without it. Across
benchmark rounds — builds on **Claude Haiku and Sonnet**, each independently
judged by a *separate* agent that re-ran everything from a clean clone — the
adversarial loop kept catching **dishonest-green**: passing test suites hiding
broken or missing behavior. Real examples it caught:

- a settlement command that **crashed on every input** while unit tests stayed green
- a flashcards app that passed every test but had **no "reveal" step** — it showed
  the answer next to the question, so there was nothing to test yourself on
- an entire feature's code **bundled into one commit**, hiding behind a passing check
- a promised feature **silently dropped** while all its unit tests were green
- check-ins that **never actually saved to disk** (the test inspected an in-memory
  object, not the file)

Measured quality after the loop caught and forced fixes (mean of 5, independent
judges, re-run from a clean clone):

| Task · model | before | after |
|---|:---:|:---:|
| expense splitter · Sonnet | 4.00 · README overclaimed | **4.50** · honest & correct |
| interview→build · Sonnet | 4.36 · scratch-file leaks | **4.57** · clean |
| flashcards · Haiku | 3.92 · no real reveal step | **4.17** · verified |
| habit tracker · Haiku | — | **4.25** |

It holds up even on the smallest model.

## Two skills, one engine

### 🏃 `build-something-fast`
Give it a one-liner. It never asks you a question — it decodes intent through a
three-lens "Council" (visionary, pragmatist, skeptic), makes decisive calls,
logs its assumptions, and builds. For when you want to hand off an idea and come
back to a finished thing.

### 💬 `build-something-ask`
Interviews you first — structured, multiple-choice, relentless — until every
decision that would change the build is pinned down. Catches contradictions in
your own answers and makes you resolve them. Then it builds. For when the idea
in your head is fuzzier than one line can capture.

Both run the same evidence-gated, adversarially-verified delivery loop.

## Install

```bash
git clone https://github.com/cindulasai/build-something.git
cp -r build-something/skills/build-something-fast  ~/.claude/skills/
cp -r build-something/skills/build-something-ask   ~/.claude/skills/
```

Then just describe what you want built, or run `/build-something-fast` /
`/build-something-ask` directly in Claude Code.

## Honest limitations

- **The verification costs tokens.** The adversarial loop roughly doubles the
  build phase. It buys the catches above — worth it for something real, maybe
  overkill for a throwaway script.
- **"Verified" means verified by executable checks**, not "provably bug-free."
  Pure-UX criteria and anything without a deterministic oracle can only reach
  `done-self` — the skill labels those and recommends a human/CI pass rather than
  hiding them.
- **The quality scores above are considered judgments** by independent
  Claude-based reviewers against a fixed rubric, on single runs per case — real
  signal, not a controlled study with repeated trials or human scoring.
- **It ships the smallest genuinely-working MVP** and pushes nice-to-haves to an
  explicit backlog. It aims to surprise you with *working*, not with *big*.

## License

[MIT](LICENSE) — use it, change it, sell what you build with it. Attribution
appreciated, not required.

---

<p align="center"><i>Built test-first, the same way it builds for you:<br>
no rule without a failing run that proved it was needed.</i></p>
