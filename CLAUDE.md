# CLAUDE.md

Rules for working in this repository. **[`README.md`](README.md) is the
background** — what a marketplace is, what this template gives you, how to
start from it, and how releases work. This file does not repeat any of that.

## Repository purpose

A reusable **template** for a Claude Code plugin marketplace. Downstream repos
are filled-in copies of this one, so a change here is a change every one of
them will eventually adopt — prefer generic over clever.

`.claude-plugin/marketplace.json` still carries `<placeholder>` values. That is
the intended starting state: `make validate` deliberately tolerates an
unfilled template so CI is green from the first commit, and starts enforcing
the moment a real package is registered.

## Project structure

- `.claude-plugin/marketplace.json` — the catalog Claude Code loads, by exact filename. Strict JSON; a comment is a parse error
- `.claude-plugin/marketplace.reference.jsonc` — annotated field-by-field reference. Documentation only, never loaded. Keep it in sync when marketplace schema knowledge changes
- `skills/` — standalone skills, one directory each
- `plugins/` — plugins, one directory each
- `scripts/` — the validation scripts, the release stager, and `hooks/pre-commit`
- `tests/` — unit tests for those scripts
- `Makefile` — discovers packages by glob, so adding a package needs no Makefile change
- `docs/` — a generic documentation set to copy into each downstream marketplace, indexed by `docs/README.md`:
  - `common/` — AI basics for newcomers: what agents, skills, plugins, MCP and A2A are
  - `getting-started/` — install guides, one per agent (Claude, ChatGPT, Genie, Copilot), plus an overview
  - `developers/` — developer onboarding: how the marketplace works, writing a skill (every enforced rule and its reason), and what works in which agent
  - `images/` — screenshots for the guides, one folder per agent, and how to make them
  - `contributing.md` — the short contributor checklist
  - `template-notes.md` — how to adopt the docs downstream; template-only
- `dist/` — generated archives (gitignored)

<!-- BEGIN SHARED: claude-marketplace -->
<!--                                                                          -->
<!-- Generic marketplace-repo rules. This span is maintained in the           -->
<!-- claude-marketplace template and copied VERBATIM into every repo built    -->
<!-- from it. Edit it there first, then copy the whole span forward.          -->
<!-- Anything repo-specific belongs OUTSIDE the markers.                      -->
<!--                                                                          -->

## Repository settings

A few behaviours are per-repository settings, each with one home, so the hook,
`make validate` and CI always agree. `README.md` ("Repository settings")
explains each one.

- `NAME_PREFIX` (`Makefile`) — when set, every skill, plugin and catalog entry
  name must start with it.
- `AGENT_DOCS_SOURCE` / `AGENT_DOCS_MIRROR` (`Makefile`) — which agent-docs file
  is real and which is the symlink.
- `ASSET_MARKETPLACE_SUFFIX` (release workflow `env:` / `variables:`) — whether
  release assets carry `-mp<marketplace version>`.

Change a setting in its home, never by editing a script's defaults or calling a
script directly with different flags: the hook and CI go through the `Makefile`
and the workflows, so anything else drifts from them.

## AGENTS.md and CLAUDE.md

One of these is the source of truth and the other is a **symlink** to it, so an
assistant looking for either filename reads the same bytes and the two can
never drift. By default `CLAUDE.md` is the source and `AGENTS.md` the symlink;
a repository whose contributors mostly use Copilot, Codex or another agent that
reads `AGENTS.md` may swap them, and records which it chose in
`AGENT_DOCS_SOURCE` / `AGENT_DOCS_MIRROR` at the top of the `Makefile`.

- **Edit the source file** — whichever of the two is not a symlink. Never write
  to the symlink: on a normal checkout you would be writing through it into the
  source anyway, and on one without symlink support you would be forking it.
- `make validate-agent-docs` fails if the symlink is missing, points somewhere
  else, or — where a real file is used instead — has drifted.
- **These two files hold the rules. `README.md` holds the background.** What
  this repository is, what it contains, who it is for, and how to install from
  it live in `README.md` and are deliberately not duplicated here. A change
  that affects both means updating `README.md` for the humans and this file for
  the rules.

## Before you commit

A pre-commit hook runs the checks below and **blocks the commit** on any
failure. Install it once per clone:

```
make install-hooks
```

That points `core.hooksPath` at the tracked `scripts/hooks/` directory, so the
hook updates with the repository rather than going stale as a copy in
`.git/hooks`.

