# What is MCP?

**MCP, the Model Context Protocol, is a standard way to connect an AI agent to
other systems:** databases, files, calendars, ticketing tools, and internal
applications.

The usual comparison is a **USB port**. Before USB, every device needed its
own cable. Before MCP, every AI product needed its own custom integration for
every system. MCP is one shared plug. A system that offers an MCP connection
works with any agent that supports MCP.

## How it works

```mermaid
flowchart LR
    subgraph app["Your AI app (the host)"]
        agent["AI agent"]
    end
    agent <-->|MCP| s1["MCP server<br/>Salesforce"]
    agent <-->|MCP| s2["MCP server<br/>SharePoint files"]
    agent <-->|MCP| s3["MCP server<br/>Databricks"]
    s1 --- d1[("Donor<br/>records")]
    s2 --- d2[("Documents")]
    s3 --- d3[("Data<br/>warehouse")]
```

- The **host** is the app you're using: Claude, ChatGPT, Copilot, Genie.
- An **MCP server** is a small connector that sits in front of one system and
  describes what the agent may do with it.
- The agent and server talk using the MCP standard, so neither needs to know
  how the other is built.

An MCP server can offer three kinds of things:

| Kind | What it is | Example |
|---|---|---|
| **Tools** | Actions the agent can take | "Create a ticket", "Look up an affiliate" |
| **Resources** | Information the agent can read | A document, a database table |
| **Prompts** | Ready-made instructions for common tasks | "Summarize this month's builds" |

## MCP and skills work together

| | Skill | MCP |
|---|---|---|
| Gives the agent | **Know-how**: how to do the job | **Access**: the ability to reach a system |
| Is | Instructions in plain language | A running connector |
| Example | "When reporting on projects, group by region and flag delays" | A connection to the project-tracking system |

A skill alone knows what to do but can't reach the data. An MCP connection
alone can reach the data but doesn't know your process. Together they get the
job done, and a [plugin](plugins.md) can ship both at once.

## Where you'll see it

Your agent may call these **connectors**, **integrations**, **apps**, or
**tools**. Under the hood, most are MCP. Claude, ChatGPT, Copilot, and Genie
all support it.

## Keep in mind

- **An MCP connection acts with your permissions.** Only connect systems the
  task needs, and only from sources your organization has approved.
- **Read the approval prompt.** Most agents ask before an MCP tool changes
  anything, such as sending, deleting, or updating. Check what it's about to
  do before you approve.

MCP was created by Anthropic in 2024 and is now an open standard governed by
the Linux Foundation. Learn more at
[modelcontextprotocol.io](https://modelcontextprotocol.io).

Next: [What is A2A?](a2a.md)
