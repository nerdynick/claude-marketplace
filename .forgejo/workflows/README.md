# Forgejo Actions collection

One of three interchangeable CI collections in this repository. Pick the one
matching your git host and delete the others — or keep several, if the repo is
mirrored.

| Host | Collection | Entry points |
|---|---|---|
| GitHub | `.github/workflows/` | `pull-request.yml`, `release.yml` |
| Forgejo / Codeberg / Gitea | `.forgejo/workflows/` | `pull-request.yml`, `release.yml` |
| GitLab | `.gitlab/ci/` | `.gitlab-ci.yml` at the repository root includes them |

All three run the **same Makefile targets**, so the checks never drift apart
from each other or from `make validate` on a laptop. Variable and secret names
are deliberately identical across all three — the tables below are reproduced
in each collection's README.

## Workflows here

| File | Trigger | Does |
|---|---|---|
| `pull-request.yml` | `pull_request` | Validation only — nothing is packaged or published from a branch |
| `release.yml` | `push` to `main` | Validate, package, publish `v<marketplace version>` |

## Two deliberate differences from the GitHub collection

**The validation steps are inlined, not reused.** GitHub's `validate.yml` is
called by both other workflows via `workflow_call`. Reusable-workflow support
varies by Forgejo version, and an unsupported `uses:` fails the entire run — so
each workflow here carries its own copy of the steps. **When the check list
changes, update both files.**

**Releases go through the API, not a CLI.** Forgejo runners ship no `gh`, so
`release.yml` creates the release with `curl` against
`/api/v1/repos/{owner}/{repo}/releases` and then POSTs each archive to
`/releases/{id}/assets`. Same outcome, two calls instead of one.

## Before this runs

- **Actions must be enabled** for the repository (Settings → Units → Actions)
  and at least one runner registered with the `ubuntu-latest` label. If your
  runners use a different label — `docker` is common — change `runs-on:` in
  both files.
- **Action resolution.** `actions/checkout`, `actions/setup-node` and
  `actions/setup-python` resolve through whatever `[actions].DEFAULT_ACTIONS_URL`
  the instance is configured with (`code.forgejo.org`, or GitHub). If your
  instance is air-gapped, mirror those three actions first.
- **Runner version.** The workflows use `actions/checkout@v7`,
  `actions/setup-node@v7` and `actions/setup-python@v7`, which declare
  `runs.using: node24`. Forgejo runner **v10.0.0 or later** (September 2025)
  is required to run them; v9 and earlier reject the action. The job image
  behind your `runs-on:` label should also have **Node.js 24**, because the
  runner executes these actions with the image's own `node` (recent runners
  default to a Node 24 image; older label mappings such as `node:20-bookworm`
  need updating). If you're stuck on an older runner, pin these three actions
  back to `@v4` in both files.

## What runs

In order, because a broken checker makes everything after it meaningless:

1. `make test` — unit tests for the validation scripts themselves
2. `make validate-manifests` — `claude plugin validate --strict`
3. `make validate-coverage` — every package registered, every source resolvable
4. `make validate-skills` — SKILL.md frontmatter, description length, line count, naming
5. `make validate-agent-docs` — the agent-docs mirror (`AGENTS.md` by default) still matches its source

Steps 2–5 are the same checks `scripts/hooks/pre-commit` runs locally. The hook
is the fast mirror and can be bypassed with `--no-verify`; this is the backstop
that cannot.

## Variables

Set as workflow `env:` blocks. Change them there, or override per-repository
under **Settings → Actions → Variables**.

| Variable | Default | Used by | Purpose |
|---|---|---|---|
| `NODE_VERSION` | `22` | pull-request, release | Node used to install the Claude Code CLI |
| `PYTHON_VERSION` | `3.12` | pull-request, release | Python for the validation scripts and unit tests |
| `CLAUDE_CLI_PACKAGE` | `@anthropic-ai/claude-code` | pull-request, release | npm package providing `claude plugin validate` |
| `DIST_DIR` | `dist` | release | Where `make package-all` writes archives |
| `ASSET_MARKETPLACE_SUFFIX` | `true` | release | `false` names release assets `<package>-<version>.zip` instead of `<package>-<version>-mp<marketplace version>.zip` |
| `RELEASE_BRANCH` | `main` | release | Branch a release is cut from. Here this is the `on: push: branches:` list |

## Secrets

| Secret | Required | Purpose |
|---|---|---|
| `RELEASE_TOKEN` | **No**, if the built-in token can write | Token used to create the release and upload assets. Falls back to the built-in `GITHUB_TOKEN` Forgejo provides. Set it explicitly when that token is read-only on your instance, or when publishing to another repository. Needs `write:repository` scope |

No secret is needed for validation. `claude plugin validate` runs entirely
locally — no API key, no login, no network call to Anthropic.

## Releasing

The tag is the gate. `release.yml` publishes `v<version>` where `<version>` is
the root `version` in `.claude-plugin/marketplace.json`. If that tag already
exists the run is a clean no-op, so **a release is cut exactly when that
version is bumped** — ordinary pushes to `main` publish nothing.
