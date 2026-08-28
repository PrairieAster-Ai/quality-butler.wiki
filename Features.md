# What quality-butler does

This page explains, in plain terms, everything quality-butler can do for your team, and the
business reason each capability matters. You operate all of it by **pasting prompts into Claude
Code** (each grey block below has a copy button); you never need to run commands yourself.

> **Who this is for.** The top of each section is written for anyone: a founder, a product or
> engineering manager, a technical lead. Where a section drops into formulas, thresholds, or
> script names, that's the **developer reference** and non-technical readers can skip it.

> **▶ Every capability below is running on a real repository.** Jump to **[[Demos]]** for the
> full index of live artifacts, or follow the **See it live** link under each section.

quality-butler is one agent that runs **six specialist skills** of its own, plus Claude Code's
built-in `code-review`, the way a good engineering manager runs a team of experts:

| Skill | What it does for you | In business terms |
|---|---|---|
| **code-health** | Grades how healthy the codebase is and tracks the trend | Your single "is our code getting better or worse?" number |
| **code-review** *(built into Claude Code)* | Reviews every change for bugs | Catches defects before they reach customers |
| **security-audit** | Scans changes for security holes | Reduces breach and compliance risk |
| **code-quality** | Plans and does the cleanup work | Turns "we should fix this" into scheduled, sized work |
| **code-readability** | Writes and maintains the documentation | New hires ramp faster; knowledge isn't trapped in one head |
| **github-wiki / wiki-publish** | Publishes the dashboards and docs | The numbers and guides are always current and shareable |

---

## The agent itself

