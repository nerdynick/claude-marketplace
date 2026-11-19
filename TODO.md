# TODO

## Done — skill-frontmatter validation

The validation action this file used to describe now exists:

- `scripts/check-skill-frontmatter.py`, wired to `make validate-skills`
- `scripts/check-agent-docs.py`, wired to `make validate-agent-docs`
- `scripts/check-marketplace-coverage.py` extended to a superset of the checks
  that were previously spread across two repos' validators
- `scripts/hooks/pre-commit`, installed with `make install-hooks`
- `tests/`, run by `make test` in every CI collection

Both failure modes it was written for are covered: a `description` over 1024
characters, and frontmatter that doesn't parse. So are the `name` rules and the
500-line cap.

## Open

### Verify the combined description budget

`check-skill-frontmatter.py` warns when the summed description length passes
**12,000 characters**. That number is a placeholder — the real budget is
whatever Claude Code enforces when it emits
`Skill listing over budget: N skills, X chars > Y budget`, and nobody has read
`Y` off a real session.

Capture that warning with a deliberately oversized skill set, read the actual
ceiling, and replace the constant. Until then the warning is directionally
useful and numerically wrong, which is worth fixing before anyone trusts it.

### Keep the shared CLAUDE.md block syncable

The generic half of `CLAUDE.md` is delimited by
`<!-- BEGIN SHARED: claude-marketplace -->` / `<!-- END SHARED -->` and copied
by hand into each downstream repo. `check-agent-docs.py` verifies the markers
are present and balanced, but nothing verifies the *contents* match the
template — there is no cross-repo reference to compare against.

Options, roughly in order of effort: publish the block's hash in this repo and
have downstream repos assert it; ship the block as a file that downstream repos
vendor and `include`-style concatenate at validate time; or leave it manual and
accept the drift. Decide before a third downstream repo exists.

### Decide whether `make validate` should run `--strict`

`check-skill-frontmatter.py` supports `--strict` (warnings become errors) and
nothing uses it. A near-limit description or a plain-scalar style warning is
exactly the kind of thing that gets ignored forever when it never fails a
build. Consider turning it on for CI while leaving the pre-commit hook lenient.
