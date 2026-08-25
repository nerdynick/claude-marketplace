# CLAUDE.md

## Repository purpose

A reusable **template** for a Claude Code plugin marketplace: the manifest skeleton, the
packaging Makefile, the validation scripts, and the GitHub Actions that validate on PR and cut a
release on push to `main`. Downstream repos (e.g. `claude-skills`) are filled-in copies of this.

`.claude-plugin/marketplace.json` still carries `<placeholder>` values — that is the intended
starting state, and `make validate` deliberately tolerates an empty `plugins` array so an
untouched template passes CI.

## Project structure

- `.claude-plugin/marketplace.json` — the catalog Claude Code actually loads, by exact filename. Strict JSON; a comment is a parse error
- `.claude-plugin/marketplace.reference.jsonc` — annotated field-by-field reference. Documentation only, never loaded. Keep it in sync when marketplace schema knowledge changes
- `skills/` — standalone skills, one directory each
- `plugins/` — plugins, one directory each
- `scripts/check-marketplace-coverage.py` — filesystem cross-check the manifest validator can't do
- `scripts/prepare-release.py` — stages built archives for a GitHub release
- `Makefile` — discovers packages by glob, so adding a package needs no Makefile change
- `dist/` — generated archives (gitignored)

## Commands

- `make list` — show discovered skills and plugins
- `make validate` — everything: `validate-manifests` + `validate-coverage`
- `make validate-manifests` — `claude plugin validate --strict` on the marketplace and each plugin
- `make validate-coverage` — every package on disk is registered, and every `source` path exists
- `make package-all` — build all archives under `dist/`
- `make clean` — remove `dist/`

CI runs the same Makefile targets, so `make validate` locally is exactly what the PR check runs.

## Versioning and releases

Two levels, and a release asset name carries both:

- The **marketplace version** (root `version` in `marketplace.json`) is the release identity, tagged `v<version>`. The tag is the gate — a release is cut exactly when this is bumped, and a push whose version is already released is a no-op
- Each **package's own version** (`version` in a plugin's `plugin.json`) identifies the package within that release

Don't put `version` on a marketplace *entry* — it pins the entry, so installed users stop
receiving updates until someone bumps it. A plugin's own `plugin.json` is where its version
belongs, and it wins at install time.

## Skill frontmatter rules (`SKILL.md`)

Frontmatter is what makes a skill *findable*. Every rule below has a silent failure mode — a
broken or oversized skill throws no error, it just never fires. `claude plugin validate` catches
only a subset (noted per rule), so these are enforced by review, not tooling.

### Recognized fields

| Field | Type | Constraints |
|---|---|---|
| `name` | string | lowercase letters, digits, hyphens only; **≤64 chars**; must equal the directory name for a standalone skill |
| `description` | string | **≤1024 characters — hard limit** |
| `allowed-tools` / `disallowed-tools` | string or array of strings | array entries must all be strings |
| `shell` | string | exactly `bash` or `powershell`; nothing else |
| `argument-hint`, `when_to_use`, `disable-model-invocation`, `user-invocable`, `hooks` | — | recognized by the loader |

Unrecognized keys are **ignored, not rejected** — a typo'd key fails silently and forever.

`name` is technically optional, but omit it and Claude Code falls back to the install directory
name, which for a marketplace install is a **version string that changes on every update**. Always
set it explicitly.

### `description` must be ≤1024 characters

The hard per-skill cap. **Nothing in `make validate` or `claude plugin validate` checks it** — the
limit surfaces as an alert on the surfaces that load the skill, so a regression ships clean.
Measure it, don't eyeball it:

```bash
ruby -ryaml -e 'Dir.glob("**/SKILL.md").each{|f|
  y=YAML.safe_load(File.read(f).match(/\A---\n(.*?)\n---\n/m)[1]) rescue (puts "PARSE FAIL #{f}"; next)
  d=y["description"].to_s; puts format("%-4s %5d  %s", d.length>1024 ? "FAIL" : "ok", d.length, f)}'
```

When trimming to fit, cut redundant near-duplicate trigger phrases first — `"case study"` already
covers `"case studies"`, and plural/singular pairs are pure overhead. Cut prose that restates the
skill body second. Keep the distinct trigger vocabulary.

### Always write `description` as a folded block scalar (`>-`)

A long unquoted one-line `description:` is a plain YAML scalar, and it breaks the moment the text
contains `: ` (colon-space) or ` #`. That is a *parse* failure, and the consequence is severe:

> YAML frontmatter failed to parse … At runtime this skill loads with empty metadata
> (**all frontmatter fields silently dropped**).

No name, no description, no routing — the skill is invisible. This has already happened for real
in a sibling skills repo, where a description reading `…the three content types: general company
pages` silently disabled the skill it belonged to.

Use a folded block scalar for every description, wrapped at ~92 columns with a 2-space indent.
Inside a block scalar, colons and `#` are literal text, so the failure mode disappears:

```yaml
---
name: my-skill
description: >-
  Does the thing. Use when the user wants the thing, including cases like this: a colon here
  is safe because a folded scalar takes everything literally and joins these lines with single
  spaces. Trigger on "the thing", "do the thing".
---
```

`claude plugin validate <plugin-dir>` **does** catch a parse failure — but it reports the plugin,
not the file. Bisect with the ruby snippet above. Note it will not accept a path to a nested skill
directory or a `SKILL.md` directly; point it at the plugin root.

### Descriptions share one context budget

Every loaded skill's description sits in the prompt together, against a **combined budget**. Over
budget, Claude Code degrades — truncating descriptions, dropping them for less-used skills, or
falling back to names-only — and warns `Skill listing over budget: N skills, X chars > Y budget`.

So a bloated description isn't just that skill's problem; it costs every other skill's
discoverability. Treat 1024 as the ceiling, not the target. `/skill-doctor` shows which loaded
skills are unused and burning context.

### `description` is routing copy, not catalogue copy

Two different descriptions exist for a package and they must not be interchanged:

- **`SKILL.md` `description:`** — written for the *model*. Third person, dense with trigger words
  and phrases someone would actually type. States what the skill does *and* when to reach for it.
  Long and specific beats elegant.
- **`marketplace.json` `description`** — short human catalogue copy, one sentence.

Don't paste one into the other.

### What the validator does and does not check

**Checks:** frontmatter block present; YAML parses; frontmatter is a mapping (not a list or
scalar); `description` is a string; `name` is a string; `allowed-tools` is a string or array of
strings; `shell` is `bash` or `powershell`.

**Does not check:** the 1024-character limit, the combined budget, `name` ≤64 chars, `name`
matching the directory, or whether the description is any good. Those stay human — see the TODO
in the `claude-marketplace` repo for folding them into a validation action.

## TODO

Open work for this template is tracked in [TODO.md](TODO.md) — currently a `make validate-skills`
target to mechanically enforce the frontmatter rules above.
