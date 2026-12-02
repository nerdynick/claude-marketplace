# Writing a skill

How to write a skill that agents actually use: the file format, the habits that
make a skill work well, and every rule our checks enforce, with the reason for
each one.

If you haven't yet, read [What is a skill?](../common/skills.md) for the idea
and [How the marketplace works](marketplace.md) for where skills fit in this
repository.

**Contents**

- [What a skill is, technically](#what-a-skill-is-technically)
- [How an agent uses a skill](#how-an-agent-uses-a-skill)
- [Your first skill, step by step](#your-first-skill-step-by-step)
- [Writing the description](#writing-the-description)
- [Writing the body](#writing-the-body)
- [Supporting files](#supporting-files)
- [Writing for every agent, not just Claude](#writing-for-every-agent-not-just-claude)
- [Testing a skill](#testing-a-skill)
- [The rules we enforce](#the-rules-we-enforce)
- [When a check fails](#when-a-check-fails)
- [Before you open a pull request](#before-you-open-a-pull-request)
- [References](#references)

## What a skill is, technically

A skill is a **folder** whose name is the skill's name, containing a file
called `SKILL.md`. That file has two parts: YAML **frontmatter** between `---`
lines, and a Markdown **body**.

```
skills/example-budget-review/
  SKILL.md              # required: frontmatter + instructions
  references/           # optional: detail loaded only when needed
    cost-guidelines.md
  scripts/              # optional: code the agent runs rather than reads
    check_totals.py
  assets/               # optional: templates and files the agent copies
    review-template.docx
```

```markdown
---
name: example-budget-review
description: >-
  Reviews a project or program budget against company cost guidelines and flags lines that
  are over benchmark, missing, or miscategorized. Use when someone shares a budget spreadsheet
  or asks to check, review, sanity-check or compare a budget, including "is this budget
  reasonable" and "what's missing from this budget".
---

# Budget review

1. Read the budget. ...
```

The format is the open [Agent Skills](https://agentskills.io) standard, which
is why one folder works in Claude, ChatGPT, Codex, Copilot and Genie.

## How an agent uses a skill

Agents load a skill in three stages, which is called **progressive
disclosure**. Each stage costs context only when it's needed:

```mermaid
flowchart LR
    a["1 Always loaded<br/>name + description<br/>every skill, every session"] -->|"request matches<br/>the description"| b["2 Loaded on use<br/>the SKILL.md body"]
    b -->|"body points to a file<br/>the task needs"| c["3 Loaded on demand<br/>references/, scripts/, assets/"]
```

This has two consequences that shape everything else on this page:

- **The description decides whether the skill is ever used.** It's the only
  part the agent sees until the skill is chosen. A skill with a weak
  description is a skill nobody runs.
- **The body is paid for on every use.** Every line is read every time, so
  anything not needed every time belongs in a supporting file.

## Your first skill, step by step

1. **Create the folder.** The name is `example-` plus a short, specific
   description of the job, in lowercase with hyphens:

   ```
   mkdir -p skills/example-budget-review
   ```

2. **Write `SKILL.md`**, starting from the example above. Set `name` to the
   folder name exactly, and write `description` as a folded block (`>-`).
3. **Register it** in `.claude-plugin/marketplace.json`:

   ```json
   { "name": "example-budget-review", "source": "./skills/example-budget-review",
     "description": "Reviews a project budget against company cost guidelines." }
   ```

4. **Check it:** `make validate`.
5. **Try it** in a real session (see [Testing a skill](#testing-a-skill)), and
   ask the kind of thing a colleague would actually type.
6. **Open a pull request** following [Contributing](../contributing.md).

A skill inside a plugin is the same, except that it lives in
`plugins/example-<plugin>/skills/example-<skill>/` and the plugin's catalog entry
already covers it.

## Writing the description

The description is **routing copy**, written for the model, not for a person
browsing a catalog. The agent reads every installed skill's description and
decides which one fits the request in front of it.

A good description says **what the skill does** and **when to use it**, and
includes the words people actually type:

| | Example |
|---|---|
| ❌ Too vague | `Helps with budgets.` |
| ❌ Catalog copy | `A handy tool for finance teams.` |
| ✅ Routing copy | `Reviews a project or program budget against company cost guidelines and flags lines that are over benchmark, missing, or miscategorized. Use when someone shares a budget spreadsheet or asks to check, review, sanity-check or compare a budget...` |

Habits that help:

- **Write in the third person** ("Reviews…", "Use when…"). The description is
  inserted into the agent's system prompt, and "I can help you" or "You can
  use this" reads oddly there and routes worse.
- **List the trigger phrases**: the verbs, nouns, file types and situations
  that should bring the skill in. Include the casual way people ask, not just
  the formal one.
- **Say what it's not for** when a neighbouring skill could be confused with
  it: "Not for grant budgets; use example-grant-budget for those."
- **Don't repeat yourself.** "budget" already covers "budgets", and synonyms
  that all match anyway waste the shared budget (see
  [rule 9](#9-all-descriptions-together-stay-under-12000-characters-warning)).
- **Keep it separate from the catalog description.** `marketplace.json` gets
  one plain sentence for people. Don't paste one into the other.

## Writing the body

The body is the instructions the agent follows once the skill is chosen.

- **Only write what the agent doesn't already know.** It already knows what a
  budget is and how to read a spreadsheet. It doesn't know your organization's cost
  benchmarks, which categories we use, or how finance wants the review laid
  out. Spend the lines on that.
- **Match how specific you are to how fragile the task is.** For judgment
  calls, describe the goal and let the agent work. For a preferred pattern,
  give a template or an example. For anything that must be exactly right, such
  as a file format or a command sequence, give the exact steps, or a script.
- **Number the steps of a workflow.** For anything with several steps, give a
  checklist the agent can work through and report against.
- **Build in a feedback loop.** "Run the check, fix what it reports, run it
  again" catches mistakes that a single pass misses.
- **Show, don't only tell.** A short example of good output is worth a
  paragraph of description.
- **Use one term per concept.** If it's a "line item" in step 2, don't call it
  a "row" in step 4.
- **Avoid facts that go stale.** "Use the FY27 template" will be wrong next
  year. Point to where the current version lives instead.
- **Use forward slashes in paths** (`references/guide.md`), even for Windows
  users. Every agent understands them.

## Supporting files

Move material out of `SKILL.md` when only some uses need it:

| Folder | For | The agent |
|---|---|---|
| `references/` | Long tables, policies, worked examples, per-case playbooks | Reads the file when the body says the task needs it |
| `scripts/` | Calculations and checks that must be exact | Runs it and reads only the output |
| `assets/` | Templates, logos, starter files | Copies or fills it in |

- **Link every supporting file directly from `SKILL.md`**, with one line saying
  what's in it, such as "`references/cost-guidelines.md`: per-region cost
  benchmarks; read when checking amounts." Agents reliably follow one link,
  and are much less reliable following a link inside a linked file.
- **Give long reference files a table of contents.** Past about 100 lines, a
  contents list at the top lets the agent jump to the part it needs.
- **Make scripts solve the problem, not hand it back.** A script should handle
  its own errors and print a clear result. It shouldn't fail with a stack
  trace and leave the agent to guess. Explain any constant in a comment.
- **Sharing files across skills in a plugin** uses symlinks. See
  [How the marketplace works](marketplace.md#sharing-files-between-skills-in-a-plugin).

## Writing for every agent, not just Claude

Most organizations use more than one agent, and a standalone skill should work
in all of them. [What works in which agent](agent-support.md) has the full
comparison. Things that are fine in Claude Code can break elsewhere:

- **Stick to the standard frontmatter fields** in a standalone skill: `name`,
  `description`, `license`, `compatibility`, `metadata` and `allowed-tools`.
  Claude Code also understands `when_to_use`, `shell`, `hooks` and others, and
  our checks accept them. But Claude's own skill upload rejects any field
  outside the standard set, and other agents may ignore them. Use the extra
  fields only in skills inside a plugin, which only Claude Code-style agents
  install.
- **Keep supporting files small and plain.** Text files only, at most 20
  besides `SKILL.md`, no more than three folders deep, 10 MB in total, and no
  hidden (dot) files. Genie One rejects binary files, and Microsoft 365
  Copilot caps the count and size.
- **Link every supporting file from `SKILL.md`.** VS Code loads only files the
  body links to.
- **Don't use `${CLAUDE_PLUGIN_ROOT}` or other Claude variables** in the body.
  Other agents leave them as literal text. Use paths relative to the skill.
- **Don't assume tools.** Code execution, file access and web access differ
  between agents and settings. If the skill needs one, say so, and say what to
  do without it.
- **Don't put "claude" or "anthropic" in a name.** Claude's API rejects skill
  names that contain either word.
- **Name tools by their full name** when a skill uses an MCP server
  (`example-crm:find_contact`), so the agent can't pick a similarly
  named tool from another server.

## Testing a skill

Validation proves the file is well-formed. Only a real session shows whether
the skill **triggers** and **helps**.

1. **Write the test cases first.** Before writing much of the body, write down
   at least three realistic requests the skill should handle, and one it
   should *not* pick up.
2. **Get a baseline.** Try those requests without the skill. Anything the agent
   already does well doesn't need instructions.
3. **Load the skill and repeat.** Check that it was chosen, and that the result
   is better. Loading a skill locally is covered in
   [Testing locally](marketplace.md#testing-locally).
4. **Try more than one model or agent.** A smaller, faster model may need more
   explicit steps than a larger one. If the skill is meant for Copilot users,
   test it in Copilot.
5. **Watch what the agent reads.** If it keeps opening the same reference
   file, that content probably belongs in the body. If it never opens one, the
   pointer to it is unclear or the file isn't needed.

## The rules we enforce

These are checked by `make validate-skills` and `make validate-coverage`, in
the pre-commit hook, on every pull request, and before every release. Nearly
all of them exist because the failure they prevent is **silent**: the skill
doesn't error, it just never fires, and nobody notices for weeks.

| # | Rule | Fails or warns |
|---|---|---|
| 1 | Frontmatter is present and parses as YAML | Fails |
| 2 | `description` is a folded block scalar (`>-`) | Fails if it already breaks; warns otherwise |
| 3 | `name` is present and is valid | Fails |
| 4 | `name` matches the folder name | Fails |
| 5 | `name` starts with your prefix | Fails once `NAME_PREFIX` is set; off in the template |
| 6 | `description` is present and ≤ 1024 characters | Fails; warns from 950 |
| 7 | `SKILL.md` is ≤ 500 lines | Fails; warns from 450 |
| 8 | Frontmatter fields are recognized | Warns |
| 9 | All descriptions together stay under 12,000 characters | Warns |
| 10 | Field types are right: `allowed-tools`, `shell`, `compatibility` | Fails |
| 11 | Every skill is reachable from the catalog | Fails |

### 1. Frontmatter is present and parses as YAML

**Why:** if the frontmatter can't be parsed, the agent loads the skill with
**no metadata at all**: no name, no description, nothing to route by. There's
no error message; the skill is simply invisible.

### 2. `description` is a folded block scalar (`>-`)

```yaml
description: >-
  Reviews a budget. Use when someone asks things like this: "check my budget". A colon
  here is safe, and so is a # sign.
```

**Why:** a long description written on one line, unquoted, is a "plain
scalar" in YAML, and it breaks the moment the text contains `: ` (a colon and
a space) or ` #`. That's rule 1's failure, triggered by ordinary punctuation
in an ordinary edit. It has happened for real: a description containing
"…the three content types: general company pages" silently disabled its
skill. Inside a folded block, colons and `#` are just text, so the problem
can't occur. The check fails if the text already contains one of those
sequences, and warns on any plain scalar so the next edit can't break it.
Wrap lines at about 92 characters with a two-space indent.

### 3. `name` is present and is valid

Lowercase letters, digits and single hyphens; at most 64 characters.

**Why:** without a `name`, Claude Code names the skill after the folder it was
installed into. For a marketplace install, that folder is a **version
number**, so the skill's name changes on every update and anything that refers
to it breaks. The character and length limits come from the Agent Skills
standard, and agents that enforce them reject the skill on upload.

### 4. `name` matches the folder name

**Why:** the standard requires it, and some agents find skills by folder name
while others use the frontmatter. If the two disagree, the same skill has
different names in different agents, and the catalog check (rule 11) can't
reliably connect entries to skills.

### 5. `name` starts with your prefix

This applies to standalone skills, plugins, skills inside plugins, and catalog
entries. These docs use `example-`. Your marketplace turns the check on by
setting `NAME_PREFIX` at the top of the `Makefile`; after that both
`make validate-skills` and `make validate-coverage` fail any name without it.
Until it's set, reviewers enforce the prefix by hand.

**Why:** people add several marketplaces, and every skill they install shares
one namespace. A bare `budget-review` will eventually collide with someone
else's, and then one of them quietly wins. The prefix also tells a user at a
glance whose skill it is.

### 6. `description` is present and ≤ 1024 characters

**Why:** the description is the only thing that routes requests to the skill;
without one it never fires. 1024 characters is the limit in the Agent Skills
standard and Claude's API. Claude Code allows a little more, but a skill over
1024 gets rejected or cut off on other surfaces, long after it was merged. The
check warns from 950 characters so a small edit doesn't tip it over.

**If you're over:** cut near-duplicate trigger phrases first (plurals,
synonyms that would match anyway), then sentences that repeat the body. Keep
the distinct trigger words.

### 7. `SKILL.md` is ≤ 500 lines

**Why:** the whole body is loaded every time the skill is used. Past about 500
lines, it costs a lot of context on every use, and the instructions that
matter get lost among the ones that don't. 500 lines is also the limit
recommended by the Agent Skills guidance.

**If you're over:** don't cut useful content. **Split it.** Move the longest
self-contained sections (reference tables, worked examples, per-case
playbooks, setup instructions) into `references/`, and leave a one-line
pointer with a short summary. Then fix any "see above" that pointed at the
moved text. The check warns from 450 lines.

### 8. Frontmatter fields are recognized

The check knows the Agent Skills standard fields (`name`, `description`,
`license`, `compatibility`, `metadata`, `allowed-tools`) and the Claude Code
additions (`disallowed-tools`, `shell`, `argument-hint`, `when_to_use`,
`disable-model-invocation`, `user-invocable`, `hooks`, `version`).

**Why:** agents **ignore** fields they don't recognize instead of reporting
them, so a typo like `discription:` or `allowed_tools:` fails silently forever.
This warning is the only way a misspelling ever comes to light. See also
[Writing for every agent](#writing-for-every-agent-not-just-claude) on which
fields to use in a standalone skill.

### 9. All descriptions together stay under 12,000 characters (warning)

**Why:** every installed skill's description sits in the prompt at once,
against a shared budget. Over it, Claude Code starts cutting descriptions
short, dropping them for less-used skills, or showing names only, and every
skill gets harder to find. One bloated description makes all the others worse.
Treat 1024 as a ceiling, not a target.

### 10. Field types are right

- `allowed-tools` and `disallowed-tools` must be a string or a list of strings.
- `shell` must be exactly `bash` or `powershell`.
- `compatibility`, if present, must be a string of at most 500 characters.

**Why:** a wrong type here doesn't produce an error. The field is just
ignored, so a tool restriction you thought you had silently isn't there.

### 11. Every skill is reachable from the catalog

Checked by `make validate-coverage`. Every folder in `skills/` and `plugins/`
must be reached by an entry in `marketplace.json`, and names must agree.

**Why:** a skill on disk that no entry reaches is in the repository, passes
every other check, and can never be installed from the marketplace. Nothing
else would notice.

### What no check can catch

Whether the description is **any good**: accurate, specific, and full of the
words people really use. That's what review is for. The mechanical rules are
enforced by scripts so that reviewers can spend their time on this.

## When a check fails

**Fix the content, never the check.** The limits come from the agents that
load skills, not from this repository, and loosening a check only moves the
failure to a user's machine, where nobody sees it.

Each error message says what's wrong and how to fix it. For a
work-in-progress commit on a branch, you can skip the hook with
`git commit --no-verify`, but CI runs the same checks and nothing merges until
they pass.

## Before you open a pull request

- [ ] Folder and `name` are identical and start with your prefix
- [ ] `description` is a `>-` block, says what and when, in the third person,
      with real trigger phrases
- [ ] Body is under 500 lines; anything long or occasional is in `references/`
- [ ] Every supporting file is linked directly from `SKILL.md`
- [ ] No Claude-only fields or variables in a standalone skill
- [ ] Supporting files are text, 20 or fewer, and linked from `SKILL.md`
- [ ] Registered in `marketplace.json` with a one-sentence catalog description
- [ ] `make validate` passes
- [ ] Tried in a real session: triggers when it should, and not when it shouldn't

## References

- [Agent Skills specification](https://agentskills.io)
- [Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) (Anthropic)
- [Extend Claude with skills](https://code.claude.com/docs/en/skills) (Claude Code)
- `scripts/check-skill-frontmatter.py` and `scripts/check-marketplace-coverage.py`: the checks themselves, with comments explaining each one
