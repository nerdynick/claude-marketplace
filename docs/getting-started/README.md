# Getting started

How to get this marketplace's skills and plugins into the AI agent you use,
on your desktop or in a web browser. New to skills and plugins? Read
[AI basics](../common/README.md) first.

## Pick your agent

| Agent | Covers | Marketplace install | Manual (ZIP) install |
|---|---|---|---|
| **[Claude](claude.md)** | Claude chat, Claude Desktop (chat, Cowork, Code), Claude Code | ✅ Everywhere | ✅ Skills and plugins |
| **[ChatGPT](chatgpt.md)** | ChatGPT desktop and web, Codex | ✅ Admin-imported; Codex CLI | ✅ Plugins; skills on business plans |
| **[Genie](genie.md)** | Genie Code, Genie One, Genie Agents | ❌ | ✅ Skills (Genie Code, Genie One) |
| **[Copilot](copilot.md)** | GitHub Copilot (CLI, VS Code, Visual Studio, JetBrains, github.com), Microsoft 365 Copilot, Copilot Studio | ✅ Copilot CLI, VS Code | ✅ Skills; plugins in CLI and VS Code |

Not everything works in every agent. Some agents install skills only, and
some plugin features only work in certain agents. If something you installed
doesn't behave as described, check
[what works in which agent](../developers/agent-support.md).

## Two ways to install

```mermaid
flowchart TB
    start(["I want an example- skill or plugin"]) --> q{"Does my agent support<br/>the marketplace?"}
    q -->|Yes| m["Marketplace<br/>Add &lt;owner&gt;/&lt;repo&gt; once,<br/>then install by name"]
    q -->|No| z["Manual<br/>Download the ZIP from Releases<br/>and upload or unzip it"]
    m --> u1["Updates arrive automatically"]
    z --> u2["Repeat for each new release"]
```

**Marketplace (preferred).** The marketplace is this GitHub repository,
`<owner>/<repo>`. You add it to your agent once, then install
packages by name and receive updates automatically. Install commands refer to
it as `<marketplace-name>`, which is the `name` in
[`.claude-plugin/marketplace.json`](../../.claude-plugin/marketplace.json).
If the repository is private, your agent needs your GitHub access. Each
guide explains how.

**Manual.** Download a package's ZIP from the Releases page and install it by
hand. This works in every agent that supports skills, but you have to repeat
it for every update.

## Getting the ZIP files

Every release on the
[Releases page](https://github.com/<owner>/<repo>/releases/latest)
attaches one ZIP per package. Download from **Releases**, not GitHub's green
**Code → Download ZIP** button. That button gives you the whole repository,
which no agent can install. You need to be signed in to GitHub with access to
the repository.

Every package name starts with `example-`, and assets are named:

```
<package>-<package version>-mp<marketplace version>.zip
```

For example, `example-budget-review-1.2.0-mp0.4.0.zip` is version 1.2.0 of
`example-budget-review`, published in marketplace release 0.4.0. A package
without its own version is named `<package>-mp<marketplace version>.zip`. The release notes list every package and its version.

From a terminal with the [GitHub CLI](https://cli.github.com), signed in with
`gh auth login`:

```
gh release download --repo <owner>/<repo> --pattern 'example-budget-review-*.zip'
```

### What's inside a ZIP

Each ZIP holds a single folder named after the package:

```
example-budget-review-1.2.0-mp0.4.0.zip
└── example-budget-review/
    ├── SKILL.md
    └── references/…
```

Agents disagree about this layout, so what you do with the ZIP depends on
where it's going:

| Agent | Do this |
|---|---|
| Claude (all), ChatGPT, Codex, Copilot CLI, VS Code, Visual Studio, JetBrains | Use the ZIP **as downloaded**, or unzip it into the skills folder |
| Genie Code, Genie One | **Unzip** it and upload the folder |
| Microsoft 365 Copilot, Copilot Studio | **Re-zip it flat**, so `SKILL.md` is at the top |

To re-zip flat:

**macOS / Linux**

```
unzip example-budget-review-1.2.0-mp0.4.0.zip
cd example-budget-review && zip -r ../example-budget-review-flat.zip . && cd ..
```

**Windows (PowerShell)**

```
Expand-Archive example-budget-review-1.2.0-mp0.4.0.zip -DestinationPath .
Compress-Archive -Path example-budget-review\* -DestinationPath example-budget-review-flat.zip
```

### Using a skill from inside a plugin

For an agent that can't install plugins, unzip the plugin and look in its
`skills/` folder. Each folder in there is a standalone skill. Zip that folder
on its own, in the layout your agent expects, and install it as a skill.

Check the skill's `SKILL.md` first. If it tells the agent to use MCP tools
or relies on hooks that came with the plugin, it won't work outside the
plugin.

### Updating

Manual installs never update themselves. When a new release ships, download
the new ZIP, remove the old copy from your agent, and install the new one.

## Pictures in these guides

The diagrams show each click path, and screenshots show the screens along
it. Red boxes mark what to click, and their numbers match the steps; an amber
outline marks a page that looks right but isn't. How they're made is in
[images/README.md](../images/README.md).
