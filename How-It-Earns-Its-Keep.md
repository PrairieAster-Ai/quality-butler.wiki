# How quality-butler earns its keep

*Written for the person who approves the budget, not the person who reads the code. No
engineering background assumed. If you only read one page, read this one.*

> **Who this is for.** The VP or director who sees a metric for ten seconds inside someone else's
> slide, and the manager who has to build that slide and defend it. See [[Audience-Personas]] for
> how every deliverable is shaped around those two readers.

---

## In one paragraph

quality-butler is an autonomous reviewer that watches a codebase the way an auditor watches a set
of books. It runs on every proposed change and again every week. It grades the health of the code
as a single 0-100 score with a letter grade, fixes the safe mechanical problems itself by opening
a pull request, escalates anything that needs judgement to a person with the evidence attached,
and republishes the dashboards and documentation so they never go stale. Nobody has to remember
to run it, and it never pushes to your main branch.

## Which of these is your situation?

Six reasons teams turn this on. Find yours, then read the linked detail.

| If you are saying this | What the butler gives you |
|---|---|
| *"We ship much faster with AI now, and I cannot tell whether quality is holding."* | The measures that still discriminate once speed gets cheap: whether the tests verify anything, whether the same rule is now defined in two drifting places, and whether large changes landed with no matching verification. See [what got harder](#2-it-catches-the-specific-way-ai-assisted-teams-break-things). |
| *"I need to justify a clean-up sprint to my boss and I have no evidence."* | A single 0-100 score with a direction of travel, the specific files costing the most, and a named fix with its payoff. Defensible because every threshold cites a published source. |
| *"We inherited a codebase and nobody knows what shape it is in."* | A first reading in one run, with an explicit NOT MEASURED on anything it could not assess rather than a flattering guess. |
| *"A customer or auditor asked how we assure code quality."* | Control evidence that regenerates itself: a dated score history, which checks are enforced versus merely measured, and a documented method rather than a vendor black box. |
| *"Our checks are all green but problems keep reaching production."* | Gate liveness, which finds the checks that have gone quiet: scripts no workflow runs, and steps that have executed many times and never once failed. |
| *"Onboarding a new engineer takes too long."* | Documentation that is generated from the code and republished on every change, so it cannot drift into being wrong. |

Every one of these is answered by the same weekly run. You do not choose a mode.

## What you are actually buying

### 1. It finds the work that is about to get expensive

Most codebases are mostly fine. The cost concentrates in a handful of files that are both
complicated *and* changed constantly, and those files are where incidents and delays come from.
The butler ranks them and tells you which one to fix first and what you get for fixing it. That
turns "we should really clean that up someday" into a sized piece of work with a payoff attached.

### 2. It catches the specific way AI-assisted teams break things

This is the newest part and the least obvious.

When a team writes code with AI assistance, it ships more code, faster. The measures that used to
tell you a team was healthy, deploy frequency and lead time, now largely measure how fast work
leaves the keyboard, and that is exactly the part that got cheap. They go up whether or not the
work is any good, so they stop telling you anything.

So the butler measures what got *harder* instead:

| The new risk | The question it answers |
|---|---|
| Tests that run but check nothing | Your coverage number says the code was executed. Did anyone verify the answer was right? |
| The same rule written down twice | Two parts of the system now define the same thing separately. They agreed on the day they were written and have been drifting apart since. |
| Change with no matching verification | A large change landed and no test moved. That is either safe by construction or unverified, and someone should say which. |
| How long a bug survived before anyone noticed | Not how fast you fixed it: how old the broken lines were when you finally did. |

The second row is worth dwelling on, because it is the failure mode most specific to assisted
work. An assistant works in the context it was handed. Asked to add a field to a screen, it
defines the rule where it is looking, because the other definition lives in a file it never
opened. The result compiles, passes review, and is wrong *later* rather than now. That is a very
expensive shape of bug, and it is invisible to ordinary code review.

### 3. It tells you when it does not know

Most dashboards fill a gap with a flattering default. This one refuses.

If the butler could not measure something, that dimension reads **NOT MEASURED** and is left out
of the score rather than quietly counted as perfect. If any dimension is missing, the reading gets
**no letter grade at all**, and the summary says the reading is incomplete instead of describing a
codebase it did not actually look at. Incomplete readings are also kept out of the trend chart, so
the line you show your leadership never connects two things that were not measuring the same
thing.

This came from a real failure: an empty repository once scored **100/100, grade A** because every
missing input had a generous default behind it. Missing data had been silently converted into good
news.

---

## How you know the numbers are honest

The fair question about any tool that grades your team is *who checks the checker?* There are
three answers, and all of them are verifiable without taking anyone's word for it.

**It refuses to guess.** Described above. A gap reads as a gap.

**Its own checks are tested by deliberately breaking them.** The butler ships 21 negative
controls: tests that plant a known problem and confirm the relevant check actually goes red.
Every negative is paired with a positive, so the suite cannot pass by having everything broken at
once. This exists because several checks in this very project were once silently inert. They
reported success while measuring nothing, and nobody could have told you which. The governing
principle: **a check that has never been observed to fail has not been shown to work.**

**It does not invent benchmarks.** Every threshold cites a published source you can look up
(Microsoft, SonarSource, CodeScene). You will never see a claim like "top 10% of repositories,"
because no such dataset sits behind the tool and a fabricated percentile collapses the moment a
skeptical engineer asks where it came from, taking the credibility of the whole initiative with
it. The two yardsticks used instead are the project's own history and citable public thresholds.

There is a fourth answer that costs nothing to check: **the entire tool is public.** The source,
the scoring maths, and the dashboards it produced on real projects are all readable at
[github.com/PrairieAster-Ai/quality-butler](https://github.com/PrairieAster-Ai/quality-butler).

---

## What it costs

There is no per-seat licence and no vendor contract. The tool is open source and runs inside CI
you already pay for. The running costs are your existing CI minutes plus model API usage on each
run, and the expensive checks are deliberately kept out of the routine sweep and left for a
nightly, so the per-change cost stays small.

The setup cost is a prompt pasted into Claude Code rather than an integration project. See
[[Installation]].

---

## What it will not do

Being straight about the edges is what makes the rest credible.

- **It does not replace human code review.** It handles the mechanical layer and surfaces evidence
  so reviewers spend their attention on judgement.
- **It never merges on its own,** and never pushes to your default branch. Safe fixes arrive as a
  pull request a person approves.
- **Depth varies by language.** TypeScript and React are the deepest; other stacks get a partial
  reading from a size and complexity backend. See [[Language-Support]].
- **It cannot see your incidents.** Change-failure rate is inferred from what your commit history
  shows, which is a proxy and is labelled as one.
- **A quiet check is a question, not a verdict.** When it reports that a gate has never been
  observed to fail, that may simply mean the code is good. It is telling you where you have no
  evidence, not accusing you of anything.

---

## The one-slide version

Paste this into a deck as is.

| Question | Answer |
|---|---|
| **What is it?** | An autonomous reviewer that grades code health, fixes the safe problems itself, and escalates the rest with evidence. Runs on every change and weekly. |
| **Why now?** | AI assistance made shipping fast and made the old speed metrics meaningless. This measures what got harder: whether the tests verify anything, and whether the same rule is now defined in two drifting places. |
| **What does it prevent?** | Expensive rework concentrated in a few hot files, defects that surface months later, documentation nobody trusts, and quality gates that silently stopped working. |
| **How do we know it is honest?** | It reports NOT MEASURED instead of guessing, withholds a grade on an incomplete reading, tests its own checks by breaking them on purpose (21 negative controls), and cites published thresholds rather than inventing benchmarks. |
| **What does it cost?** | No licence. Open source, runs in existing CI, plus model API usage per run. |
| **What is the ask?** | Let it run in report-only mode for a sprint, then decide whether to turn on the merge gate. |

---

**Next:** [[Features]] for what each capability does, with the developer detail alongside ·
[[Code-Health-Dashboard]] for the tool measured on its own code · [[Portfolio]] for the same score
rolled up across several repositories · [[Example-nearestniceweather]] for it running unattended
on a real project.
