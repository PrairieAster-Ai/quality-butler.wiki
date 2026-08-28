# quality-butler wiki

**quality-butler** is a CI-native Claude Code agent that monitors a transparent CodeHealth score,
auto-fixes the safe mechanical issues via PR, escalates the non-trivial ones for review, and keeps
living docs current: on every pull request and weekly.

> ### 💼 Not here to install anything?
>
> If you are deciding whether this is worth doing, rather than wiring it up, read
> **[[How-It-Earns-Its-Keep]]** instead. It covers what the agent does, what it prevents, what it
> costs, and how you know the numbers are honest, with no engineering background assumed. It ends
> with a one-slide summary you can paste straight into a deck.
>
> Also useful: [[Audience-Personas]] (who these dashboards are written for) and [[Portfolio]]
> (the same score rolled up across every repository).

## 🤖 Driven by prompts

quality-butler *is* a Claude Code agent, so you don't set it up or operate it by hand: you
**paste prompts into Claude Code** (the CLI or IDE extension) running in your repo, and it does the
work: installing the workflow, wiring up auth, running the butler, and reading back the results.
The [[Installation]] and [[Usage]] pages are collections of copy-paste prompts (each block has a
copy button). Start here: paste this into Claude Code:

```text
Install the quality-butler agent into this repository as a GitHub Actions workflow.
Download the template from
https://raw.githubusercontent.com/PrairieAster-Ai/quality-butler/main/agents/quality-butler.yml
into .github/workflows/quality-butler.yml, then read the quality-butler wiki
(https://github.com/PrairieAster-Ai/quality-butler/wiki), inspect THIS repo, and adapt it:
swap the stack-setup steps for my toolchain, fill PROJECT_CONFIG (metric command, green-gate,
auto-fixable surface, doc-publish flow), and pin SKILLS_REF to the latest release tag.
Show me the diff before committing.
```

Then continue with [[Installation]] for auth + verify, or jump to [[Usage]] for the three
adoption paths.

**Just want to try it interactively?** quality-butler also ships as a Claude Code **plugin**: one
command installs the agent + skills locally (managed, versioned updates):

```
/plugin marketplace add PrairieAster-Ai/quality-butler
/plugin install quality-butler@prairieaster-quality-butler
```

The plugin is for running the butler and its skills by hand; the workflow above is the autonomous
"every PR + weekly" engine. See [[Installation]] for both.

## For business and leadership

- [[How-It-Earns-Its-Keep]]: **start here if you approve budgets.** What it does, what it
  prevents, what it costs, how you know the numbers are honest, and the business situations it is
  bought for. No engineering background assumed.
- [[Audience-Personas]]: who the dashboards are written for (the manager who presents them and the
  non-technical leader who decides) and how every metric is encoded for them.
- [[Portfolio]]: CodeHealth across four repositories, the aggregate rollup, live.

## Getting started

- [[Installation]]: **copy-paste prompts** to install, authenticate, verify, and turn on the gate.
- [[Usage]]: **copy-paste prompts** for the three adoption paths: onboard a codebase, wire it into
  CI/CD, keep it running.

## Reference

- [[Features]]: what the butler does for your team in plain language, with each metric's
  business value and reference (technical detail alongside).
- [[Demos]]: every capability with a link to a **live artifact** it produced on a real repo
  (the quality gate, the prompt-injection refusal, the dashboards, the portfolio rollup).
- [[Metrics]]: what good software metrics are and how the CodeHealth roll-up is computed.
- [[Generated-Documentation]]: the living docs, dashboards, and onboarding pages the butler
  generates for your project and keeps current.
- [[Technical]]: architecture, the autonomy contract, run modes, and the supply-chain model.
- [[Language-Support]]: what works on TypeScript/React vs. other languages.
- [[CI-Portability]]: what's GitHub-specific and how to port to another forge (GitLab example).

## Understanding

- [[Comparison]]: an honest positioning against the tools it overlaps.
- [[Example-nearestniceweather]]: the butler running unattended on a real project.
- [[Code-Health-Dashboard]]: the tool measured on its own repo (dogfooding).
- [[Blog-Good-software-metrics]]: putting an AI agent on the job of keeping metrics alive.

The agent and skill source lives in the repository at
[github.com/PrairieAster-Ai/quality-butler](https://github.com/PrairieAster-Ai/quality-butler).