**Satisfy these while writing, rather than discovering them at the hook.**
Every one fails *silently* at runtime — the skill loads with empty metadata, or
never fires, and nothing anywhere reports a problem. That is the whole reason
they are enforced mechanically instead of by review:

| Rule | Enforced by |
|---|---|
| `SKILL.md` `description` is ≤ 1024 characters | `make validate-skills` |
| `SKILL.md` frontmatter parses as YAML and is a mapping | `make validate-skills` |
| `SKILL.md` has a `name`: lowercase letters, digits and hyphens only, ≤ 64 characters | `make validate-skills` |
| `SKILL.md` `name` equals the directory that contains it | `make validate-skills` |
| `SKILL.md` is ≤ 500 lines | `make validate-skills` |
| Every package on disk is registered, and every `source` resolves | `make validate-coverage` |
| Manifests pass `claude plugin validate --strict` | `make validate-manifests` |
| With `NAME_PREFIX` set, every skill, plugin and catalog entry name starts with it | `make validate-skills`, `make validate-coverage` |
| The agent-docs symlink still mirrors its source | `make validate-agent-docs` |

Run `make validate` before committing. It is the same set, plus the warnings
the hook reports but does not block on — a description at 980 characters, a
`SKILL.md` at 470 lines, an unrecognized frontmatter key.

**Bypassing.** `git commit --no-verify`, or `SKIP_SKILL_CHECKS=1 git commit` to
skip only this hook. Both are reasonable for a work-in-progress commit on a
branch. Neither gets anything merged: **CI runs the identical checks**, and
`make test` runs unit tests over the checkers themselves, so a validator that
has quietly stopped catching anything is caught too.

**When a check fails, fix the content — never loosen the check.** These limits
belong to the loader, not to this repository.

## Commands

| Command | Does |
|---|---|
| `make list` | Show discovered skills and plugins |
| `make validate` | Every check below, in one go |
| `make validate-manifests` | `claude plugin validate --strict` on the marketplace and each plugin |
| `make validate-coverage` | Every package registered, every `source` resolvable |
| `make validate-skills` | `SKILL.md` frontmatter, description length, line count, naming |
| `make validate-agent-docs` | The agent-docs symlink still mirrors its source |
| `make test` | Unit tests for the validation scripts |
| `make install-hooks` / `make uninstall-hooks` | Install or remove the pre-commit hook |
| `make package-all` | Build archives under `dist/` |
| `make clean` | Remove `dist/` |

CI runs the same Makefile targets, so `make validate` locally is exactly what
the pull-request check runs.

## Skill frontmatter rules (`SKILL.md`)

Frontmatter is what makes a skill *findable*. Every rule below has a silent
failure mode — a broken or oversized skill throws no error, it just never
fires. Most are now enforced by `make validate-skills`; the ones that aren't
are marked, and stay human.

### Recognized fields

| Field | Type | Constraints |
|---|---|---|
| `name` | string | lowercase letters, digits, hyphens only; **≤64 chars**; must equal the containing directory name |
| `description` | string | **≤1024 characters — hard limit** |
| `allowed-tools` / `disallowed-tools` | string or array of strings | array entries must all be strings |
| `shell` | string | exactly `bash` or `powershell`; nothing else |
| `argument-hint`, `when_to_use`, `disable-model-invocation`, `user-invocable`, `hooks` | — | recognized by the loader |

Unrecognized keys are **ignored, not rejected** — a typo'd key fails silently
and forever. `make validate-skills` warns about any key outside the recognized
set, which is the only way a misspelling ever surfaces.

`name` is technically optional, but omit it and Claude Code falls back to the
install directory name, which for a marketplace install is a **version string
that changes on every update**. Always set it explicitly — the validator
requires it.

### `description` must be ≤1024 characters

The hard per-skill cap. `claude plugin validate` does not check it; the limit
otherwise surfaces as an alert on the surfaces that load the skill, long after
the commit. `make validate-skills` measures the *parsed* value and fails over
the limit, warning from 950 so an ordinary edit doesn't tip it over.

When trimming to fit, cut redundant near-duplicate trigger phrases first —
`"case study"` already covers `"case studies"`, and plural/singular pairs are
pure overhead. Cut prose that restates the skill body second. Keep the distinct
trigger vocabulary.

