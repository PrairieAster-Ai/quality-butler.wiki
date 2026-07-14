# Usage guide: the three use cases

The steward does one job — keep quality visible and maintained — but you adopt it at three
different points in a project's life. Each use case below is a **prompt you copy and paste into
Claude Code** running in your repository; Claude Code drives the steward (and your CI) to do the
rest. They're not mutually exclusive — most teams start with #1, then leave #2 and #3 running
permanently.

All three assume you've done the one-time [Installation](Installation) (the workflow is committed
and the `CLAUDE_CODE_OAUTH_TOKEN` secret is set). For what each capability does, see
[Features](Features); for what each metric means, see [Metrics](Metrics).

---

## Use case 1 — Onboard an existing codebase: find and pay down technical debt

**Goal:** take a repo from "we're not sure how bad it is" to a graded baseline, an automatic first
cleanup, and living documentation — in days, not a quarter. Paste into Claude Code:

```text
Run the quality-steward onboarding pass on this repository. Do all of this now:

1. Instrument code-health: create code-health.config.json pointing at my real source dirs (and
   docDirs / coverageWorkspaces / tsconfig if applicable), install the analysis dev-deps
   (typescript, dependency-cruiser, madge), and take a baseline CodeHealth reading.
2. Review the repo for correctness, security, and documentation gaps.
3. Auto-fix ONLY safe, behavior-preserving issues (dead code, formatting, lint, doc comments) on a
   steward/auto-fix-<date> branch and open a PR — never push to my default branch, and keep the
   non-comment diff empty with my build staying green.
4. File the non-trivial findings (logic / security) as GitHub issues, each with file:line, why it
   matters, and a proposed fix.
5. Generate the API docs and a Code Health Dashboard.

Then report: the baseline CodeHealth grade, the top churn×complexity hotspots (fix these first),
the auto-fix PR link, and the list of issues.
```

If you'd rather run the baseline in CI instead of locally, use this one:

```text
Kick off a first quality-steward baseline in CI: make sure code-health is instrumented (config +
dev-deps committed), then run `gh workflow run quality-steward.yml -f mode=steward`, watch it, and
summarize the grade, hotspots, the auto-fix PR, and the issues it filed.
```

**What you get:** a defensible starting grade, a cleanup already underway, a ranked debt-paydown
list, and living docs — without a dedicated "quality sprint."

---

## Use case 2 — Wire it into CI/CD: define and maintain a quality standard

**Goal:** make your quality bar continuous and enforced, so new work meets the standard *as it's
written* and the bar only tightens. Paste into Claude Code:

```text
Set up quality-steward as an enforced CI quality standard on this repo:

1. Keep the pull_request trigger so every PR gets a differential correctness + security review with
   inline comments and a safe auto-fix PR.
2. In .github/workflows/quality-steward.yml, set PROJECT_CONFIG's green-gate to my real
   lint/type-check/test commands, and set a quality-gate policy that fails the
   `quality-steward/gate` Check Run if the CodeHealth score drops more than 3 points, a new
   HIGH-severity security finding appears, or a new circular import is introduced.
3. Add hard, deterministic CI gate steps that fail the build:
   `node .claude/skills/code-health/scripts/check-circular-deps.mjs` (0 cycles) and
   `node .claude/skills/code-health/scripts/check-doc-coverage.mjs` (doc-coverage floor); add a
   cognitive-complexity lint gate (sonarjs/cognitive-complexity ["error", 15]) and a coverage floor.
4. Set each threshold just below today's value so it ratchets — quality can only improve.
5. Add the quality-steward/gate check to my default branch's protection rules.

Show me the workflow diff and the branch-protection change before applying, and DON'T switch the
trigger to pull_request_target (it would expose my token to untrusted fork code).
```

**What you get:** a quality standard enforced on every change, not aspirational — with the bar
visibly ratcheting upward. (On a public repo, GitHub withholds secrets from outside-fork PRs, so
the steward's review won't run there — that's expected and safe.)

---

## Use case 3 — Keep it running: long-term monitoring and up-to-date docs

**Goal:** standing maintenance — catch decay early, keep the trend honest, and keep docs and
onboarding current, with no recurring human effort. Paste into Claude Code:

```text
Set up quality-steward for long-term maintenance on this repo, and explain what will happen:

1. Confirm the weekly schedule trigger is on (Mondays 07:00 UTC) so each sweep reviews the commits
   merged since the last sweep, recomputes the CodeHealth score, and makes any regression the
   headline (the delta, not the raw number).
2. Confirm the doc-publish flow is configured so each sweep refreshes the API docs, the dashboard,
   and re-stamps the onboarding pages.
3. Confirm the steward-state branch will hold the durable trend + the last-sweep marker (restored
   before each run, persisted after) so the trend survives ephemeral runners — and tell me not to
   delete that branch.
4. Show me how dismissals work: closing a steward issue as not-planned or labeling it
   `steward:wontfix` teaches it not to re-raise that finding.
```

Then, to read your standing signal after any weekly (or on-demand) sweep:

```text
Show me the latest quality-steward sweep result: find the most recent run, and summarize the
CodeHealth delta vs the previous reading, the auto-fix PR (if any), the issues it opened, and what
docs it refreshed. Then list the open steward findings I should triage.
```

**What you get:** quality as a background condition instead of a periodic fire drill — regressions
caught the week they appear, docs that never drift, and onboarding that stays true to the code.

---

## Which triggers power which use case

| Use case | Trigger | What runs |
|---|---|---|
| 1 · Onboard | `workflow_dispatch` (`mode=steward`) | one bounded full pass: baseline + cleanup PR + issues + docs |
| 2 · CI/CD standard | `pull_request` | differential review on the diff → inline comments + safe auto-fix PR + the gate Check Run |
| 3 · Maintenance | `schedule` (weekly) | sweep since last sweep → trend delta + issues + auto-fix PR + doc refresh |

All three are configured in the single workflow file; enabling one doesn't disable another. If a
prompt above doesn't do exactly what your project needs, just tell Claude Code what to change — it
has the workflow and the wiki in front of it.
