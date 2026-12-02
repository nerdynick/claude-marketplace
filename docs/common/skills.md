# What is a skill?

**A skill is a set of written instructions that teaches an AI agent how to do
one particular job well.** Think of it as the playbook a new team member gets
on their first day: how we do this here, what to watch out for, and which
templates to use.

Without a skill, an agent does a reasonable generic job. With one, it does the
job *your* way, every time, without you re-explaining it.

## What one looks like

A skill is just a folder. Inside is a text file called `SKILL.md`, and
optionally some supporting files:

```
example-grant-report/
├── SKILL.md            ← the instructions
├── references/
│   └── funder-rules.md ← extra detail, read only when needed
└── assets/
    └── template.docx   ← files the skill can use
```

`SKILL.md` has two parts:

```markdown
---
name: example-grant-report
description: >-
  Writes grant progress reports in our standard format. Use when someone asks for a
  grant report, funder update, or progress report for a grant.
---

# Writing a grant report

1. Ask which grant and reporting period, if not given.
2. Use the structure in assets/template.docx.
3. Check funder-specific rules in references/funder-rules.md.
...
```

- The **top part** (between the `---` lines) is a short label: the skill's
  name and a description of *when to use it*.
- The **rest** is the actual instructions, written in plain language.

No programming is needed to write one. If you can write clear instructions
for a colleague, you can write a skill.

## How an agent uses skills

Agents can't read everything at once. Their working memory (the **context**)
is limited. So skills load in stages, and only when needed:

```mermaid
flowchart TB
    a["1. Always loaded<br/>Just the name and description<br/>of every installed skill"]
    b["2. Loaded when relevant<br/>The full SKILL.md instructions"]
    c["3. Loaded if needed<br/>Reference files, templates, scripts"]
    a -->|"Your request matches<br/>the description"| b
    b -->|"The instructions<br/>point to a file"| c
```

That's why you can install many skills without slowing an agent down. It's
also why **the description matters most**: it's the only thing the agent
sees when deciding whether to use the skill. If it doesn't mention the words
people actually use, the skill never gets picked.

You usually don't need to call a skill by name. Ask for what you want, and
the agent picks the right skill. Most agents also let you call one directly,
for example with `/` or `@`.

## One format, many agents

Skills follow an open standard, [Agent Skills](https://agentskills.io),
created by Anthropic and now shared across the industry. Claude, ChatGPT,
Databricks Genie, and GitHub and Microsoft Copilot all read the same
`SKILL.md` format. A skill written once works in all of them.

## What a skill can't do on its own

A skill is **know-how**, not **access**. It can tell the agent *how* to file a
ticket in your tracker, but it can't give the agent a connection to that
tracker. Connections come from [MCP](mcp.md), and packaging the two together
is what [plugins](plugins.md) are for.

Next: [What is a plugin?](plugins.md)
