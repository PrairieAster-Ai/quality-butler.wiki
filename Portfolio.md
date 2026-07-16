# Portfolio — CodeHealth across repos

The **portfolio rollup** (`code-health/scripts/portfolio-report.mjs`) aggregates the CodeHealth
grade of many repositories into one worst-first table — so an engineering lead can see, at a glance,
**which codebases need attention first** across a whole org.

This is a live reading across four **PrairieAster** repositories (2026-07-16):

<!--ch:portfolio-->
| Repo | Grade | Score | Top hotspot | Doc% | Security |
|---|:--:|--:|---|--:|--:|
| portfolio-factory | **F** | 32.4 | `resumeTailorService.ts` | 58.3% | 0 |
| prairieaster-web | **F** | 40 | `Component.tsx` | 25.3% | 68 |
| nearest-nice-weather | **A** | 94 | `App.tsx` | 100% | 100 |
| wsl | **A** | 96.6 | `MenuCalendar.tsx` | 99.8% | 99.8 |
<!--/ch:portfolio-->

**4 repos · mean score 65.8 · grades F: 2 · A: 2.**

```mermaid
xychart-beta
    title "CodeHealth score by repo (worst first)"
    x-axis ["portfolio-factory", "prairieaster-web", "nearest-nice-weather", "wsl"]
    y-axis "Score" 0 --> 100
    bar [32.4, 40, 94, 96.6]
```

## Reading it

Sorted **worst-first** — the two F-grade repos are where the next quality investment pays back most:

- **portfolio-factory (F · 32.4)** — the largest codebase (54k LOC) and the lowest score: a
  **critical dependency advisory** (Security 0) and a very-low-maintainability worst file
  (`resumeTailorService.ts`). Highest-leverage target in the portfolio.
- **prairieaster-web (F · 40)** — thin documentation (25% TSDoc), **4 circular imports**, and a
  critical dependency advisory. Structural + docs debt.
- **nearest-nice-weather (A · 94)** and **wsl (A · 96.6)** — both healthy; the steward keeps them
  there.

The gap between the two grade-A repos and the two grade-F repos is exactly what a portfolio view is
for: it turns "we have some tech debt somewhere" into a ranked, sized list.

## How it's produced

Each repo publishes a `codehealth-stamp.json` (see [[Metrics]] / [[Features]]). `portfolio-report.mjs`
reads them all and emits this worst-first table plus a `portfolio-stamp.json` aggregate:

```
node code-health/scripts/portfolio-report.mjs <repoA> <repoB> …
# or: --config portfolio.config.json   (a list of {name, path|stampPath})
```

Run it on a schedule to trend the whole org's health, the same way a single repo's dashboard trends
one codebase.

> Readings taken with the code-health producers (Maintainability Index, complexity, coupling,
> duplication, doc-coverage, dependency advisories). Test-coverage was not available in this batch,
> so that dimension used its default for each repo.
