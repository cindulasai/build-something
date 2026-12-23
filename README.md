Free, open-source hobby project. No affiliation.

<h1 align="center">build-something</h1>

<p align="center">
  <b>Turn a one-line idea into a working, tested app —<br>
  with a build that won't call itself "done" until it can prove it.</b>
</p>

<p align="center">
  <code>build-something-fast</code> · <code>build-something-ask</code> · MIT · zero dependencies
</p>

---

## The one layer this adds

Lots of tools can turn an idea into a plan and then into working code. What I
always wanted was a build that is **honest about what it actually checked** —
because the worst bug isn't a crash, it's an AI cheerfully saying **"done!"** over
something that quietly doesn't work.

So `build-something` takes a normal Spec → Plan → Stories → Build flow and adds
one thing on top:

> **Nothing is marked `done` until a real test actually runs and passes, a second
> "adversary" then re-runs that test trying to break it, and if something truly
> can't be checked, the build says so plainly instead of pretending.**

That one idea is the whole point. Everything else just supports it.

## Who is this for?

- **Indie makers & solo devs** who want to hand off a rough idea and come back to
  something that *actually runs*, not a demo that falls over on the first real input.
- **Non-experts and "vibe coders"** who can describe what they want but can't
  always tell whether the AI's "it works!" is true — the honesty tiers do that
  telling for them.
- **Busy engineers** who want a first cut scaffolded and self-verified, so review
  starts from a working, evidence-backed baseline instead of a hopeful one.
- **Educators & learners** who want to *see* disciplined delivery — specs,
  acceptance criteria, evidence, per-story commits — modeled end to end.
- **Anyone who's been burned** by an AI build that passed its tests and still
  didn't work.

## When to use it (and when not)

**Reach for it when** you want a small, complete, genuinely-working app or tool
built from a short prompt, and you care more about *"is this actually true?"* than
about raw speed.

**Maybe skip it when** you're writing a throwaway one-off script (the verification
loop is deliberate overhead), or when you're deep in an existing large codebase
that needs surgical edits rather than a fresh build — the composable Superpowers
skills or a spec-kit workflow may suit that better. Good tools are honest about
their edges too.

## What can you build with it?

It shines on **self-contained apps and tools with a testable core**:

- CLI tools — expense splitters, todo/habit trackers, converters, schedulers
- Small web apps & games — puzzle games, dashboards, trackers (zero-build,
  browser-native)
- Data & scripting utilities — parsers, generators, report builders
- Practical automations — anything with clear inputs, outputs, and rules

**Try pasting one of these:**

```text
/build-something-fast build a CLI expense splitter that settles group debts in the fewest payments
/build-something-fast make a browser puzzle game where you slide numbered tiles back into order
/build-something-fast build a markdown habit tracker with daily check-ins, streaks, and a weekly summary
/build-something-ask  create a flashcards CLI with spaced repetition and retention stats
/build-something-fast build a command-line pomodoro timer that logs sessions and shows daily focus stats
/build-something-ask  make a tiny web dashboard that charts any CSV file I drop into it
/build-something-fast build a tool that turns a folder of photos into a printable contact-sheet PDF
/build-something-fast write a CLI that renames messy downloads into a clean dated, titled format
```

(`/build-something-fast` hands off and builds; `/build-something-ask` interviews
you first — pick whichever fits the moment.)

Rule of thumb: **if "does it work?" can be answered by running something, this
loop will make sure it does.**

## Start small — then grow it big, the same way

The MVP is a **foundation, not a ceiling.** Every build ships as a real git
repository with one verified commit per story, a written plan, and an explicit
**Out-of-MVP backlog** of the nice-to-haves it deliberately deferred. When you're
ready for more, point the same skill back at the same build — pull items off the
backlog, add new stories, layer on features — and it picks up from the ledger
right where it left off.

**Grow an existing build with follow-ups like:**

```text
/build-something-fast add CSV export and a monthly summary to the expense splitter
/build-something-fast add 20 more levels and a best-time leaderboard to the tile puzzle
/build-something-fast add reminders and a dark theme to the habit tracker
/build-something-fast add tags and a "hardest cards" review mode to the flashcards app
/build-something-fast add a long-break cycle and a weekly report to the pomodoro timer
```

Here's why growing it *with the same skill* matters, and it's the whole point:
**every new feature travels through the exact same evidence-gated, adversarial
verification — and a regression sweep re-runs the entire existing suite before
anything new is accepted.** Most AI builds are trustworthy at v1 and a house of
cards by v5, because each added feature quietly risks the ones before it. Here, a
new story can't reach `done` until its own checks pass *and* nothing already
shipped broke. So the app grows one proven step at a time: scaling up never means
trading away the honesty you started with.

Ship a walking skeleton this afternoon; grow it into something substantial over
the following weeks — same skill, same discipline, same receipts at every size.

## The two skills

### 🏃 `build-something-fast`
One-liner in, finished thing out — **it reads your intent and amplifies it.**
It never asks you a question. Instead it decodes what you *actually* want from a
rough seed idea and expands it into a fuller vision — then a three-lens "Council"
(visionary, pragmatist, skeptic) resolves every ambiguous call for you and logs
its assumptions so nothing is hidden, and it builds. Fully intent-driven: you
hand off an idea, it fills in the rest thoughtfully, and you review a result
instead of answering a questionnaire.

### 💬 `build-something-ask`
Interviews you first — structured, multiple-choice, and genuinely relentless —
until every decision that would change the build is settled. It even catches
contradictions in your *own* answers and asks you to resolve them. For when the
idea in your head is fuzzier than one line can hold.

