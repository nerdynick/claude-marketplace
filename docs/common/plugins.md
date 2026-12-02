# What is a plugin?

**A plugin is a package that bundles several things an agent needs for a
job, so you can install them together in one step.**

A [skill](skills.md) is one set of instructions. Real work often needs more:
several related skills, a connection to a system, or a rule that runs
automatically. A plugin puts all of that in one box.

## What can go in a plugin

```mermaid
flowchart TB
    subgraph plugin["Plugin: example-team-toolkit"]
        direction TB
        s1["Skills<br/>how to do each job"]
        m["MCP servers<br/>connections to systems"]
        a["Sub-agents<br/>specialist helpers"]
        h["Hooks<br/>rules that run automatically"]
        c["Commands<br/>shortcuts you can type"]
    end
```

| Part | What it does | Example |
|---|---|---|
| **Skills** | Instructions for specific jobs | "How to write a customer thank-you letter" |
| **MCP servers** | Connections to other systems ([more on MCP](mcp.md)) | A link to the customer database |
| **Sub-agents** | Specialist helpers the main agent can hand work to | A "data checker" that reviews numbers |
| **Hooks** | Rules that run automatically at certain moments | "Always check for donor personal data before saving a file" |
| **Commands** | Shortcuts you can type | `/team-report` |

## Skill or plugin?

| | Skill | Plugin |
|---|---|---|
| What it is | One folder of instructions | A bundle of skills and other parts |
| Works in | **Every** agent we support | Claude, ChatGPT and Codex, GitHub Copilot (CLI and VS Code) |
| Can connect to systems | No | Yes, through MCP servers |
| Best for | Know-how anyone can use, anywhere | A complete toolkit for a job |

Plugins are more powerful, but fewer agents can install them, and some
agents use only parts of a plugin (often just its skills). If a plugin's
skills don't depend on its connections, other agents can still use those
skills on their own. Each agent's
[getting-started guide](../getting-started/README.md) explains how.

## Where plugins come from

Plugins are installed from a **marketplace**: a catalog of plugins that an
agent can browse and install from. This repository is our marketplace.
Add it to your agent once, and you can install any plugin in it and receive
updates automatically.

Next: [What is MCP?](mcp.md)
