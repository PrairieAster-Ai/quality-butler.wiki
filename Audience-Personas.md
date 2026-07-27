# Who the dashboards are for

quality-butler's deliverables — the Code Health Dashboard, the portfolio rollup, the metric
trends — aren't written for the engineer who produced the code. They're written for the **two
people who have to act on them**: the manager who turns them into a decision, and the leader who
approves it. This page describes those two people so everyone building or presenting a deliverable
optimizes for the same audience.

Think of every dashboard as a **relay**:

> **the butler → the product/project manager → the non-technical VP/Director**

The butler produces the facts. The manager lifts them into a leadership deck. The leader reads a
single metric for about ten seconds, inside that deck, and decides. If the deliverable only makes
sense to an engineer, the relay breaks at the first hop — which is exactly the feedback we heard:
*"I like the idea, but I don't understand what it does or what the numbers are worth."*

---

## Persona 1 — "Maya," the Product/Project Manager

*The person who uses the deliverable to build a presentation.*

| | |
|---|---|
| **Role** | Owns a product line or a couple of squads. Semi-technical: can read a metric, can't compute or defend one. Reports to a VP. |
| **What she's trying to do** | (1) See and head off delivery risk. (2) Justify investment — a refactor sprint, headcount, paying down debt — to leadership. (3) Build the monthly/quarterly review deck, under time pressure. |
| **How she uses our deliverable** | She opens the dashboard and lifts pieces straight into slides. She is a *translator* — and today the tooling makes her invent the whole business narrative herself. |
| **Her pains** | Raw metrics carry no story. She's afraid to put a number in front of her VP that she can't defend if challenged ("what *is* cyclomatic complexity?"), so she often just leaves it out. She doesn't know what "normal" or "good" looks like, so she can't assert "we're in good shape." |
| **What she needs from us** | A ready-made, **defensible** narrative: a verdict she can repeat, a citable benchmark if she's pushed, a headline, and blocks that still make sense pasted alone into a slide. |

## Persona 2 — "David," the VP / Director

*The person the presentation is for.*

| | |
|---|---|
| **Role** | Non-technical leader. Allocates budget and headcount, answers to execs and the board, owns **outcomes**, not code. |
| **How he consumes it** | He sees a metric for ~10 seconds, inside Maya's slide, in a room. Traffic-light cognition. He will never open a glossary. |
| **His pains** | Doesn't know or care what a Maintainability Index is. Can't tell whether "3% duplication" is a crisis or fine. Hates surprises. Distrusts numbers with no context — and that distrust spreads to the whole initiative. |
| **What he needs** | A one-sentence verdict he can repeat to *his* boss, a direction of travel, a cost/risk implication, and a clear ask if action is needed. |

### David's four questions — the spine of every metric we show

Every number on a dashboard must answer these on its face, or it's noise to him:

1. **Is it good or bad?** → an explicit ✅ / ⚠️ / ❌ verdict and a word — never a bare number.
2. **Which way is it moving?** → a direction of travel (▲ / ▼ / ▬) versus the last reading.
3. **Do I care — does this cost or risk money?** → a plain-language "so what," tied to risk,
   delivery speed, or onboarding.
4. **Do I need to do anything?** → a clear action and its payoff.

---

## How this shapes the deliverables

These personas are why the Code Health Dashboard is encoded the way it is:

- **Lead with a verdict, not a number.** The number is supporting evidence. The headline is a
  sentence David can repeat verbatim.
- **Group metrics by business outcome** — 🛡️ *lower risk from change*, 🚀 *higher throughput*,
  🧑‍💻 *lower key-person risk* — not by metric family. David buys outcomes, not indices.
- **Attach a citable benchmark** to every metric (e.g. "Microsoft's Maintainability Index: ≥20 is
  maintainable") so Maya's number holds up when a skeptical staff engineer challenges it.
- **Show direction of travel** on everything, because "getting better / getting worse" is David's
  second reflex.
- **Keep each block screenshot-survivable** — self-labeled, so it still means something alone in a
  slide.

### On "relative quantification" — the honest yardsticks

A number means nothing without something to compare it to. We use two yardsticks, both defensible:

- **Historical trend** — the metric versus this project's own past readings ("+6 points this
  quarter"). Always available, always honest.
- **Published thresholds** — citable industry anchors (Microsoft MI ≥20, SonarSource cognitive
  complexity ≤15, duplication <2%).

We deliberately **do not** claim things like *"top 10% of repositories."* There is no such dataset
behind the tool, so any percentile would be fabricated — and it collapses the instant David's staff
engineer asks where it came from, taking the credibility of the whole initiative with it. Maya's
need to defend her numbers is precisely why we hold this line.

---

*This page is the source of truth for who quality-butler's deliverables serve. The generated
interpretation layer on the [[Code-Health-Dashboard]] (the executive summary, the
metrics-by-outcome grouping, the Improve & ROI block) is built directly from these personas.*
