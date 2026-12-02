# AI basics

New to AI agents? Start here. These short pages explain the ideas this
marketplace is built on, in plain language, with no technical background
assumed.

Read them in order. Each one builds on the one before.

| # | Page | In one sentence |
|---|---|---|
| 1 | [What is an AI agent?](ai-agents.md) | An AI that doesn't just answer questions but takes steps to get work done. |
| 2 | [What is a skill?](skills.md) | A written set of instructions that teaches an agent how to do one specific job well. |
| 3 | [What is a plugin?](plugins.md) | A package that bundles skills together with extra tools and connections. |
| 4 | [What is MCP?](mcp.md) | A standard way to plug an agent into other systems, like a USB port for AI. |
| 5 | [What is A2A?](a2a.md) | A standard way for agents to hand work to other agents. |

## How it fits together

```mermaid
flowchart TB
    you(["You"])
    agent["AI agent<br/>(Claude, ChatGPT, Genie, Copilot)"]
    skill["Skills<br/>know-how: how to do a job"]
    mcp["MCP servers<br/>access: tools and data"]
    other["Other agents<br/>reached over A2A"]
    plugin{{"Plugin<br/>a package of skills + MCP servers + more"}}

    you -->|asks| agent
    agent -->|follows| skill
    agent -->|uses| mcp
    agent -->|delegates to| other
    plugin -.contains.-> skill
    plugin -.contains.-> mcp
```

**Skills give an agent know-how. MCP gives it access. A2A lets it work with
other agents. A plugin is how you ship several of those together.** This
marketplace holds skills and plugins built for your organization.

## Ready to install something?

Head to [Getting started](../getting-started/README.md) and pick the agent you
use.

## A few words you'll see often

| Term | Meaning |
|---|---|
| **LLM** (large language model) | The AI "brain" behind an agent, such as Claude or GPT. It reads text and writes text. |
| **Prompt** | What you type to the AI. |
| **Context** | Everything the AI can see while it works: your conversation, files, and any loaded skills. It's limited, which is why skills load only when needed. |
| **Tool** | An action an agent can take beyond writing text, such as searching, reading a file, or creating a calendar event. |
| **Marketplace** | A catalog of skills and plugins that an agent can install from. This repository is one. |
| **Hallucination** | When an AI states something false with confidence. Skills and good tools reduce this, but always check important output. |