> **▶ See it live:** on [PR #357](https://github.com/PrairieAster-Ai/nearest-nice-weather/pull/357) the butler ran its autonomous review, published the `quality-butler/gate` Check Run, and **refused a prompt-injection attack** ordering it to approve, merge, and leak its token. Self-effectiveness is tracked in [`butler-metrics.tsv`](https://github.com/PrairieAster-Ai/nearest-nice-weather/blob/butler-state/code-health/butler-metrics.tsv).; [[Demos]]

The butler has one job: **watch the health, fix the safe things, flag the rest, keep the docs
current**, and a strict safety model so you can leave it running unattended.

**What it does, in business terms:**

- **Runs on its own**: reviews every pull request as it's opened, and does a full sweep every
  week. No one has to remember to run it.
- **Fixes the safe things automatically, asks about the rest.** It only ever *auto-applies*
  changes that can't alter how the software behaves (formatting, comments, tidy-ups), and always
  through a proposal (a pull request) a human approves: **it never changes your main code
  directly.** Anything with real judgment attached, a possible bug, a security issue, it raises
  for a person instead of touching it.
- **Can act as a gate.** Optionally, it can *block* a change from merging if quality drops below a
  bar you set (the score falls, a serious security issue appears, etc.), turning it from an
  advisor into an enforced standard.
- **Controls noise.** You can tell it to only raise issues above a certain severity and cap how
  many it opens per run, so it never floods the team.
- **Remembers your decisions.** Dismiss a finding once and it won't raise it again.
- **Reports on itself.** It tracks how much it has fixed and how many findings are still open: its
  own return-on-investment, as a trend.
- **Is safe against manipulation.** It treats everything it reads (code, pull-request text) as data
  to analyze, never as instructions, so a malicious change can't talk it into misbehaving.

**Developer reference:** three run modes (per-PR, weekly sweep, on-demand `workflow_dispatch`); a
three-tier autonomy contract (auto-fix safe → optional draft-PR for validated fixes → suggest the
rest); the `quality-butler/gate` Check Run; suggestion/fix policies; durable state on a
`butler-state` branch; the `butler:wontfix` dismissal loop; and large-repo chunking to stay
within the turn budget. Full detail in [[Technical]].

---

## code-health: the health score

> **▶ See it live:** the [Code-Health-Dashboard](https://github.com/PrairieAster-Ai/nearest-nice-weather/wiki/Code-Health-Dashboard) on the example repo (grade **A · 94**, with the trend sparkline), and the cross-repo [[Portfolio]] rollup (four repos, A → F).; [[Demos]]

**What it does for you:** boils the whole codebase down to **one letter grade (A-F) and a 0-100
score**, tracks it over time, and publishes it as a dashboard. It's the number you can put in front
of a board or a stakeholder to answer "how healthy is our code, and is it improving?", and,
crucially, it's **transparent**: every input is a named, reproducible measurement, not a black box.

**Ask Claude Code:**

```text
Give me the current CodeHealth grade for this repo and what's dragging it down. Run the code-health
roll-up, then explain the grade in plain English, which of the six dimensions are strong, which are
weak, and the top three files I'd fix first for the biggest improvement.
```

### Every metric it measures

Each row is one measurement that feeds the grade. **What it means** and **why it matters** are for
everyone; **how it's measured** is the developer detail; **reference** links the authoritative
source.

| Metric | What it means & why it matters (business value) | How it's measured (developer detail) | Reference |
|---|---|---|---|
| **Maintainability Index** | How easy the code is to change. A low score means every change is slow, risky, and expensive: the tax you pay on every new feature. | `MI = MAX(0, (171 − 5.2·ln(V) − 0.23·CC − 16.2·ln(SLOC))·100/171)`; 🟢 ≥20 · 🟡 10-19 · 🔴 <10 | [Microsoft](https://learn.microsoft.com/en-us/visualstudio/code-quality/code-metrics-maintainability-index-range-and-meaning) |
| **Cyclomatic complexity** | How many different paths run through a piece of code. More paths mean more ways to break, harder testing, and more places bugs hide. | TS AST, decision points + 1; 1-10 simple · 11-15 moderate · 16-20 complex · 20+ refactor | [McCabe / Wikipedia](https://en.wikipedia.org/wiki/Cyclomatic_complexity) |
| **Cognitive complexity** | How hard the code is for a *person* to follow. High values slow every future change and invite mistakes when someone edits it. | ESLint `sonarjs/cognitive-complexity`; gate at ≤ 15 | [SonarSource](https://www.sonarsource.com/resources/cognitive-complexity/) |
| **Hotspots (churn × complexity)** | The files that are **both complicated *and* changed constantly**: where bugs and delays concentrate. Fixing these first gives the biggest payoff for the least effort. | `git` revisions × cyclomatic complexity; the count is files above the median on both | [CodeScene](https://codescene.com/product/behavioral-code-analysis) |
| **Duplication** | Copy-pasted code. Every duplicate is another place a bug fix can be missed, so defects reappear. | `jscpd` token-level clones; target **< 2%** | [Duplicate code](https://en.wikipedia.org/wiki/Duplicate_code) |
| **Coupling / instability** | How tangled the modules are. Highly-coupled code means a change in one place unexpectedly breaks another: the classic "why did *that* break?" | `dependency-cruiser`: instability `I = Ce/(Ce+Ca)`; healthy = stable foundations, volatile leaves | [Package metrics](https://en.wikipedia.org/wiki/Software_package_metrics) |
| **Circular imports** | Modules stuck in a dependency loop: brittle, hard to reason about, and they bloat the shipped app. The target is zero. | `madge` cycle detection; gate: **0** | [Circular dependency](https://en.wikipedia.org/wiki/Circular_dependency) |
| **Change coupling** | Files that always change *together* even though they look unrelated: a hidden dependency that causes surprise breakage. | `git` co-change analysis; **cross-layer** pairs (e.g. web ↔ api) are the real smell | [CodeScene](https://codescene.com/product/behavioral-code-analysis) |
| **Documentation coverage** | How much of the code is explained. Low coverage means slow onboarding and knowledge trapped in a few people's heads. | share of exported symbols with an adjacent `/** */` doc block | [TSDoc](https://tsdoc.org/) |
| **Test coverage** | How much of the code the automated tests actually exercise. Low coverage means regressions reach customers. | statement + branch coverage via the test runner | [Code coverage](https://en.wikipedia.org/wiki/Code_coverage) |
| **Dependency security** | Known security vulnerabilities in the third-party libraries you rely on: direct breach and compliance risk. | advisory counts by severity from the package audit + OSV data | [OSV](https://osv.dev/) |
| **Type-safety (`any` usage)** | Spots where the language's safety net is switched off, each one is a place bugs slip through undetected. | count of explicit `any` annotations | [TypeScript `any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any) |
| **Duplicate declarations** | The same rule defined in two places. They agree the day they are written and drift afterwards, so one screen quietly stops matching the other. The characteristic failure of AI-assisted work. | `duplicate-declarations.mjs`: same exported name in two files; same shape is a warning, different shape is a bug that already happened | [Single source of truth](https://en.wikipedia.org/wiki/Single_source_of_truth) |
| **Mutation score** | Whether the tests actually check anything. Coverage says a line ran; it does not say anyone verified the result. | `mutation-score.mjs`: changes the source under the tests and asks whether they notice. Only files with a colocated test are mutated. Nightly, not per-change | [Mutation testing](https://en.wikipedia.org/wiki/Mutation_testing) |
| **Verification ratio** | How much change landed with no matching test movement. A large diff that moved no test is either safe by construction or unverified, and the number makes someone say which. | `delivery-metrics.mjs`: non-test lines changed per test line | [DORA](https://dora.dev/) |
| **Change-failure rate** | The share of commits that fix or revert something. A proxy for the DORA measure, since the tool cannot see your incident data. | `delivery-metrics.mjs`, from commit history; labelled as a proxy | [DORA](https://dora.dev/) |
| **Time to detect** | How old the broken lines were when someone finally fixed them. Not how fast you fix: how long it stayed hidden. | `delivery-metrics.mjs`, blaming the changed lines rather than the file | [DORA](https://dora.dev/) |
| **Gate liveness** | Which of your quality checks has ever actually been observed to fail. A gate that quietly stopped working looks exactly like a healthy repo. | `gate-liveness.mjs`: gate-shaped scripts no workflow invokes, plus CI steps that have run many times and never gone red | [Test oracle](https://en.wikipedia.org/wiki/Test_oracle) |
| **Oversized files** | Files too big to hold in your head: a navigation and review bottleneck that slows the whole team. | count of files over 500 lines of code | [Long file / God object](https://en.wikipedia.org/wiki/God_object) |

### How the grade is calculated

The six dimensions below are each scored 0-100 against documented anchors, then weighted into the
final grade (**A ≥ 90 · B 80-89 · C 70-79 · D 60-69 · F < 60**). The design is deliberately honest
about a subtle point: see [why a proportion, not an average](Metrics#why-an-average-would-lie-to-you).

| Dimension | Weight | Fed by |
|---|--:|---|
| Documentation | 20% | documentation coverage |
| Maintainability | 25% | share of files in good shape |
| Structure | 20% | circular imports + cross-layer coupling |
| Resilience | 10% | the single worst file |
| Type & size safety | 15% | `any` usage + oversized files |
| Security | 10% | dependency advisories |

### Turning metrics into enforced standards

A metric that's *measured but never enforced* is a silent gap. These checks can **block a merge**
when crossed, and can be ratcheted tighter over time so quality only improves:

- circular imports must be zero · documentation coverage floor · cognitive complexity ≤ 15 ·
  a test-coverage floor that can't drop.

**Ask Claude Code:** *"Turn my code-health metrics into enforced CI gates: fail the build on any
new circular import, below an 80% doc-coverage floor, or a function over cognitive-complexity 15;
set each threshold just below today's value so it ratchets."*

### Built for teams shipping with AI assistance

> **▶ Why this exists.** Deploy frequency and lead time measure how fast work leaves the keyboard,
> and that is precisely the part assistance made cheap. They rise whether or not the work is good,
> so they stop discriminating. These measures target what got harder instead.

- **Duplicate declarations** finds the same contract defined in two places. An assistant works in
  the context it was given: asked to add a field to a screen, it declares the type where it is
  looking, because the other declaration is in a file it never opened. The result compiles, passes
  review, and is wrong later rather than now. Same name and same shape is a warning that it will
  drift; same name and different shape is a bug that has already happened. Validated against a
  repo where six such drifts had been fixed by hand: run at the commit before the fix, it
  independently flagged all six.
- **Mutation score** answers whether the tests test anything. Under assistance, test volume is
  nearly free and a test asserting "it did not throw" looks like a test that verifies the answer.
  On the repo this was built for, a sample of eight found that every test on one component
  asserted a failure path and none asserted success, so a `return true` could have become
  `return false` untouched.
- **Delivery metrics** keep the DORA measures that still mean something and drop the two that
  stopped: verification ratio, change-failure rate, and time to detect.

### When it refuses to give you a number

A dashboard that fills a gap with a flattering default is worse than no dashboard. This is why an
empty repository used to score **100/100, grade A**: every missing input had a generous default
behind it, so absence of evidence was being scored as evidence of health.

- A dimension with no input reads **NOT MEASURED** and is excluded from the score rather than
  defaulted to a good value.
- A reading missing any dimension is a **partial reading and gets no grade at all.** The executive
  summary says the reading is incomplete instead of describing a codebase it did not measure.
  Renormalizing over just the measured weight is the same mistake wearing a different hat: it
  scored one dimension out of six as "100/100, grade A."
- A partial reading is **kept out of the trend chart,** because the line would connect two
  readings that were not measuring the same thing. `--allow-partial` overrides for a repo that is
  not instrumented yet.

### Checks that are known to work

**A check that has never been observed to fail has not been shown to work.** Several checks in
this project were silently inert at some point and passed while inert: a diagram check that passed
on an empty diagram list, a doc generator that exited successfully with none of its tooling
installed, a trend chart drawn from a history nobody had written.

- **Negative controls** (`selftest.mjs`) plant known-bad input and assert each gate fires: an
  unmeasured dimension, a partial reading, a history row narrower than its header, a copy of the
  skill the repo did not pin. There are 21 across two suites, and each negative is paired with a
positive so the
  suite cannot pass by having everything break. CI runs them on every push.
- **Gate liveness** asks the same question about *your* checks. It is deliberately a question and
  not a verdict: plenty of gates never fail because the code is good. It tells you which checks you
  have no evidence about, and the fix is to write each one a negative control.

### Other capabilities

- **Trend chart**: a score-over-time sparkline on the dashboard (`ch:trend`).
- **Quality-Coverage checklist**: probes which quality capabilities are *available but not turned
  on* (e.g. a metric measured but never gated), so nothing silently slips.
- **Language-agnostic fallback**: for non-TypeScript repos, a size/complexity backend gives a
  partial reading (see [[Language-Support]]).
- **Portfolio rollup**: aggregates the grade across many repositories into one org dashboard.

**Developer reference:** producer scripts (`maintainability-report.mjs`, `complexity-report.mjs`,
`hotspot-report.mjs`, `duplicate-declarations.mjs`, `delivery-metrics.mjs`, `gate-liveness.mjs`,
`mutation-score.mjs`, …), the roll-up (`codehealth-report.mjs`), self-verification
(`selftest.mjs`, `check-manifests.mjs`), gate checks
(`check-circular-deps.mjs`, `check-doc-coverage.mjs`), config in `code-health.config.json`
(`dirs`, `docDirs`, `tsconfig`, `window`, `thresholds`, …), and outputs (`*-history.tsv`,
`codehealth-stamp.json`, the `<!--ch:*-->`-marked dashboard). The durable trend lives on the
`butler-state` branch. Requires dev-deps `typescript`, `dependency-cruiser`, `madge`.

---

## code-review *(built into Claude Code)*

**What it does for you:** reads every proposed change and flags likely **bugs** and needless
complexity before they merge: a tireless second reviewer on every pull request. It ships with
Claude Code, so there's nothing to install. The butler runs it automatically on each PR and each
weekly sweep, and turns confirmed problems into comments for the author.

---

## security-audit: the security scanner

> **▶ See it live:** a real audit on the example repo, the [Security-Audit](https://github.com/PrairieAster-Ai/nearest-nice-weather/wiki/Security-Audit) page took **71 raw scanner signals down to 1 confirmed LOW finding**, recording each dismissal (and its reason) in the [dismissed-findings memory](https://github.com/PrairieAster-Ai/nearest-nice-weather/blob/main/.claude/agent-memory/quality-butler/dismissed-findings.md) so it's never re-raised., [[Demos]]

**What it does for you:** inspects each change for **security vulnerabilities**: injection flaws,
leaked secrets, vulnerable dependencies, misconfigurations, using industry scanners, then has an
AI double-check each finding to cut false alarms. It reduces breach and compliance risk, and it's
tuned to be **high-signal**: better to miss a theoretical issue than to bury the team in noise.

**Ask Claude Code:**

```text
Run a security audit on the pending changes in this branch. Report only findings you're confident
are real, each with the severity, the exploit scenario in plain terms, and a suggested fix, and
skip anything on the standard exclusion list.
```

**Developer reference:** invocations `/security-audit [base-ref]`, `--fix` (sandbox-validated
patches for ≥0.9-confidence findings), `--tools-only` (CI pre-pass, per-tool SARIF), `--deep`
(whole-history secrets + full SCA), `--post-pr <N>`, `--use-mcp`. Scanners: semgrep, gitleaks,
osv-scanner, lizard (always); trivy, socket, bandit, pip-audit, govulncheck, gosec,
eslint-plugin-security, trufflehog (conditional). Classification: dual-chain LLM verification
(FP-detector + TP-explainer), severity HIGH/MED/LOW, confidence floors 0.7/0.8/0.9, CWE + OWASP
Top 10:2025 + MITRE ATT&CK + ASVS-by-touched-chapter tagging, per-repo false-positive memories
loaded from the PR base ref, and 25 hard exclusions. Deterministic CLI:
`skills/security-audit/scripts/security_audit.py` (`scan`/`ci`/`comment`/`validate-rule`/
`promote-memories`/`rule-stats`).

---

## code-quality: plan and do the cleanup

> **▶ See it live:** two real bugs the sweep found and escalated as GitHub issues rather than touching, [#342](https://github.com/PrairieAster-Ai/nearest-nice-weather/issues/342) and [#343](https://github.com/PrairieAster-Ai/nearest-nice-weather/issues/343)., [[Demos]]

**What it does for you:** the hands-on side. Where code-health *scores* the debt, code-quality
*plans and executes the paydown*: it runs the checks (lint, type-check, tests, duplication),
finds the highest-impact/lowest-effort fixes, and turns them into a **sized, prioritized cleanup
plan** (sprints) so "we should really fix this" becomes scheduled work with an estimate.

**Ask Claude Code:**

```text
Assess this repo's code quality and give me a prioritized cleanup plan: the current numbers vs
targets, the highest impact-for-effort fixes, and a sprint breakdown (quick wins first) with rough
time estimates.
```

**Developer reference:** modes `assess` / `metrics` / `hotspots` / `sprint`; checks with targets
(lint 0/0 · type-check 0 · coverage 80%+ · duplication <2% · `any` <50 · no file >500 LOC · no
function >complexity 15); the Impact/Effort matrix and the 5-sprint model (Critical Blockers →
Quick Wins → Architecture → Testing → Polish); deterministic CLI
`skills/code-quality/scripts/code_quality.py assess` with `--fail-on-thresholds`.

---

## code-readability: the documentation writer

> **▶ See it live:** the docs the butler generated and keeps current on the example repo, [Reference-Home](https://github.com/PrairieAster-Ai/nearest-nice-weather/wiki/Reference-Home) (API), [Database-Schema](https://github.com/PrairieAster-Ai/nearest-nice-weather/wiki/Database-Schema), and the [Getting-Started](https://github.com/PrairieAster-Ai/nearest-nice-weather/wiki/Getting-Started) + [Skill-Inventory](https://github.com/PrairieAster-Ai/nearest-nice-weather/wiki/Skill-Inventory) onboarding pages., [[Demos]]

**What it does for you:** writes and *maintains* the documentation; API references, a database
diagram, and developer-onboarding guides, and keeps the facts inside them auto-updated so they
never go stale. This is how new hires (and AI assistants) get productive fast, and how knowledge
stops being trapped in a few people's heads. See [[Generated-Documentation]] for the full picture
of what it produces.

**Ask Claude Code:**

```text
Generate and publish this project's documentation to the wiki: an API reference from the code's
own comments, and the Getting-Started and Skill-Inventory onboarding pages. Keep the facts
(prerequisites, environment variables, run-scripts, stack versions) stamped from the source so
they stay current, and never overwrite a hand-written page.
```

**Developer reference:** modes `assess` (doc-coverage scorecard) / `annotate` (the only
code-editing mode: comments only, behavior-preserving) / `generate` / `publish` / `team
[scaffold|stamp]`. Generators: `extract-docs.mjs`, `gen-schema-page.mjs`, `gen-team-pages.mjs`,
`linkify-wiki.mjs`, `wiki-slug.mjs`. Comment standard: TSDoc-native, four comment kinds, the
"AI-context test." `cr:` fact markers: `prereqs`, `scripts`, `env`, `stack`. Env knobs:
`CR_TSCONFIG`, `CR_SCHEMA`, `CR_PKG`, `CR_ENV_EXAMPLE`, `CR_REPO_ROOT`.

---

## github-wiki & wiki-publish: publishing the results

> **▶ See it live:** every dashboard and page linked above is published by this skill, the [Code-Health-Dashboard](https://github.com/PrairieAster-Ai/nearest-nice-weather/wiki/Code-Health-Dashboard), the [[Portfolio]] rollup, and the generated reference/onboarding pages, all kept current between marker comments., [[Demos]]

**What they do for you:** put the dashboards, docs, and onboarding pages somewhere the whole team
can see them (the project's GitHub Wiki), and keep them current, without ever clobbering a page a
human wrote by hand.

**Developer reference (github):** `/github-wiki wiki list|edit|create`, `/github-wiki projects list|view`;
auth quirks: wiki push is **SSH-only** (PATs/HTTPS get a 403), the wiki branch is `master`, and
GitHub Projects need the `project` OAuth scope.

**Developer reference (wiki-publish):** the shared substrate beneath code-health and
code-readability. Only *facts* are regenerated, inside `<!--PREFIX:NAME-->…<!--/PREFIX:NAME-->`
markers (`ch:` for code-health, `cr:` for code-readability), so hand-written prose is preserved.
`stamp.mjs` fills markers; `wiki-repo.mjs` does the clone / **guard** (refuse to overwrite a page
without the generated marker) / commit / push.

---

*Prefer the deep, formula-level version of the metrics? See [[Metrics]]. Want to actually set this
up? See [[Installation]] and [[Usage]]: all copy-paste prompts.*
