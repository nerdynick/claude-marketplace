# GitLab CI collection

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

## Files here

| File | Stage | Does |
|---|---|---|
| `validate.yml` | `validate` | The whole check suite. Runs on merge requests and on the release branch |
| `release.yml` | `build`, `release` | Packages the archives, uploads them to the Generic Package Registry, creates the release |

`.gitlab-ci.yml` at the repository root is a thin entry point: it declares the
stages, sets the variables below, and `include:`s both files. GitLab requires
that filename at the root, which is why the collection itself lives here.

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

Set in `.gitlab-ci.yml` at the repository root. Override per-project under
**Settings → CI/CD → Variables**.

| Variable | Default | Used by | Purpose |
|---|---|---|---|
| `NODE_VERSION` | `22` | validate, build | Tag of the `node:` image, which also provides npm for the Claude Code CLI |
| `PYTHON_VERSION` | `3.12` | — | Declared for parity with the other collections; the Debian-based `node:` image supplies python3 |
| `CLAUDE_CLI_PACKAGE` | `@anthropic-ai/claude-code` | validate | npm package providing `claude plugin validate` |
| `DIST_DIR` | `dist` | build, release | Where `make package-all` writes archives |
| `ASSET_MARKETPLACE_SUFFIX` | `true` | release | `false` names release assets `<package>-<version>.zip` instead of `<package>-<version>-mp<marketplace version>.zip` |
| `RELEASE_BRANCH` | `main` | validate, build, release | Branch a release is cut from. Every `rules:` clause tests against it |

## Secrets

| Secret | Required | Purpose |
|---|---|---|
| `RELEASE_TOKEN` | **Yes** | Project or group access token with `api` scope, added as a **masked** CI/CD variable. GitLab's Releases API does **not** accept `CI_JOB_TOKEN` for creating a release, so unlike GitHub and Forgejo there is no built-in fallback — without it the release job fails with an explicit message |
| `CI_JOB_TOKEN` | built in | Uploads the archives to the Generic Package Registry. Nothing to configure |

No secret is needed for validation. `claude plugin validate` runs entirely
locally — no API key, no login, no network call to Anthropic.

## Where the archives go

GitLab releases attach *links*, not files, so `release.yml` does it in two
steps: each archive is `PUT` to the project's **Generic Package Registry** at
`<package registry>/<project>/<version>/<file>.zip`, and the release is then
created with an asset link per file. The packages outlive the job artifacts,
which expire.

## Releasing

The tag is the gate. The release job publishes `v<version>` where `<version>`
is the root `version` in `.claude-plugin/marketplace.json`. If that tag already
exists the job exits cleanly, so **a release is cut exactly when that version
is bumped** — ordinary pushes to the release branch publish nothing.