### Always write `description` as a folded block scalar (`>-`)

A long unquoted one-line `description:` is a plain YAML scalar, and it breaks
the moment the text contains `: ` (colon-space) or ` #`. That is a *parse*
failure, and the consequence is severe:

> YAML frontmatter failed to parse … At runtime this skill loads with empty
> metadata (**all frontmatter fields silently dropped**).

No name, no description, no routing — the skill is invisible. This has already
happened for real: a description reading `…the three content types: general
company pages` silently disabled the skill it belonged to.

Use a folded block scalar for every description, wrapped at ~92 columns with a
2-space indent. Inside a block scalar, colons and `#` are literal text, so the
failure mode disappears:

```yaml
---
name: my-skill
description: >-
  Does the thing. Use when the user wants the thing, including cases like this: a colon here
  is safe because a folded scalar takes everything literally and joins these lines with single
  spaces. Trigger on "the thing", "do the thing".
---
```

`make validate-skills` fails on a plain scalar that already contains one of
those sequences, and warns on any plain scalar at all — a latent break waiting
for the next edit.

### `SKILL.md` must be ≤500 lines

Past roughly 500 lines a skill stops being read well: the body is loaded whole,
so every line costs context on every invocation, and the instructions that
matter get buried among the ones that don't.

**When a file goes over, split it rather than trimming prose.** Move the
longest self-contained sections into their own files under `references/` (or
`assets/`) and leave a one-line pointer plus a short summary in `SKILL.md`.
That is progressive disclosure: the body stays cheap to load and the detail is
still there when it's needed.

Good candidates to extract, in order: long reference tables, worked examples,
per-case playbooks, and setup or environment instructions. A section that reads
as "here is everything about X" is almost always better as `references/x.md`.

Two things to carry with the extraction: fix any "(see X above)"-style
cross-references elsewhere in `SKILL.md` that assumed the content was still
local, and keep a one-line summary at the pointer so the model can tell whether
it needs to open the file at all.

`make validate-skills` fails over 500 lines and warns from 450.

### Descriptions share one context budget

Every loaded skill's description sits in the prompt together, against a
**combined budget**. Over budget, Claude Code degrades — truncating
descriptions, dropping them for less-used skills, or falling back to names-only
— and warns `Skill listing over budget: N skills, X chars > Y budget`.

So a bloated description isn't just that skill's problem; it costs every other
skill's discoverability. Treat 1024 as the ceiling, not the target.
`make validate-skills` reports the combined total and warns past 12,000
characters. `/skill-doctor` shows which loaded skills are unused and burning
context.

### `description` is routing copy, not catalogue copy

Two different descriptions exist for a package and they must not be
interchanged:

- **`SKILL.md` `description:`** — written for the *model*. Third person, dense
  with trigger words and phrases someone would actually type. States what the
  skill does *and* when to reach for it. Long and specific beats elegant.
- **`marketplace.json` `description`** — short human catalogue copy, one
  sentence.

Don't paste one into the other. No validator can tell them apart; this one
stays human.

### What is checked where

| Check | Where |
|---|---|
| frontmatter present, parses, is a mapping | `check-skill-frontmatter.py` |
| `description` present, a string, ≤1024 characters | `check-skill-frontmatter.py` |
| `name` present, a string, ≤64 characters, charset, matches directory | `check-skill-frontmatter.py` |
| file ≤500 lines | `check-skill-frontmatter.py` |
| `allowed-tools` / `disallowed-tools` types, `shell` value | `check-skill-frontmatter.py` |
| unrecognized keys, plain-scalar style, near-limit sizes, combined budget | `check-skill-frontmatter.py` (warnings) |
| package registered, `source` resolvable and loadable, names agree, reserved marketplace name | `check-marketplace-coverage.py` |
| manifest shape | `claude plugin validate --strict` |
| name starts with `NAME_PREFIX`, when one is set | `check-skill-frontmatter.py`, `check-marketplace-coverage.py` |
| the agent-docs mirror matches its source | `check-agent-docs.py` |
| **whether a description is any good** — accurate, well-triggered, routing-friendly | **human review** |

The last row is the point of the other rows: mechanical limits are enforced
mechanically so that review time goes to the part a script cannot judge.
<!-- END SHARED -->

## Versioning and releases

Two levels, and a release asset name carries both:

