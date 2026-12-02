# What is an AI agent?

**An AI agent is an AI that can take actions to finish a task, not just reply
with text.**

A plain chatbot answers questions. You ask, it writes a reply, and you do the
work. An agent is given a goal and works toward it step by step. It decides
what to do next, uses tools to do it, checks the result, and keeps going until
the job is done or it needs your input.

## An example

> "Find last quarter's support tickets by region and put them in a
> spreadsheet."

- A **chatbot** explains how you could do that yourself.
- An **agent** finds the data source, queries it, notices one affiliate's
  numbers are missing and asks you about it, builds the spreadsheet, and hands
  you the file.

## How an agent works

Every agent runs the same basic loop:

```mermaid
flowchart LR
    goal(["Your request"]) --> think["Think<br/>What should I do next?"]
    think --> act["Act<br/>Use a tool: search, read,<br/>run code, call a system"]
    act --> observe["Observe<br/>What happened?"]
    observe --> done{"Done?"}
    done -->|No| think
    done -->|Yes| answer(["Result for you"])
```

The "brain" is a **large language model (LLM)**, such as Claude or GPT, which
does the thinking. What makes it an agent is everything around the brain:

| Part | What it gives the agent | Covered in |
|---|---|---|
| **Instructions** | How to approach a particular kind of job | [Skills](skills.md) |
| **Tools** | The ability to *do* things: read files, search, query a database | [MCP](mcp.md) |
| **Other agents** | Specialists it can hand work to | [A2A](a2a.md) |
| **Memory** | What it has learned about you and your work over time | — |

## The agents this marketplace supports

| Agent | Made by | Good at |
|---|---|---|
| **Claude** | Anthropic | Writing, analysis, coding, and working across documents. Desktop, web, and coding tools. |
| **ChatGPT** | OpenAI | General assistance, writing, analysis. Also Codex for coding. |
| **Genie** | Databricks | Working with your organization's data in Databricks: questions in plain English, notebooks, pipelines. |
| **Copilot** | Microsoft and GitHub | Microsoft 365 work (Outlook, Word, Excel, Teams), and coding in GitHub and VS Code. |

All four read the same [skill](skills.md) format, which is why one marketplace
can serve them all.

## Things to keep in mind

- **Agents make mistakes.** They can misread a request or state something
  false with confidence. Review what an agent produces before relying on it,
  especially numbers, names, and anything going to donors or partners.
- **Agents act with your access.** If an agent can read your email or files,
  it's using your permissions. Only connect what the task needs.
- **Be specific.** Agents do best with a clear goal, the relevant context, and
  an idea of what "done" looks like.

Next: [What is a skill?](skills.md)
