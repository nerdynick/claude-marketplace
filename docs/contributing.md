# Contributing a package

How to add a skill or plugin to this marketplace, check it, and get it
released. Installing packages is covered in [Getting started](getting-started/README.md),
and the ideas behind them in [AI basics](common/README.md).

This page is the short checklist. The [developer guide](developers/README.md)
explains the detail behind it:
[how the marketplace works](developers/marketplace.md), including shipping an
MCP server, and [writing a skill](developers/writing-skills.md), including the
reason for every rule the checks enforce.

## Before you start

```
make install-hooks
```

Run this once per clone. It installs the pre-commit hook, which runs the same
checks as CI before every commit.

You need Python 3 for the checks and, for `make validate-manifests`, the
[Claude Code](https://code.claude.com) CLI on your `PATH`.

## Naming

**Give every package and every skill a shared prefix, such as
`example-<something>`.** That covers standalone skills, plugins, and each
skill inside a plugin. Users may add several marketplaces, and the prefix
stops our names from colliding with anyone else's. Set the prefix as
`NAME_PREFIX` at the top of the `Makefile` and `make validate` (and the
pre-commit hook, and CI) fails any name without it. The template leaves it
empty, so nothing is checked until you choose one; replace `example-`
throughout these docs with it at the same time.

The name must also be lowercase letters, digits and single hyphens, and must
match its directory exactly. The skill `example-budget-review` lives in
`skills/example-budget-review/SKILL.md`.

## Adding a package

1. **Pick the kind.** A **standalone skill** works in every agent. A
   **plugin** can also ship MCP servers, hooks, and sub-agents, but only
   Claude, ChatGPT and Codex, and GitHub Copilot (CLI and VS Code) can install
   it whole, and not every agent honors every part. If a capability should
   reach Genie, Microsoft 365 Copilot, or Visual Studio users, make it a skill,
   or make sure the skills inside the plugin stand on their own. Check
   [what works in which agent](developers/agent-support.md) before relying on
   any feature beyond plain skills.
2. **Create it** under `skills/example-<name>/` or `plugins/example-<name>/`.
3. **Register it** in [`.claude-plugin/marketplace.json`](../.claude-plugin/marketplace.json).
   The annotated field-by-field reference is
   [`.claude-plugin/marketplace.reference.jsonc`](../.claude-plugin/marketplace.reference.jsonc).
   It's documentation only and never loaded.
4. **Version it.** Give a plugin a `version` in its own
   `.claude-plugin/plugin.json`, and bump it on every change you publish.
5. **Run `make validate`**, then open a pull request. CI runs the same checks.

## Writing a good `SKILL.md`

The frontmatter decides whether a skill ever gets used. Every mistake here
fails **silently**: the skill loads with no metadata, or never triggers, and
nothing reports an error. [Writing a skill](developers/writing-skills.md) has
the full rules and the reasons for them. The short version:

- Write `description` as a folded block scalar (`description: >-`), so a
  colon in the text can't break the YAML.
- Keep `description` under 1024 characters. Write it for the model: what
  the skill does, when to use it, and the phrases a person would actually
  type.
- Keep `SKILL.md` under 500 lines. Move long reference material into a
  `references/` folder next to it.

## The checks

| Check | Catches |
|---|---|
| `make validate-skills` | `description` over 1024 characters; frontmatter that doesn't parse; a missing, malformed, or directory-mismatched `name`; a `SKILL.md` past 500 lines |
| `make validate-coverage` | a package on disk that nobody registered; a `source` that points nowhere, escapes the root, or isn't loadable; a reserved marketplace name |
| `make validate-manifests` | manifest shape, via `claude plugin validate --strict` |
| `make validate-agent-docs` | `AGENTS.md` drifting away from `CLAUDE.md` (or the other way round, if your repository made `AGENTS.md` the source) |
| `make test` | a checker that has stopped catching anything |

They run in three places: the **pre-commit hook** (local, and can be bypassed
with `git commit --no-verify`), **CI on every pull request**, and **CI again
on push to `main`**.

## Commands

| Command | Does |
|---|---|
| `make list` | Show discovered skills and plugins |
| `make validate` | Every check above, in one go |
| `make test` | Unit tests for the validation scripts |
| `make install-hooks` / `make uninstall-hooks` | Install or remove the pre-commit hook |
| `make package-all` | Build archives under `dist/` |
| `make clean` | Remove `dist/` |

## Releases

Merging to `main` publishes your package to the marketplace straight away.
Users who installed through a marketplace pick it up on their next update.

The ZIP downloads on the
[Releases page](https://github.com/<owner>/<repo>/releases) are
cut separately, for manual installs:

- A release is published when the root `version` in `marketplace.json` is
  bumped. It's tagged `v<version>`. A push that doesn't bump the version
  publishes nothing.
- Each release attaches one ZIP per package, named
  `<package>-<package version>-mp<marketplace version>.zip`, e.g.
  `example-budget-review-1.2.0-mp0.4.0.zip`. Setting
  `ASSET_MARKETPLACE_SUFFIX: "false"` in the release workflow drops the
  `-mp<marketplace version>` part.

So to ship a new manual-install build, bump the package's own version and
the marketplace version in the same pull request.

The workflows behind this, and their settings, are described in
[`.github/workflows/README.md`](../.github/workflows/README.md).

## Repository layout

```
.claude-plugin/
  marketplace.json              # the catalog agents load, by exact filename
  marketplace.reference.jsonc   # annotated reference; documentation only
.github/workflows/              # CI: PR validation and releases (or .gitlab/, .forgejo/)
docs/
  common/                       # AI basics: agents, skills, plugins, MCP, A2A
  developers/                   # developer guide: marketplace internals, writing skills
  getting-started/              # install guides, one per agent
  images/                       # screenshots for the guides
  contributing.md               # this file
scripts/
  check-skill-frontmatter.py    # SKILL.md frontmatter, length, naming
  check-marketplace-coverage.py # catalog <-> filesystem cross-check
  check-agent-docs.py           # the agent-docs symlink mirrors its source
  prepare-release.py            # stages built archives for a release
  hooks/pre-commit              # the hook make install-hooks points at
tests/                          # unit tests for the scripts above
skills/                         # standalone skills, one directory each
plugins/                        # plugins, one directory each
dist/                           # generated archives (gitignored)
```
