# claude-marketplace

A reusable **template** for a Claude Code plugin marketplace: the manifest
skeleton, the packaging Makefile, the validation scripts, the pre-commit hook,
and CI for three different git hosts.

Clone it, fill in `.claude-plugin/marketplace.json`, drop packages into
`skills/` and `plugins/`, and you have a working marketplace with its
guardrails already in place.

## What a marketplace is

A Claude Code **plugin marketplace** is a git repository with a
`.claude-plugin/marketplace.json` catalog at its root. Users add it once and
install individual packages from it:

```
/plugin marketplace add <owner>/<repo>
/plugin install <package>@<marketplace-name>
```

Publishing is `git push`. There is no build step and nothing to upload —
Claude Code reads the catalog from the default branch and copies each installed
package into a local cache.

Two kinds of package live in such a repo, and the difference is a hard ceiling,
not a preference:

| | Standalone skill | Plugin |
|---|---|---|
| Shape | one directory with a `SKILL.md` | `.claude-plugin/plugin.json` plus `skills/`, `agents/`, `hooks/`, `.mcp.json` |
| Lives in | `skills/` | `plugins/` |
| Claude Code | ✅ | ✅ |
| claude.ai | ✅ (zip upload) | ❌ |
| Claude for Microsoft 365 | ✅ (folder drop) | ❌ |
| Can ship MCP servers or hooks | ❌ | ✅ |

A capability needed on every surface has to exist as a standalone skill. There
is no single artifact that covers all of them.

## Starting from this template

1. **Fill in the catalog.** `.claude-plugin/marketplace.json` ships with
   `<placeholder>` values. Replace `name`, `description` and `owner`. The
   annotated field-by-field reference is
   `.claude-plugin/marketplace.reference.jsonc` — documentation only, never
   loaded.
2. **Pick a CI collection.** Three are included and they run identical checks.
   Keep the one matching your host and delete the others:
   - [`.github/workflows/`](.github/workflows/README.md) — GitHub Actions
   - [`.forgejo/workflows/`](.forgejo/workflows/README.md) — Forgejo, Codeberg, Gitea
   - [`.gitlab/ci/`](.gitlab/ci/README.md) — GitLab CI (via `.gitlab-ci.yml`)
3. **Choose your settings.** Three optional ones, below.
4. **Install the hook.** `make install-hooks` — see below.
5. **Add packages** under `skills/` or `plugins/`, register each in the
   catalog, and run `make validate`.

An untouched template passes validation on purpose, so CI is green from the
first commit.

### Repository settings

Each defaults to the template's behaviour; change it once, in one place, and the
hook, `make validate` and CI all follow.

| Setting | Where | Default | Change it to |
|---|---|---|---|
| `NAME_PREFIX` | top of the `Makefile` | empty (no check) | a namespace such as `acme-`, to fail any skill, plugin or catalog entry whose name doesn't start with it |
| `AGENT_DOCS_SOURCE` / `AGENT_DOCS_MIRROR` | top of the `Makefile` | `CLAUDE.md` / `AGENTS.md` | `AGENTS.md` / `CLAUDE.md` if your contributors mostly use Copilot, Codex or another agent that reads `AGENTS.md`. Swap the real file and the symlink to match |
| `ASSET_MARKETPLACE_SUFFIX` | `env:` / `variables:` of your CI collection's release workflow | `true` | `false` to name release assets `<package>-<version>.zip`, without `-mp<marketplace version>` |

A prefix is worth setting as soon as people outside your team might add your
marketplace: package names share one install namespace across every
marketplace a user has added, so a bare `budget-review` collides sooner or
later.

To swap the agent docs:

```
git mv CLAUDE.md AGENTS.md.tmp && rm -f AGENTS.md && git mv AGENTS.md.tmp AGENTS.md
ln -s AGENTS.md CLAUDE.md && git add CLAUDE.md
```

then set the two Makefile values and run `make validate-agent-docs`.

## The guardrails, and why they exist

Everything a skill gets wrong fails **silently**. An over-long description, a
frontmatter block that doesn't parse, a package nobody catalogued — none of
these raise an error. The skill simply never fires, and nobody finds out for
weeks.

That is the entire reason this repository carries validation at all:

| Check | Catches |
|---|---|
| `make validate-skills` | `description` over 1024 characters; frontmatter that doesn't parse; a missing, malformed, or directory-mismatched `name`; a `SKILL.md` past 500 lines |
| `make validate-coverage` | a package on disk that nobody registered; a `source` that points nowhere, escapes the root, or isn't loadable; an entry name that disagrees with the name on disk; a reserved marketplace name |
| `make validate-manifests` | manifest shape, via `claude plugin validate --strict` |
| `make validate-skills`, `make validate-coverage` | with `NAME_PREFIX` set, a skill, plugin or catalog entry outside the namespace |
| `make validate-agent-docs` | the mirror (`AGENTS.md` by default) drifting away from its source |
| `make test` | a checker that has stopped catching anything |

