# Portfolio — CodeHealth across repos

The **portfolio rollup** (`code-health/scripts/portfolio-report.mjs`) aggregates the CodeHealth
grade of many repositories into one view — so an engineering lead can see, at a glance, **which
codebases need attention first** and **whether each one is trending up or down** over time.

This is a live reading across the **PrairieAster** repositories (latest: 2026-07-16).

## Where each repo stands today

<!--ch:portfolio-->
| Repo | Grade | Score | Top hotspot | Doc% | Security |
|---|:--:|--:|---|--:|--:|
| portfolio-factory | **F** | 32.4 | `resumeTailorService.ts` | 58.3% | 0 |
| prairieaster-web | **F** | 40 | `Component.tsx` | 25.3% | 68 |
| nearest-nice-weather | **A** | 94 | `App.tsx` | 100% | 100 |
| wsl | **A** | 96.6 | `MenuCalendar.tsx` | 99.8% | 99.8 |
| quality-butler † | — | n/a | — | — | — |
<!--/ch:portfolio-->

**4 graded repos · mean score 65.8 · grades F: 2 · A: 2.**

> **† quality-butler** (this tool's own repo) is JavaScript + Python + Markdown, **not** a
> TypeScript/React app — the CodeHealth grade's producers are TS-first and find no gradable files,
> so fabricating a 0–100 score would be dishonest. It's measured on the **language-agnostic
> size/growth lens** instead (28 script files · ~2.8k code LOC). See its
> [[Code-Health-Dashboard|self-dashboard]]. It's listed here for completeness but excluded from the
> score chart and the mean.

## Trend over time

The goal of a portfolio view isn't just *today's* ranking — it's spotting **which way each codebase
is moving** before a slow decline becomes a crisis. The chart plots each repo's CodeHealth score on
calendar time; each line **begins on the day that repo's first score was generated**.

```mermaid
xychart-beta
    title "CodeHealth score over calendar time (0-100)"
    x-axis ["Jun 30", "Jul 14", "Jul 15", "Jul 16"]
    y-axis "CodeHealth score" 0 --> 100
    line [32.4, 32.4, 32.4, 32.4]
    line [40, 40, 40, 40]
    line [94, 94, 94, 94]
    line [96.6, 96.6, 96.6, 96.6]
```

Lines by height: **wsl 96.6** and **nearest-nice-weather 94** (top pair) · **prairieaster-web 40**
and **portfolio-factory 32.4** (bottom pair).

The exact readings — blank before a repo's **first score**, so each line's true start is visible:

| Repo | Jun 30 | Jul 14 | Jul 15 | Jul 16 |
|---|--:|--:|--:|--:|
| portfolio-factory | | | | **32.4** |
| prairieaster-web | | | | **40** |
| nearest-nice-weather | 94 | 94 | 94 | 94 |
| wsl | | | | **96.6** |

The lines are flat today because each repo currently sits at a single measured level:
**nearest-nice-weather** has held **94** across four readings since it was first scored on **Jun 30**;
**wsl**, **prairieaster-web**, and **portfolio-factory** were each **baselined on Jul 16** (their lines
begin there — the chart carries that baseline back to the axis origin only so all four share one time
axis). As the weekly sweep adds readings, the healthy pair (top) and the debt-heavy pair (bottom)
will visibly diverge or converge here — which is exactly the signal a portfolio trend is for.

## Reading it

Two questions this page answers:

1. **Where to invest next (the level).** Sorted worst-first, the two **F-grade** repos are where the
   next quality investment pays back most:
   - **portfolio-factory (F · 32.4)** — the largest codebase (54k LOC) and the lowest score: a
     **critical dependency advisory** (Security 0) and a very-low-maintainability worst file
     (`resumeTailorService.ts`). Highest-leverage target in the portfolio.
   - **prairieaster-web (F · 40)** — thin documentation (25% TSDoc), **4 circular imports**, and a
     critical dependency advisory. Structural + docs debt.
   - **nearest-nice-weather (A · 94)** and **wsl (A · 96.6)** — both healthy; the butler keeps them
     there.
2. **Whether it's getting better or worse (the trend).** A repo can be grade-A and *sliding*, or
   grade-D and *recovering* — the level alone won't tell you. The trend chart is where a two-point
   drop shows up while it's still cheap to reverse. Today only nearest-nice-weather has enough
   history to show a line; the other three start their trend record on Jul 16.

## How it's produced

Each repo publishes a `codehealth-stamp.json` (current grade) and appends to a
`codehealth-history.tsv` (dated score history) — see [[Metrics]] / [[Features]].
`portfolio-report.mjs` reads the stamps for the snapshot table and the histories for the trend:

```
node code-health/scripts/portfolio-report.mjs <repoA> <repoB> …
# or: --config portfolio.config.json   (a list of {name, path|stampPath})
```

Run it on a schedule to trend the whole org's health, the same way a single repo's dashboard trends
one codebase.

> Readings taken with the code-health producers (Maintainability Index, complexity, coupling,
> duplication, doc-coverage, dependency advisories). Test-coverage was not available in this batch,
> so that dimension used its default for each repo.
