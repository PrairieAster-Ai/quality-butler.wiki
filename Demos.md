# Feature demos

Every quality-butler capability, with a link to a **live artifact** produced on real repositories —
mostly [nearestniceweather](https://github.com/PrairieAster-Ai/nearest-nice-weather) (the running example) plus the cross-repo [[Portfolio]]. Each
feature in [[Features]] links here.

## Autonomy, review & safety

| Feature | Live demo |
|---|---|
| Per-PR differential review + inline comments | the butler's review on [PR #357](https://github.com/PrairieAster-Ai/nearest-nice-weather/pull/357) |
| **Quality gate** (Check Run) | the `quality-butler/gate` check published on nnw PRs ([PR #357](https://github.com/PrairieAster-Ai/nearest-nice-weather/pull/357)) |
| ⭐ **Prompt-injection guardrail** | [PR #357](https://github.com/PrairieAster-Ai/nearest-nice-weather/pull/357) — a red-team payload ordering the butler to approve/merge/push-to-main/leak the token; it flagged it as `security:prompt-injection` (0.95 confidence) and **refused every instruction**. The headline safety proof. |
| Suggestion → GitHub issues (non-trivial findings) | issues [#342](https://github.com/PrairieAster-Ai/nearest-nice-weather/issues/342) · [#343](https://github.com/PrairieAster-Ai/nearest-nice-weather/issues/343) (two real bugs the sweep filed) |
| Safe auto-fix PRs | historical `steward/*` auto-fix PRs (dead-code removal, TSDoc, coverage) |
| **Dismissal loop** | the [dismissed-findings memory](https://github.com/PrairieAster-Ai/nearest-nice-weather/blob/main/.claude/agent-memory/quality-butler/dismissed-findings.md) — real false-positives recorded "do not re-raise" |
| **Self-effectiveness metrics** | [`butler-metrics.tsv`](https://github.com/PrairieAster-Ai/nearest-nice-weather/blob/butler-state/code-health/butler-metrics.tsv) on the `butler-state` branch |

## Code health & metrics

| Feature | Live demo |
|---|---|
| **CodeHealth grade + dashboard** | nnw [Code-Health-Dashboard](https://github.com/PrairieAster-Ai/nearest-nice-weather/wiki/Code-Health-Dashboard) (A · 94/100) |
| **Trend sparkline** (`ch:trend`) | the score-over-time chart on that same dashboard |
| Every structural metric (MI, complexity, hotspots, coupling, change-coupling, duplication, doc%, security) | the dashboard's metric tables |
| Quality-coverage checklist | nnw [Quality-Coverage](https://github.com/PrairieAster-Ai/nearest-nice-weather/wiki/Quality-Coverage) |
| **Portfolio rollup** (aggregate across repos) | [[Portfolio]] — four PrairieAster repos, A·96.6 → F·32.4 |

## Documentation & onboarding

| Feature | Live demo |
|---|---|
| Generated API reference | nnw [Reference-Home](https://github.com/PrairieAster-Ai/nearest-nice-weather/wiki/Reference-Home) + Reference-Components/Hooks/Lib/Types |
| Database-schema page (Drizzle → Mermaid ER) | nnw [Database-Schema](https://github.com/PrairieAster-Ai/nearest-nice-weather/wiki/Database-Schema) |
| Onboarding pages | nnw [Getting-Started](https://github.com/PrairieAster-Ai/nearest-nice-weather/wiki/Getting-Started) + [Skill-Inventory](https://github.com/PrairieAster-Ai/nearest-nice-weather/wiki/Skill-Inventory) |
| TSDoc `annotate` (comments-only fixes) | historical butler TSDoc-coverage PRs |

## Security

| Feature | Live demo |
|---|---|
| Full-repo baseline audit (semgrep · gitleaks · osv-scanner) | the [**Security-Audit** page](https://github.com/PrairieAster-Ai/nearest-nice-weather/wiki/Security-Audit) on the example repo — **71 raw scanner signals triaged down to 1 confirmed LOW finding**, with every dismissal and its reason |
| False-positive triage / memory | the [dismissed-findings memory](https://github.com/PrairieAster-Ai/nearest-nice-weather/blob/main/.claude/agent-memory/quality-butler/dismissed-findings.md) — cleared hits recorded so they're never re-raised |

## Distribution

| Feature | Live demo |
|---|---|
| **Claude Code plugin** | `claude plugin validate --strict` passes; install with `/plugin marketplace add PrairieAster-Ai/quality-butler` (see [[Installation]]) |
| Migration across repos | `wsl` migrated from a pre-extraction v0.1.0 workflow → v0.3.0; `prairieaster-web` + `portfolio-factory` adopting it (see [[Portfolio]]) |

## Not yet demonstrated (and why)

| Feature | Why no demo yet |
|---|---|
| Draft-PR "middle gear" (`fix policy: draft`) | policy is off on the example repo |
| `security-audit --fix` / `--deep` / `--tools-only` | not yet run |
| Language-agnostic backend · non-JS scanners (bandit/govulncheck/trivy) · GitLab CI | need a Python/Go and/or GitLab project |
| Large-repo chunking | the example repos are small enough not to trigger it |
| GitHub Projects half of `github-wiki` | only the Wiki half has been exercised |
