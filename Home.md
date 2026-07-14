# quality-steward wiki

**quality-steward** is a CI-native Claude Code agent that monitors a transparent CodeHealth score,
auto-fixes the safe mechanical issues via PR, escalates the non-trivial ones for review, and keeps
living docs current — on every pull request and weekly.

## Getting started

- [[Installation]] — copy the workflow, add the OAuth secret, point the stack steps at your toolchain.
- [[Usage]] — the three adoption paths: onboard a codebase, wire it into CI/CD, keep it running.

## Reference

- [[Features]] — every mode, command, flag, metric, gate, and output of the agent and its skills.
- [[Metrics]] — what good software metrics are and how the CodeHealth roll-up is computed.
- [[Technical]] — architecture, the autonomy contract, run modes, and the supply-chain model.
- [[Language-Support]] — what works on TypeScript/React vs. other languages.
- [[CI-Portability]] — what's GitHub-specific and how to port to another forge (GitLab example).

## Understanding

- [[Comparison]] — an honest positioning against the tools it overlaps.
- [[Example-nearestniceweather]] — the steward running unattended on a real project.
- [[Code-Health-Dashboard]] — the tool measured on its own repo (dogfooding).
- [[Blog-Good-software-metrics]] — putting an AI agent on the job of keeping metrics alive.

The agent and skill source lives in the repository at
[github.com/PrairieAster-Ai/quality-steward](https://github.com/PrairieAster-Ai/quality-steward).
