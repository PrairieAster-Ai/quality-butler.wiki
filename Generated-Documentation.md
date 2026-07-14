# Generated documentation & onboarding

"Document" is the steward's third outcome (after *monitor* and *suggest*). On every sweep it
regenerates and re-publishes a set of **living wiki pages** for the repository it watches —
API reference, dashboards, and developer onboarding — and keeps their facts stamped from the
source so they never drift. This page is about what those pages are and how they stay true.

The doc-publishing is done by the bundled [[Features|code-readability]] and code-health skills via
the shared `wiki-publish` substrate; you turn it on with the workflow's **doc-publish flow** knob
(see [[Installation]]).

## What the steward generates

| Wiki page(s) | Produced by | Generated from |
|---|---|---|
| **API Reference** — an index (`Reference-Home`) plus per-area pages (Components, Hooks, Lib, Types) | `code-readability generate` / `publish` | your TSDoc, via `react-docgen-typescript` (components) + TypeDoc (hooks/lib/api) |
| **Database schema** — `Reference-Database-Schema` with a Mermaid ER diagram | `code-readability` `gen-schema-page` | your Drizzle schema |
| **Code Health Dashboard** — the graded CodeHealth score, trend, hotspots | code-health | the metrics roll-up ([[Metrics]]) |
| **Quality-Coverage** — which quality capabilities are enabled vs. available | code-health `quality-checklist` | a probe of your CI, config, and installed skills |
| **Getting-Started** — fresh clone → running localhost | `code-readability team` | `package.json` + `.env.example` |
| **Skill-Inventory** — a team competency matrix | `code-readability team` | dependencies across every `package.json` |

Each page is **hand-authored prose you own, with generated fact-blocks stamped into it** — not a
fully machine-written page you can't edit.

## How they never drift

Every generated fact lives inside a marker block — `<!--PREFIX:NAME-->…<!--/PREFIX:NAME-->` — that
the sweep re-fills from the current source, while the prose around it is preserved:

- **`cr:`** — code-readability facts on the onboarding pages: `cr:prereqs` (runtime + package
  manager), `cr:env` (parsed from `.env.example`), `cr:scripts` (your `npm run` targets),
  `cr:stack` (dependencies + versions).
- **`ch:`** — code-health dashboard facts: the grade badge, the weighted chart, the MI-band pie,
  hotspot table, and the `ch:trend` score-over-time chart.
- **`ql:`** — the quality-coverage matrix.

Two safety rules: the publisher **guards** hand-authored pages (it refuses to overwrite any page
that lacks the generated marker), and it only publishes when the code surface actually changed
(a no-op sweep produces no wiki diff). Wiki push is **SSH-only** (fine-grained PATs get a 403).

## Developer onboarding

The steward maintains two human-facing onboarding pages so a new contributor is never reading
stale setup notes:

- **Getting-Started** — the *fresh clone → running localhost* path (Diátaxis *how-to*). The prose
  is curated, but the prerequisites, environment variables, and run-scripts are stamped straight
  from `package.json` and `.env.example`, so they can't fall behind the code.
- **Skill-Inventory** — a competency matrix (technology, patterns, database, frontend, delivery)
  with Aware / Working / Fluent targets, plus a stamped snapshot of the actual stack and versions.

**Making onboarding executable (companion).** Those pages *describe* setup; to *run* it, pair them
with a `doctor` + `bootstrap` flow — a read-only `doctor` that detects missing tools/versions/
secrets and prints the exact fix, and an idempotent `bootstrap` that goes install → env → seed →
run. That's a separate **dev-onboarding** skill (not bundled here); the
[[Example-nearestniceweather|reference project]] runs it alongside the steward, so its
Getting-Started page and its `doctor`/`bootstrap` scripts stay in lockstep.

## See it live

On the reference project the steward maintains all of these on its wiki — for example its
[Code Health Dashboard](https://github.com/PrairieAster-Ai/nearest-nice-weather/wiki/Code-Health-Dashboard),
[Getting-Started](https://github.com/PrairieAster-Ai/nearest-nice-weather/wiki/Getting-Started),
[Skill-Inventory](https://github.com/PrairieAster-Ai/nearest-nice-weather/wiki/Skill-Inventory), and
[Reference-Home](https://github.com/PrairieAster-Ai/nearest-nice-weather/wiki/Reference-Home).

## Turn it on

Paste into Claude Code:

```text
Set up quality-steward's documentation generation for this repo. Configure the doc-publish flow in
my quality-steward workflow, then do a first pass now: run `/code-readability generate` and
`/code-readability publish` to build the API reference on my wiki, `/code-readability team scaffold`
to create the Getting-Started and Skill-Inventory onboarding pages (I'll fill the prose; you stamp
the fact-blocks), and confirm the Code Health Dashboard is published. Never overwrite a
hand-authored wiki page that lacks a generated marker.
```

Once it's wired into the [weekly sweep](Usage#use-case-3--keep-it-running-long-term-monitoring-and-up-to-date-docs),
these pages refresh themselves — documentation becomes a byproduct of the run, not a chore.