- The **marketplace version** (root `version` in `marketplace.json`) is the release identity, tagged `v<version>`. The tag is the gate — a release is cut exactly when this is bumped, and a push whose version is already released is a no-op
- Each **package's own version** (`version` in a plugin's `plugin.json`) identifies the package within that release

Don't put `version` on a marketplace *entry* — it pins the entry, so installed
users stop receiving updates until someone bumps it. A plugin's own
`plugin.json` is where its version belongs, and it wins at install time.
`make validate-coverage` warns in both directions.

## Documentation (`docs/`)

`docs/` is the master copy of documentation that downstream marketplaces copy
and fill in, so it took real vendor research to write and should not have to be
redone. Keep it generic.

- **No organization specifics.** Use the placeholders listed in
  `docs/template-notes.md`: `<owner>/<repo>`, `<marketplace-name>`, the
  `example-` package prefix, and "your organization". A downstream repo fills
  them in; the template never does.
- **Describe this template's behaviour.** If you change release asset naming,
  ZIP layout, the checks, or which file is the agent-docs source, update the
  docs that mention it. `docs/template-notes.md` lists where each lives.
- **Backport improvements.** When a downstream marketplace improves a guide or
  re-checks vendor facts, copy the change back here, generalized, so the next
  marketplace starts from it.
- **Audience.** `common/` and `getting-started/` are for people new to AI:
  plain language, no unexplained jargon, short steps. `contributing.md` and
  `developers/` can assume a developer; `developers/` is onboarding, so it
  explains *why* as well as *what*.
- **Every getting-started guide has the same shape:** a table of surfaces with
  *Desktop app*, *Web browser*, *Marketplace* and *Manual (ZIP)* columns; a
  section per product, each with a marketplace install where supported and
  always a manual install from the release ZIPs; then admin notes and
  **References**.
- **Vendor facts go stale.** Check the vendor's current documentation when
  editing, keep each guide's **References** pointing at the pages it was
  checked against, and keep the date at the top of
  `docs/developers/agent-support.md` current. Mark anything the vendor doesn't
  document as ❓, never a guess.
- **The developer guide stays in step with the checks.**
  `docs/developers/writing-skills.md` lists every rule the validators enforce,
  with its reason. Add, remove or change a check and you update it in the same
  change.
- **Pictures.** Click paths are Mermaid diagrams. Quote any label containing
  punctuation, and check each diagram renders. Screenshots go in
  `docs/images/<agent>/`, highlighted as `docs/images/README.md` describes,
  with no account, workspace or personal names visible; until one exists, mark
  its spot with `<!-- screenshot: images/<agent>/<file>.png — what it shows -->`.
  Never hotlink vendor images.

## The three CI collections

This is a template, so the host is unknown. Three collections are maintained in
parallel and run **identical Makefile targets**:

| Host | Collection | Reference |
|---|---|---|
| GitHub | `.github/workflows/` | [README](.github/workflows/README.md) |
| Forgejo / Codeberg / Gitea | `.forgejo/workflows/` | [README](.forgejo/workflows/README.md) |
| GitLab | `.gitlab/ci/` (entry: `.gitlab-ci.yml`) | [README](.gitlab/ci/README.md) |

Rules when touching any of them:

- **Change all three, or none.** A check added to one collection and not the
  others means the template's guarantee — "pick your host, get the same
  checks" — quietly stops being true.
- **Keep variable and secret names identical across collections.**
  `NODE_VERSION`, `PYTHON_VERSION`, `CLAUDE_CLI_PACKAGE`, `DIST_DIR`,
  `ASSET_MARKETPLACE_SUFFIX`, `RELEASE_BRANCH`, and the `RELEASE_TOKEN` secret mean the same thing
  everywhere. Where a host genuinely differs — GitLab's Releases API refuses
  `CI_JOB_TOKEN`, so `RELEASE_TOKEN` is mandatory there — document the
  difference in that collection's README rather than renaming anything.
- **Every variable and secret goes in the collection's `README.md`**, at the
  root of that collection. All three tables are kept in step.
- **Put the logic in the Makefile, not the workflow.** A step that does real
  work in YAML can only be tested by pushing. A step that calls `make x` is
  testable on a laptop.
- Forgejo inlines the validation steps instead of reusing a workflow, and
  creates releases through the API rather than a CLI. Both are noted in its
  README; keep its two files in step with each other.

## TODO

Open work for this template is tracked in [TODO.md](TODO.md).
