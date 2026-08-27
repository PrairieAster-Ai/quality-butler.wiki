# What good software metrics are

The strategy behind the CodeHealth score: *which* code metrics are worth tracking, and why the
grade is built the way it is. Written for anyone who has to make or defend an engineering-quality
decision — you don't need to read code to use this page.

> **How to read this.** The prose is for everyone. The few **formulas** are clearly marked
> *developer detail* and can be skipped. For every metric's business value in one table, see
> [[Features]]; for the exact math, see [the methodology reference](https://github.com/PrairieAster-Ai/quality-butler/blob/main/skills/code-health/references/methodology.md).

## The real problem with code metrics

Every engineering org has a graveyard of dashboards — the quality report set up with enthusiasm in
Q1 and never opened again, the coverage gate quietly bumped down, the complexity number that
scrolls past in a log nobody reads. The metrics were rarely *wrong*. They just weren't **used** —
and a metric nobody acts on is indistinguishable from no metric at all.

So the question isn't "can we measure the code?" (we can, easily). It's "**which numbers actually
change a decision** — and how do we keep them in front of the people making those decisions?" Five
properties separate a metric that earns its place from one that decorates a dashboard.

## Five properties of a metric worth tracking

**1. It maps to a business outcome — not a vanity of the code.**
"Cyclomatic complexity = 14" moves no one. "This file changes every week and is complex enough that
every change is a coin-flip" is a *risk* statement someone acts on. Good metrics sit under the
outcome they drive — **lower risk from change**, **faster delivery**, **lower key-person risk** —
each with a plain answer to *why it's worth money*.

**2. It's honest about a lopsided distribution.**
Most files in a codebase are simple; a few are monsters. So the *average* of almost any per-file
measurement is dominated by the boring majority and **hides the handful of files that actually
cause the pain**. A trustworthy score reports the *shape* — what share of the code is healthy, and
how bad the worst file is — never a single average that describes neither.
(See [Why an average would lie to you](#why-an-average-would-lie-to-you).)

**3. It's a trend, not a snapshot.**
One reading tells you where you are; it can't tell you if you're improving or sliding. The butler
takes a reading every week, so the headline is always the **change** — "maintainability down 4
points, duplication creeping up" — which is what actually prompts action. A number captured once
and left to rot goes stale, and a stale number is worse than none.

**4. It's actionable — it comes with an owner, a fix, and a payoff.**
A metric you can't act on is trivia. Every view the butler publishes ends with an **"Improve &
ROI"** line: the weakest area, the specific fix, and what you get for it. *"Refactor the map
screen's effects into hooks"* beats *"complexity is high."*

**5. It can be enforced, not just watched.**
The strongest metric is one you can turn into a **gate** and ratchet tighter over time — no new
circular dependencies, a test-coverage floor that can't drop. A number that's *measured* but never
*enforced* is a silent gap: you own the smoke detector, you just never wired it up. (The butler's
quality-coverage checklist exists precisely to catch capabilities you have but never turned on.)

Notice that four of those five are about **use**, not measurement. That's the whole game.

## One honest number: the CodeHealth grade

The butler rolls everything into a single **A–F letter grade and a 0–100 score** — the number you
can put in front of a stakeholder to answer *"is our code health improving?"* Two things make it
trustworthy:

- **It's transparent.** Every input is a named, reproducible measurement — not a vendor black box.
  You can always ask *"why is it a B?"* and get a real answer.
- **It's weighted toward what matters,** across six dimensions — how well-documented, how
  maintainable, how well-structured, how bad the worst file is, how type-safe, and how secure the
  dependencies are.

| Dimension | Weight | In plain terms |
|---|--:|---|
| Maintainability | 25% | what share of the code is in good shape |
| Documentation | 20% | how much is explained (onboarding speed) |
| Structure | 20% | how tangled the modules are |
| Type & size safety | 15% | where the safety net is off / files too big |
| Resilience | 10% | how bad the single worst file is |
| Security | 10% | known vulnerabilities in dependencies |

Grade bands: **A ≥ 90 · B 80–89 · C 70–79 · D 60–69 · F < 60.** Each dimension's business meaning
and the metric behind it is in the [Features metric table](Features#every-metric-it-measures).

### A sixth property: it admits what it did not measure

The five properties above are about making a metric *useful*. This one is about making the score
*trustworthy*, and it was learned the hard way.

Every dimension used to fall back to a hardcoded default when its input was missing, and every
default was a good value: no security history meant zero advisories, no coupling history meant
zero coupled pairs, a documentation probe that failed to match meant 100% documented. A repository
with no source files and no measurement history at all scored Maintainability 100 and Security
100. It only avoided an A because two dimensions divided by zero. **Absence of evidence was being
scored as evidence of health.**

The rule now:

- A dimension with no input reads **NOT MEASURED** and is excluded from the score.
- A reading missing any dimension is a **partial reading and gets no grade.** Renormalizing over
  the measured weight is the same mistake in a new place: it turned one measured dimension out of
  six into a confident "100/100, grade A" for an empty repository. The summary now says the
  reading is incomplete.
- A partial reading is **refused entry to the trend,** because the chart would draw a line between
  it and a complete reading as though they were comparable.

A score that can say "I don't know" is worth more than one that always produces a number, because
only the first one can be believed when it does produce one.

> **Developer detail.** Each dimension is normalized against documented anchors —
> `norm(v, good, bad) = clamp((v − bad)/(good − bad) · 100)` — then weighted and summed. The exact
> anchors and formulas are in the [methodology reference](https://github.com/PrairieAster-Ai/quality-butler/blob/main/skills/code-health/references/methodology.md).

### Why an average would lie to you

A subtle but important design choice: the grade **never uses a plain average** of a per-file
metric, because an average of a lopsided distribution actively misleads.

Picture 100 files: 97 are pristine and 3 are disasters. The *average* health looks fine — the 97
drag it up — so the dashboard says "green" while the three files that cause every incident sit
invisible. Flip it and it's just as bad: a few enormous files can tank an average even when the
codebase is mostly healthy. **Either way, the one number a leader glances at points the wrong way.**

So the grade keeps two honest signals apart: **Maintainability** = *what share of the code is
healthy* (the body of the distribution), and **Resilience** = *how bad is the single worst file*
(the tail). One average can't capture both — this is well documented for the Maintainability Index
specifically ([van Deursen](https://avandeursen.com/2014/08/29/think-twice-before-using-the-maintainability-index/) ·
[arXiv:2307.12082](https://arxiv.org/abs/2307.12082)) — and it's the same reason CodeScene's
CodeHealth aggregates a *proportion of healthy code* plus a separate *worst-module* signal.

## From number to action

The point of all this isn't the grade — it's what happens next. Because the butler *runs* the
metrics (rather than just reporting them), the five properties become real: it makes the trend the
headline, ranks the highest-payoff fixes (the **hotspots** — files that are both complex *and*
changed constantly), does the safe cleanups itself, and can enforce the bar as a merge gate. The
metric that changes a decision is the one still being acted on next quarter.

See it on a live project: the [[Example-nearestniceweather|nearestniceweather case study]] (a
steady CodeHealth **A · 94/100**, with the real hotspots and the improvements the butler made).

## Sources

The grade is built on established, published measures — not invented ones:

- [Microsoft — Maintainability Index](https://learn.microsoft.com/en-us/visualstudio/code-quality/code-metrics-maintainability-index-range-and-meaning)
- [SonarSource — Cognitive Complexity](https://www.sonarsource.com/resources/cognitive-complexity/)
- [CodeScene — behavioral code analysis](https://codescene.com/product/behavioral-code-analysis)
- [Software package metrics — coupling & instability](https://en.wikipedia.org/wiki/Software_package_metrics)
- [van Deursen — Think twice before using the Maintainability Index](https://avandeursen.com/2014/08/29/think-twice-before-using-the-maintainability-index/)

For the exact formulas, thresholds, and dashboard layout, see the
[methodology reference](https://github.com/PrairieAster-Ai/quality-butler/blob/main/skills/code-health/references/methodology.md).
