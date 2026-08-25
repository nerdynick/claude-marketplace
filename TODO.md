# TODO

## Add a skill-frontmatter validation action

**Why.** Nothing in the current validation suite looks at a `SKILL.md`. `claude plugin validate
--strict` checks manifest *shape* and will report a YAML parse failure, but it never checks a
description's length, and it reports failures against the *plugin*, not the offending file.
`check-marketplace-coverage.py` only cross-checks paths. So the two failure modes that actually
bite ship clean through CI:

1. **`description` over 1024 characters.** The hard per-skill cap. Surfaces as an alert on the
   surfaces that load the skill — long after the commit. Already hit two skills in the
   `psyncopate/claude-skills` repo (`psyncopate-databricks-portal-access` at 1054,
   `psyncopate-customer-stories` at 1387).
2. **Frontmatter that doesn't parse as YAML.** A long unquoted one-line `description:` breaks the
   moment it contains `: ` (colon-space) or ` #`. The skill then loads with *empty metadata — all
   frontmatter fields silently dropped* — so it never fires and never errors. Already hit
   `psyncopate-website-copy`, where `…three content types: general company pages` silently
   disabled the whole skill.

Both are mechanical. Neither should be caught by a human.

**Shape.** Follow the existing `validate-coverage` pattern exactly — a dependency-free stdlib
Python script in `scripts/`, wired to a Makefile target, called from `validate.yml`, emitting
`::error file=…::` annotations under `GITHUB_ACTIONS` so failures land on the PR diff.

- `scripts/check-skill-frontmatter.py`
- `make validate-skills`, added to the `validate` target's prerequisites
- a "Validate skill frontmatter" step in `.github/workflows/validate.yml`

Walk every `SKILL.md` under both `skills/` and `plugins/` (plugins nest theirs at
`plugins/<name>/skills/<skill>/SKILL.md`).

**Note on the YAML dependency.** The repo is currently stdlib-only, and PyYAML is not in the
standard library. Either `pip install pyyaml` in the CI step (and document the local
prerequisite), or hand-roll a check narrow enough to catch the real failure mode — a plain scalar
on the `description:` line containing `: ` or ` #`. Prefer a real parser; the point of the check is
to agree with the loader, and a hand-rolled approximation will drift.

### Checks to implement

Errors — fail the build:

| Check | Rule |
|---|---|
| frontmatter present | a `---` delimited block at the very top of the file |
| frontmatter parses | valid YAML, and a **mapping** (not a list or a bare scalar) |
| `description` present | required |
| `description` type | must be a string |
| `description` length | **≤ 1024 characters**, measured on the *parsed* value, not the raw source lines |
| `name` present | required in practice — omit it and Claude Code falls back to the install directory name, which for a marketplace install is a version string that changes on every update |
| `name` type | must be a string |
| `name` charset | lowercase letters, digits, hyphens only — `^[a-z0-9]+(-[a-z0-9]+)*$` |
| `name` length | ≤ 64 characters |
| `name` matches directory | for a standalone skill under `skills/`, `name` must equal its directory name |
| `allowed-tools` / `disallowed-tools` | string, or an array whose entries are all strings |
| `shell` | if present, exactly `bash` or `powershell` |

Warnings — report, don't fail:

| Check | Rule |
|---|---|
| unrecognized keys | the loader **ignores** unknown keys rather than rejecting them, so a typo'd key fails silently forever. Warn against the known set: `name`, `description`, `allowed-tools`, `disallowed-tools`, `shell`, `argument-hint`, `when_to_use`, `disable-model-invocation`, `user-invocable`, `hooks` |
| `description` written as a plain scalar | folded block scalars (`>-`) are immune to the colon-space failure mode; a one-line plain `description:` is a latent break. Warn so it gets converted before someone edits in a colon |
| `description` approaching the cap | flag above ~950 characters, so a small edit doesn't tip it over |
| combined description budget | every loaded description shares one context budget; over it, Claude Code truncates descriptions, drops them for less-used skills, or degrades to names-only. Sum the descriptions per plugin and warn on an aggregate ceiling |

### Not in scope

Whether a description is *good* — accurate, well-triggered, routing-friendly — stays human. The
check enforces the mechanical limits only.
