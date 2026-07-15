# Installing the quality-butler

quality-butler *is* a Claude Code agent — so the fastest way to install and configure it is to let
Claude Code do it. Each step below is a **prompt you copy and paste into Claude Code** (the CLI or
the IDE extension) running in your repository. Use the copy button on each block, paste it into
Claude Code, and let it do the work.

For what the butler *does* and why, see the
[README](https://github.com/PrairieAster-Ai/quality-butler/blob/main/README.md); for how it works
internally, see [Technical](Technical).

## Prerequisites

- A GitHub repository with **GitHub Actions** enabled, and the `gh` CLI authenticated
  (`gh auth status`).
- A **Claude subscription** (Max or Pro). CI authenticates with a subscription token, so there's
  **no separate API key and no API billing**.
- Claude Code installed and open in your repo.

## Two ways to install

quality-butler has two install paths, and most teams use both — they're complementary:

| | **Plugin** (interactive) | **Workflow** (autonomous) |
|---|---|---|
| What you get | The agent + skills in *your* Claude Code — run them on demand | The butler running **unattended** in CI: every PR + weekly, opening fix PRs, filing issues, publishing the gate |
| Runs | in your editor / terminal | in GitHub Actions |
| Install | one command (just below) | copy one workflow file (steps 1–6) |
| Updates | managed — new version on publish | you bump `SKILLS_REF` |

Use the **plugin** to try the butler and run its skills by hand; use the **workflow** for the
always-on engine (the gate, the weekly sweep, the trend). The plugin does *not* schedule anything —
the autonomous "every PR + weekly" behavior is the workflow.

## Install as a plugin (interactive use)

Inside Claude Code:

```
/plugin marketplace add PrairieAster-Ai/quality-butler
/plugin install quality-butler@prairieaster-quality-butler
```

Or from your shell:

```bash
claude plugin marketplace add PrairieAster-Ai/quality-butler
claude plugin install quality-butler@prairieaster-quality-butler
```

That installs the agent (`@quality-butler`) plus the six skills, namespaced as
`/quality-butler:code-health`, `/quality-butler:security-audit`, `/quality-butler:code-readability`,
and so on. It's a **managed bundle** — it updates when a new version ships, so you *subscribe*
rather than vendor files. (Want to hack on the files instead? Clone the repo and copy `skills/` +
`agents/` in by hand.)

For the autonomous engine — the quality gate, the weekly sweep, the durable trend — continue with
the workflow steps below.

## 1. Install and configure the workflow

The workflow is the **only file you commit** — it pulls the agent definition and the bundled skills
from the quality-butler repo at runtime, pinned to a reviewed commit. Paste this into Claude Code:

```text
Install the quality-butler agent into this repository as a GitHub Actions workflow.

1. Download the workflow template from
   https://raw.githubusercontent.com/PrairieAster-Ai/quality-butler/main/agents/quality-butler.yml
   and save it to .github/workflows/quality-butler.yml.
2. Read the quality-butler wiki (https://github.com/PrairieAster-Ai/quality-butler/wiki),
   especially the Technical and Features pages, plus the workflow's own comments, so you understand
   PROJECT_CONFIG and the pull-at-runtime model.
3. Inspect THIS repository and adapt the template to it:
   - replace the Node/npm "stack setup" steps with my actual toolchain and install command
     (pnpm/yarn, cargo, go, poetry, …);
   - fill PROJECT_CONFIG with my metric command, my green-gate (my real lint / type-check / test
     commands), my auto-fixable surface, and my doc-publish flow;
   - pin SKILLS_REF to the latest quality-butler release tag (never a moving branch).
4. Show me the final workflow and the diff, explain any assumptions you made, and only commit
   after I confirm.
```

## 2. Authenticate CI with your Claude subscription

The token is minted by an interactive login, so you run that one command; Claude Code handles the
rest. Paste:

```text
Help me authenticate the quality-butler workflow with my Claude subscription (no API key).

- Tell me to run `claude setup-token` myself and paste back the one-year OAuth token it prints.
- Then set that token as the Actions secret named EXACTLY CLAUDE_CODE_OAUTH_TOKEN
  (use `gh secret set CLAUDE_CODE_OAUTH_TOKEN`).
- Check that NO `ANTHROPIC_API_KEY` secret exists — it silently overrides the subscription token
  and bills the API instead — and if one exists, tell me to remove it.
- Remind me the token expires yearly.
```

## 3. Verify before you rely on it

The workflow ships a **zero-side-effect `verify` mode** — it authenticates and returns without
touching your repo:

```text
Run the quality-butler workflow in verify mode and tell me whether CI auth is correctly wired.
Run `gh workflow run quality-butler.yml -f mode=verify`, then watch the run to completion. If it
fails, diagnose which of these it is and how to fix it:
- "Could not fetch an OIDC token" → the job is missing `id-token: write` (confirm I copied the
  whole template);
- an auth error → the CLAUDE_CODE_OAUTH_TOKEN secret is missing, not scoped to this repo, or the
  token expired;
- an ANTHROPIC_API_KEY secret is present and overriding the subscription token.
```

## 4. Do one full run and watch it

```text
Trigger a full quality-butler run and walk me through what it does. Run
`gh workflow run quality-butler.yml -f mode=butler`, watch it to completion, then summarize:
the CodeHealth grade it computed, any `butler/auto-fix-*` PR it opened (and whether it's safe to
merge), and the issues it filed for non-trivial findings. Flag anything that errored.
```

## 5. (Optional) Turn on the quality gate and policies

```text
Configure the quality-butler policies in .github/workflows/quality-butler.yml for me:
- quality-gate policy: fail the gate when the CodeHealth score drops more than 3 points, a new
  HIGH-severity security finding appears, or a new circular import is introduced;
- suggestion policy: minimum severity MEDIUM, at most 10 new issues per run, age out stale
  butler issues after 90 days;
- leave the fix policy off for now.
Then add the `quality-butler/gate` check to my default branch's protection rules so a PR can't
merge below the bar. Show me the workflow diff before committing.
```

## 6. (Optional) Run it locally too

For interactive/local use, **install the plugin** ([above](#install-as-a-plugin-interactive-use)) —
one command, managed updates. It gives you `@quality-butler` and the `/quality-butler:*` skills in
your Claude Code session. (The manual alternative — copying the agent into `.claude/agents/` and the
skills into `.claude/skills/` by hand — still works but drifts and isn't versioned; the plugin is
the recommended path.)

---

## Reference — what Claude Code fills in

The prompts above ask Claude Code to fill the workflow's `PROJECT_CONFIG`. These are the knobs;
anything left unset is skipped gracefully. Included here so you can review or correct what it wrote.

| Knob | What it is | Example |
|---|---|---|
| **Metric command** | produces metrics + a trend file | the `code-health` roll-up: `node .claude/skills/code-health/scripts/run-all.mjs` |
| **Green-gate** | what must stay green after an auto-fix | `npm run lint && npm run type-check && npm test` |
| **Auto-fixable surface** | the mechanical, behavior-preserving fixes the butler may auto-apply | lint `--fix`, formatter, `/code-readability annotate` |
| **Doc-publish flow** | how living docs get refreshed | `/code-readability publish` / your stamp scripts |
| **Quality-gate policy** | the pass/fail conditions for the Check Run | score delta / new HIGH finding / new circular import |
| **Suggestion policy** | severity floor + per-run cap + aging | min MEDIUM · max 10/run · 90-day age-out |

`SKILLS_REF` must be pinned to a **commit SHA or release tag**, never a moving branch — the butler
runs with write permissions, so this is a supply-chain boundary (see
[Technical](Technical#supply-chain--security)).

## Troubleshooting (paste any symptom to Claude Code)

If something misbehaves, describe it to Claude Code — e.g. *"my quality-butler run failed with
`error_max_turns`, diagnose and fix it."* Common cases:

| Symptom | Fix |
|---|---|
| `Could not fetch an OIDC token` | The job needs `id-token: write` (workflow-level). It's in the template — confirm you copied the whole file. |
| Auth fails despite the secret | Ensure no `ANTHROPIC_API_KEY` secret exists (it wins); confirm the token isn't expired. |
| Butler run blocks on `npm`/`gh`/`git` | Swap `--permission-mode acceptEdits` for `--dangerously-skip-permissions` in `claude_args` (safe on an ephemeral runner; the agent's guardrails forbid pushing to the default branch). Try `acceptEdits` first. |
| Run fails with `error_max_turns` | The sweep is doing too much for the turn budget. Raise `--max-turns` and/or shrink the first-sweep window. PR-mode runs are far lighter. |
| Per-PR review doesn't run on a **public** repo's outside PRs | Expected — GitHub withholds secrets from fork PRs. Keep the trigger as `pull_request`; **never** switch to `pull_request_target` (it would expose your token to untrusted fork code). |
| Duplicate PRs/issues across runs | The agent dedupes against open `butler/*` PRs and matching issues; ensure `memory: project` is set so it remembers across runs. |
