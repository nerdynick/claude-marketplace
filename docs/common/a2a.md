# What is A2A?

**A2A, the Agent2Agent protocol, is a standard way for AI agents to work with
each other**, even when different companies built them and they run on
different systems.

[MCP](mcp.md) connects an agent to *tools and data*. A2A connects an agent to
*other agents*. It's the difference between giving a worker a tool and letting
them hand part of the job to a colleague.

## Why it matters

Organizations increasingly have several specialist agents: one that knows
the finance system, one that handles IT requests, one that works with data in
Databricks. A2A lets a general agent find the right specialist, hand it a
task, and get the result back, without anyone wiring the two together by hand.

```mermaid
sequenceDiagram
    actor You
    participant A as Your agent<br/>(e.g. Copilot)
    participant B as Data agent<br/>(e.g. Genie)
    You->>A: "Draft the board update with Q3 build numbers"
    A->>B: Task: Q3 completed builds, by region
    B-->>A: Result: table of builds
    A->>You: Draft board update, numbers included
```

## The main ideas

| Idea | What it means |
|---|---|
| **Agent card** | A short public profile an agent publishes: who it is, what it can do, how to reach it, and what sign-in it needs. Other agents read it to decide whether to ask for help. |
| **Task** | A piece of work one agent asks another to do. It can finish right away or run for hours, with progress updates along the way. |
| **Message** | The back-and-forth between agents while a task runs, such as a question or a clarification. |
| **Artifact** | What comes back when the task is done: a file, a table, a report. |

The two agents never see each other's internals: their instructions, tools,
or data. They only exchange tasks and results. That keeps each system's data
and permissions where they belong.

## MCP vs A2A

| | MCP | A2A |
|---|---|---|
| Connects an agent to | Tools and data | Other agents |
| The other side is | A connector that does what it's told | An agent that reasons and decides for itself |
| Typical exchange | "Run this query" → rows | "Summarize Q3 builds" → a finished report |
| Analogy | A worker picking up a tool | A worker asking a colleague in another department |

Most setups use both: each agent uses MCP to reach its own systems, and A2A
to work with other agents.

## Where you'll see it

A2A mostly matters to the teams building and connecting agents, so you
usually won't see it directly. It shows up when one agent says it's "asking"
or "handing off to" another agent, or when an admin connects agents from
different vendors.

A2A was created by Google in 2025 and is now an open standard governed by the
Linux Foundation. Learn more at [a2a-protocol.org](https://a2a-protocol.org).

Back to: [AI basics](README.md) · Next step:
[Getting started](../getting-started/README.md)