They run in three places, deliberately overlapping: the **pre-commit hook**
(fast, local, bypassable), **CI on every pull request**, and **CI again on
release**.

## Commands

| Command | Does |
|---|---|
| `make list` | Show discovered skills and plugins |
| `make validate` | Every check below, in one go |
| `make validate-manifests` | `claude plugin validate --strict` on the marketplace and each plugin |
| `make validate-coverage` | Every package registered, every `source` resolvable |
| `make validate-skills` | `SKILL.md` frontmatter, description length, line count, naming |
| `make validate-agent-docs` | The agent-docs mirror still matches its source |
| `make test` | Unit tests for the validation scripts |
| `make install-hooks` | Point `core.hooksPath` at `scripts/hooks/` |
| `make uninstall-hooks` | Unset it again |
| `make package-all` | Build archives under `dist/` |
| `make clean` | Remove `dist/` |

CI runs the same targets, so `make validate` locally is exactly what the PR
check runs.

### The pre-commit hook

```
make install-hooks
```

This sets `core.hooksPath` to the tracked `scripts/hooks/` directory rather
than copying anything into `.git/hooks`, so the hook updates with the
repository instead of going stale. It runs the same `make` targets as CI, so it
honours the repository settings above, plus
`claude plugin validate` when the CLI is on `PATH`, and takes well under a
second.

Bypass with `git commit --no-verify`, or `SKIP_SKILL_CHECKS=1` to skip just
this hook. CI runs the same checks either way.

## Documentation

[`docs/`](docs/README.md) is a ready-made documentation set for a
marketplace's users and contributors, meant to be copied into each marketplace
built from this template:

- **AI basics**: what agents, skills, plugins, MCP and A2A are, for people new
  to AI
- **Getting started**: install guides for Claude, ChatGPT, Genie and Copilot,
  covering desktop apps, the web, the marketplace and manual ZIP installs
- **Developer guide**: how the marketplace works, how to write a skill (every
  enforced rule and why), and a comparison of what works in which agent
- **Contributing**: the short checklist

The vendor facts were researched against official documentation and are dated.
[`docs/template-notes.md`](docs/template-notes.md) explains how to adopt the
docs: the placeholders to fill in, the facts to re-check, and the limits that
apply on hosts other than GitHub.

## Repository layout

```
.claude-plugin/
  marketplace.json              # the catalog Claude Code loads, by exact filename
  marketplace.reference.jsonc   # annotated reference; documentation only
.github/workflows/              # CI collection — GitHub Actions
.forgejo/workflows/             # CI collection — Forgejo / Codeberg / Gitea
.gitlab/ci/                     # CI collection — GitLab (entry: .gitlab-ci.yml)
scripts/
  check-skill-frontmatter.py    # SKILL.md frontmatter, length, naming
  check-marketplace-coverage.py # catalog <-> filesystem cross-check
  check-agent-docs.py           # AGENTS.md mirrors CLAUDE.md
  prepare-release.py            # stages built archives for a release
  hooks/pre-commit              # the hook make install-hooks points at
tests/                          # unit tests for the scripts above
skills/                         # standalone skills, one directory each
plugins/                        # plugins, one directory each
docs/                           # generic documentation to copy downstream
dist/                           # generated archives (gitignored)
```

## Versioning and releases

Two levels, and a release asset name carries both:

- The **marketplace version** — root `version` in `marketplace.json` — is the
  release identity, published as tag `v<version>`.
- Each **package's own version** — `version` in a plugin's `plugin.json` —
  identifies the package within that release.

So `demo-0.2.0-mp0.4.0.zip` is v0.2.0 of that plugin as shipped in marketplace
release v0.4.0.

To name assets after the package alone (`demo-0.2.0.zip`), set
`ASSET_MARKETPLACE_SUFFIX: "false"` in your host's release workflow; see
[Repository settings](#repository-settings).

**The tag is the gate.** A release is cut exactly when the marketplace version
is bumped; a push whose version is already released is a clean no-op.

Archives exist for surfaces git cannot reach — uploading a standalone skill to
claude.ai, for instance. Claude Code users install over git and never touch
them.

## Working with an assistant

`CLAUDE.md` holds the rules an AI assistant should follow in this repository,
and `AGENTS.md` is a symlink to it so assistants that look for the other name
find the same content. Both defer to this README for background and scope.
A repository can make `AGENTS.md` the real file instead; see
[Repository settings](#repository-settings).

If you build a marketplace from this template, the generic half of `CLAUDE.md`
is marked with `<!-- BEGIN SHARED -->` / `<!-- END SHARED -->`. That span is
meant to be copied forward verbatim when the template changes; everything
outside it is yours.

## License

See the license declared in your own copy. Packages in a marketplace built from
this template declare their own license in each package manifest.
