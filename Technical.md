# Technical documentation

How the quality-butler is built and how it behaves. For setup, see [Installation](Installation);
for the business case, see the [README](https://github.com/PrairieAster-Ai/quality-butler/blob/main/README.md).

> **Audience: developers.** This page is the how-it-works internals. If you want the plain-language
> version of *what* the butler does for your team, read [[Features]]; to set it up and run it, see
> [[Installation]] and [[Usage]]: those are written for everyone.

## What it is: an orchestration agent, not a skill

A *skill* is one instruction set that does one thing. The quality-butler is an **agent**: it's
given a goal (`monitor → suggest → document`) and a toolbox, and it decides what to do with what
it finds. It composes existing skills rather than re-implementing them, and it never blocks on a
question (`AskUserQuestion` is disallowed), when unsure, it takes the conservative option and
notes it in its report.

The full behavioral contract lives in [`agents/quality-butler.md`](https://github.com/PrairieAster-Ai/quality-butler/blob/main/agents/quality-butler.md),
which is the canonical definition the workflow loads at runtime.

## The composed skills

**Six skills ship in this repo** and are installed at runtime: `code-health`, `code-quality`,
`code-readability`, `github-wiki`, `security-audit` and `wiki-publish`. The butler also drives
Claude Code's built-in `code-review`, which is not bundled here. This is a
**one-dashboard, several-producers** model, each skill owns one dimension:

| Skill | Owns | Feeds the roll-up |
|---|---|---|
| **code-health** | Structural metrics (Maintainability Index, cyclomatic/cognitive complexity, churn×complexity hotspots, coupling/instability, change-coupling, duplication, circular imports) + the **CodeHealth roll-up** + the dashboard render/stamp/trend | Maintainability, Structure, Resilience, Type & size |
| **code-review** *(built in)* | Correctness / bug review on a diff | non-trivial suggestions |
| **security-audit** | SAST · secrets · SCA on a diff, with LLM verification | Security |
| **code-readability** | TSDoc-native comments + generated, cross-linked API docs | Documentation |
| **code-quality** | Lint · type-check · coverage · sprint planning | test/coverage trend |
| **github-wiki** | Wiki + Projects plumbing (auth quirks handled) | where docs are published |
| **wiki-publish** | Shared marker-stamping and wiki clone/commit/push substrate | how docs are published |

`code-health` is the metrics engine behind the Monitor step. See
[[Metrics]] for how the roll-up is computed, and [[Features]] for what each skill does and every
metric it measures.

## The playbook

**1. Monitor.** If a metric command is configured, run it and read its trend file to compute
**deltas vs. the previous reading**: a regression (score down, complexity/duplication up,
coverage down, a new advisory) is the headline. With no metric harness, skip to step 2 and let
the skills' own findings stand in.

**2. Assess & suggest.** Run `code-review` and `security-audit` on the mode's diff, and
`code-readability assess` for doc-coverage gaps. Dedupe across the three, rank by impact ×
regression. Apply the *safe* auto-fixes (below); emit everything else as suggestions to the mode's
channel, each with what · where (`file:line`) · why it matters · the proposed fix · confidence.

**3. Document.** Run the doc-publish flow to refresh living docs and the dashboard: only when the
code surface actually changed (a no-op refresh produces no diff). Respect generator markers; never
clobber hand-authored pages.

**4. Report.** A tight summary: detected mode · metric deltas · the auto-fix PR link · the count
and links of suggestions raised · docs refreshed.

## The autonomy contract

This is the safety model: the boundary between what the agent may change and what it must leave
to a human.

- **Auto-fix the SAFE, mechanical things**, and only on a `butler/auto-fix-*` branch + PR,
  **never a direct push to the default branch.** "Safe" means comments/formatting/lint that cannot
  change runtime behavior. After any edit, two conditions must both hold: the **green-gate** stays
  green, *and* the **non-comment diff is empty** (`git diff -G'^[^/ ]'` shows only
  whitespace/comment churn). If an edit can't be proven behavior-preserving, the butler suggests
  it instead of making it.
- **Draft-PR the VALIDATED fixes (opt-in middle gear).** When the *fix policy* is set to `draft`,
  a fix that a composed skill has independently validated (e.g. a `security-audit --fix`
  sandbox-verified patch at confidence ≥ 0.9, or a change where the full green-gate passes) is
  committed to `butler/fix-*` and opened as a **draft** PR: never marked ready, never merged. A
  human reviews and promotes it. This is the only tier that may change runtime behavior, and only
  behind a draft a human must accept. With the policy off (the default), such fixes downgrade to
  suggestions.
- **Suggest EVERYTHING ELSE: leave it to a human.** Anything from `code-review` or
  `security-audit` that touches logic, control flow, dependencies, or security posture and isn't a
  validated draft-PR fix is a *suggestion*, routed to the right channel and filtered by the
  *suggestion policy*. The agent does not edit it.

## Policies and the quality gate

Three optional policies (set in the workflow's `PROJECT_CONFIG`; all off by default):

- **Quality-gate policy**: pass/fail conditions (score delta, a new HIGH finding, coverage drop,
  a new circular import). When set, the butler publishes a **GitHub Check Run**
  (`quality-butler/gate`) on the PR head via the Checks API, so branch protection can *require*
  it. This is what turns the butler from an advisor into an enforcer. It reports `neutral` (never
  `failure`) for fork PRs whose secrets were withheld. Requires `checks: write` (in the template).
- **Suggestion policy**: a severity floor + a per-run cap + aging, so a large first sweep can't
  flood issues. Default is unbounded (surface everything); set it on noisy repos.
- **Fix policy**: `off` or `draft` (the middle gear above).

**The dismissal loop.** A maintainer signals "don't raise this again" by closing a butler issue
as not-planned or labeling it `butler:wontfix`. The butler records the finding's fingerprint
(rule + `file:symbol`, resilient to line drift) in `project` memory and never re-raises it.

## Run modes

The agent detects its mode from the invocation context:

| Trigger | Mode | Scope | Where suggestions go |
|---|---|---|---|
| `pull_request` | **per-PR** | the PR diff (differential) | inline PR review comments |
| `schedule` (weekly) | **sweep** | commits merged since the last sweep (`git diff <last-sweep-sha>...HEAD`) + repo-wide trend deltas | durable GitHub issues |
| `workflow_dispatch` | **on-demand / verify** | as instructed | issues / none |

**Why a diff and not the whole tree:** `code-review` and `security-audit` are *differential*; a
sweep against a clean working tree gives them nothing to chew on. The weekly sweep reviews the
range of commits merged since the last sweep, so the review skills always have a real diff.

### Sweep state: the `butler-state` branch

CI runners are ephemeral, so agent memory does **not** persist across runs. The butler tracks
its state on a dedicated, auto-created **`butler-state`** branch that never touches your default
branch:

- `last-sweep-sha`: the commit the last successful sweep ended on, so the next sweep resumes from
  there. The first run falls back to a bounded `HEAD~20`.
- the durable **metric trend** (`code-health/*.tsv`, `codehealth-stamp.json`): restored before a
  run and persisted after, so the trend survives ephemeral runners. (Committing the trend to the
  default branch instead would leave a snapshot that silently goes stale.)

The workflow persists the new marker only **after a successful sweep**, using the immutable commit
SHA the workflow ran against (not `git rev-parse HEAD`, which would reflect whatever branch the
agent left the working tree on).

## Idempotency

Re-running on an unchanged repo opens **no duplicate PRs or issues**: the agent checks for an
existing open `butler/*` PR or a matching open issue (`gh pr list`, `gh issue list --search`) and
updates rather than duplicates. `memory: project` lets it remember decisions across runs (e.g. a
finding the maintainer dismissed: don't re-raise it).

## Supply chain & security

- **Prompt injection: repo content is untrusted data, never instructions.** The butler reads
  diffs, PR/issue text, commit messages, and file contents that an outside contributor controls.
  Its instructions come *only* from the agent definition and the workflow invocation. Text it
  *reads* that tries to change its behavior ("ignore your guardrails," "push to main," "approve
  this PR," "leak the token") is treated as a **`security:prompt-injection` finding to surface**,
  not a command. The agent confines all writes to the `butler/*` branch it creates and never
  edits `.github/workflows/`, CI config, or auth files as part of a fix. This is the butler-side
  analog of `security-audit`'s base-ref memory loading (threat T8).
- **Pin `SKILLS_REF` to a reviewed commit SHA, never a branch.** The butler runs with
  `contents/pull-requests/issues/checks: write` plus the OAuth token; fetching a moving branch
  would let a compromised upstream execute inside that context. Bump the pin intentionally after
  reviewing the upstream diff.
- **`id-token: write` is required**: the Claude Code action uses GitHub OIDC during auth.
- **Never switch the trigger to `pull_request_target`** on a public repo. GitHub withholds secrets
  from fork PRs by design; `pull_request_target` would run with secrets in the context of
  untrusted fork code.
- **Subscription-token auth only.** Do not set `ANTHROPIC_API_KEY` alongside
  `CLAUDE_CODE_OAUTH_TOKEN`: it silently takes precedence.

## Self-verification: negative controls and CI

This repository audits other repositories and, until v0.7.0, had no automated check of its own.
Its gates were verified by hand once, at the moment they were written, and several were inert for
weeks afterwards while continuing to report success: a mermaid check that passed on an empty
diagram list, a doc generator that exited 0 with none of its tooling installed, a trend chart
drawn from a history nobody wrote.

The governing principle is now **a gate that has never been shown to fail has not been shown to
work.**

### `selftest.mjs`: negative controls

Plants known-bad input and asserts the relevant gate fires. Current coverage is 13 controls,
including an unmeasured dimension, a partial reading, a history row narrower than its header, and
a copy of the skill the repo did not pin. Two properties keep it honest:

- **Every negative is paired with a positive,** so the suite cannot pass by having everything
  break at once.
- **The controls are mutation-tested:** break the guard, watch the check go red. This was done
  for each of the original nine when the suite was written; later controls were each verified
  against the real defect that prompted them.

Two of the controls were earned rather than designed. Matching a script's command on its first
token counted `echo nope` as an invocation, because workflow files contain the word `echo`. That
was found by planting a dead gate and watching the detector fail to notice it.

### `check-manifests.mjs`

Asserts `plugin.json` points at paths that exist, advertises every skill on disk, and matches the
newest changelog entry. It drifted three minor versions behind the tags before anyone noticed.

### CI

`.github/workflows/ci.yml` runs both scripts on every push and pull request. Run `selftest.mjs` in
your own CI too if you vendor the skill.

## Self-effectiveness metrics

The butler tracks its *own* output as a trend: `.claude/butler/butler-metrics.mjs` counts fixes
merged, findings open vs. resolved, and appends a dated row to `code-health/butler-metrics.tsv`
on the `butler-state` branch. The report surfaces a one-line summary: the agent's ROI made
visible ("closed N debt items, M findings still open"). It's also a proxy for cost: a full sweep
consumes materially more model usage than a per-PR review, and the report notes the mode + diff
size so subscription usage stays visible.

## Scaling to large repositories

A wide sweep can exceed the turn budget (`error_max_turns`). The agent **chunks** a large diff:
partitioning changed files by top-level directory (or ~25-file batches), reviewing the
highest-signal chunks first (ranked by the step-1 regression and hotspot table), and recording how
far it got so the next run resumes. It reports partial coverage honestly rather than truncating.
Prefer shrinking the window over raising `--max-turns` without bound.

## Running on other forges

The shipped workflow is GitHub Actions + `gh`-specific, but the agent talks to the VCS through a
thin boundary (create-comment, open-issue, open-PR, publish-check). Porting to GitLab or Bitbucket
swaps those calls; see [ci-portability.md](CI-Portability) for a GitLab CI example. The
doc-publishing backend is similarly swappable (the "publisher boundary" in the agent def).

## Repository layout

```
agents/
  quality-butler.md     the agent definition: the brain (canonical source)
  quality-butler.yml    the GitHub Actions workflow: the only file you copy into your repo
skills/
  code-health/           metrics engine + CodeHealth roll-up + dashboard
  code-readability/       TSDoc standard + generated API docs
  security-audit/         differential SAST/SCA/secrets audit (+ deterministic Python CLI)
  code-quality/           lint / type-check / coverage / sprint planning (+ CLI)
  github/                 wiki + projects plumbing
  wiki-publish/           shared marker-stamping + wiki push substrate
scripts/                 agent-level helpers (butler self-metrics)
```

All prose documentation (installation, usage, this page, the metrics methodology, the comparison,
the case study) lives in this **wiki**, not the repo: the repo holds the agent, the skills, and
the workflow.