Both run the exact same evidence-gated, adversarially-verified delivery loop.

## How the honesty works

**1. Evidence gates.** A story is `done` only when a real command ran and its
output — command + exit code — was captured to disk. A sentence in a summary
never ticks a box.

**2. An adversarial second mind.** After the builder proves a story, a
fresh-context *Adversary* re-runs the checks itself. It never sees the builder's
notes and is rewarded only for **finding a failing criterion**. If it breaks the
story, the story reopens. Fail-closed by design.

**3. Honest degradation — the part I care about most.**

| Tier | Means |
|---|---|
| `done` | machine-verified — an executed oracle proved it, Adversary confirmed |
| `done-self` | rests on model judgment (no deterministic check available) — labeled, never hidden |
| `done-unverified` | code written, but no toolchain to run it — never dressed up as done |

It would rather tell you *"I couldn't verify this"* than pretend it did.

## This isn't a pitch — it's measured

Every rule here exists because a real build failed without it. Across benchmark
rounds — builds on **Claude Haiku and Sonnet**, each independently judged by a
*separate* agent that re-ran everything from a clean clone — the loop repeatedly
caught **"dishonest-green"**: passing test suites hiding broken or missing work.
Real catches:

- a command that **crashed on every input** while unit tests stayed green
- an app that passed every test but had a **missing core interaction** — technically
  correct, experientially broken
- a whole feature's code **bundled into one commit**, hiding behind a passing check
- a promised feature **silently dropped** while its unit tests stayed green
- saves that **never actually reached disk** (the test checked memory, not the file)

Measured quality after the loop caught and forced fixes (mean of 5, independent
judges, clean-clone re-runs):

| Task · model | before | after |
|---|:---:|:---:|
| expense splitter · Sonnet | 4.00 · README overclaimed | **4.50** · honest & correct |
| interview→build · Sonnet | 4.36 · scratch-file leaks | **4.57** · clean |
| flashcards · Haiku | 3.92 · missing interaction | **4.17** · verified |
| habit tracker · Haiku | — | **4.25** |

It holds up even on the smallest model — which matters, because good tools
shouldn't require the biggest one.

## Install

```bash
git clone https://github.com/cindulasai/build-something.git
cp -r build-something/skills/build-something-fast  ~/.claude/skills/
cp -r build-something/skills/build-something-ask   ~/.claude/skills/
```

Then just describe what you want built, or run `/build-something-fast` /
`/build-something-ask` in Claude Code.

## What build-something does

| | |
|---|:---:|
| Spec → plan → stories → build pipeline | ✅ |
| Clarifying interview (the `ask` variant) | ✅ |
| Runs real tests during the build | ✅ |
| **Independent adversary re-runs every check, trying to break it** | ✅ |
| **Honest `done` / `done-self` / `done-unverified` tiers** | ✅ |
| Self-contained — one skill, no extra tooling or setup | ✅ |

The first three are the well-trodden basics, done carefully. The last three — the
independent adversary, the honesty tiers, and being fully self-contained — are the
part that's genuinely different.

## Honest limitations

- **Verification costs tokens — and it's tunable, not a wall.** Because an
  independent adversary re-checks each story, a full build does roughly two
  verification passes instead of one, so token use runs higher than a
  build-once-and-hope approach. You don't have to pay the full premium: run the
  adversary only on the load-bearing stories, use a smaller/cheaper model (Haiku
  works surprisingly well) for the adversary pass, and let prompt caching absorb
  the repeated context. A verification loop also re-runs a lot of commands and
  writes a lot of narration, and two lovely community tools trim exactly that
  surrounding overhead: **[RTK](https://github.com/rtk-ai/rtk)** compresses noisy
  command output before it reaches the model (it reports 60–90% on common dev
  commands), and **[caveman](https://github.com/juliusbrussee/caveman)** trims the
  agents' own verbosity. Neither erases the core second-pass *reasoning* cost —
  and caveman's authors are refreshingly honest that real savings are smaller
  than the headline — but in a test-heavy loop the output savings are real and
  they stack. The point isn't "spend more" — it's *spend where correctness
  matters*, and skip the loop entirely on a genuine throwaway.
- **"Verified" means verified by executable checks**, not "provably bug-free."
  Pure-UX criteria and anything without a deterministic check can only reach
  `done-self` — labeled, with a nudge toward a human/CI pass.
- **The quality scores are considered judgments** by independent Claude-based
  reviewers against a fixed rubric, on single runs per case — real signal, not a
  controlled study with repeated trials or human scoring.
- **Each run starts with the smallest genuinely-working MVP** and defers
  nice-to-haves to an explicit backlog — on purpose, so v1 actually *works*
  instead of being half-built everywhere. That's a starting point, not a ceiling:
  you grow it big the same way, one verified story at a time (see *Start small —
  then grow it big*). It simply refuses to fake *big* before it has *working* —
  and then it helps you get to big, safely.

## A note from me

I built this because I wanted it — and honestly, I drew so much inspiration from
Spec Kit and Superpowers that it pushed me to make my own small contribution back.
I'm sharing it in case it helps you too. If it helps you build something that
actually works, that's enough for me. Contributions, critiques, and forks are all
warmly welcome. 💛

## License

[MIT](LICENSE) — use it, change it, sell what you build with it. Attribution
appreciated, never required.

---

<p align="center"><i>Built test-first, the same way it builds for you:<br>
no rule without a failing run that proved it was needed.</i></p>
