# What works in which agent

Every agent we support reads skills, and several read plugins, but each one
supports a different subset of what a skill or plugin can contain. A
feature that works in Claude Code can be ignored in Copilot, rejected by
Claude chat, or block a whole plugin from installing. Check these tables
before you build something that depends on a particular feature.

> **Checked against vendor documentation on 1 December 2026.** These products
> change monthly. Before relying on a cell, especially a ❓, check the
> vendor's page listed under [References](#references). Update this page when
> you find something that has changed.

**Key:** ✅ supported · ⚠️ partly, or with conditions (see the note) · ❌ not
supported · ❓ the vendor doesn't document it, so don't rely on it · — not
applicable

**Contents**

- [The short version](#the-short-version)
- [Skills: installing and running](#skills-installing-and-running)
- [Skills: frontmatter and special syntax](#skills-frontmatter-and-special-syntax)
- [Plugins: installing](#plugins-installing)
- [Plugins: which parts work](#plugins-which-parts-work)
- [MCP servers outside plugins](#mcp-servers-outside-plugins)
- [Notes by agent](#notes-by-agent)
- [References](#references)

## The short version

To work in every agent listed here, a **standalone skill** should:

1. Use only these frontmatter fields: `name`, `description`, `license`,
   `compatibility`, `metadata`, `allowed-tools`. Claude chat **rejects the
   upload** if it finds any other field.
2. Keep `name` lowercase-with-hyphens, 64 characters at most, matching the
   folder. Keep `description` at 1024 characters at most. Over that, Microsoft
   365 Copilot never loads the skill and Copilot Studio skips it.
3. Contain **text files only**, **20 files at most** besides `SKILL.md`, no
   more than three folders deep, **10 MB total**, and no hidden (dot) files.
   Those are the Microsoft 365 Copilot and Genie One limits, the tightest
   anywhere.
4. Link every supporting file directly from `SKILL.md`. VS Code loads only the
   files `SKILL.md` links to.
5. Treat `scripts/` as optional. Several agents don't document running them,
   and Claude chat only runs them with code execution switched on. Say in the
   body what to do if a script can't run.
6. Not rely on `$ARGUMENTS`, `` !`command` ``, `${CLAUDE_SKILL_DIR}`,
   `${CLAUDE_PLUGIN_ROOT}` or any other Claude Code substitution. Elsewhere
   they arrive as literal text.

A **plugin** should:

1. Do its real work in **skills**. Skills are the only part every
   plugin-capable agent loads.
2. Use a **remote (HTTPS) MCP server** rather than a local one where it can.
   Local servers don't work in Claude chat, ChatGPT on the web, or Microsoft
   365 Copilot.
3. **Never have a top-level `bin/` folder.** Claude chat and Cowork refuse to
   install the whole plugin if it does.
4. Treat hooks, sub-agents, commands, `userConfig` and LSP servers as extras
   for Claude Code (and partly Cowork, Copilot CLI and VS Code). Nothing else
   runs them.
5. Expect that ChatGPT labels any plugin with an MCP server **Desktop only**,
   even if the server is remote.

## Skills: installing and running

| Agent | Skills | How they're installed | `references/` | Runs `scripts/` | Binary files (`.docx`, `.png`) | Call a skill by name |
|---|---|---|---|---|---|---|
| Claude Code | ✅ | Folder in `~/.claude/skills/`, `.claude/skills/`, or a plugin | ✅ | ✅ | ✅ | `/name`, or `/plugin:name` |
| Claude chat & Cowork | ✅ | ZIP upload, skill folder at the top of the ZIP | ✅ | ⚠️ Needs code execution on | ✅ | `/` menu |
| ChatGPT | ✅ Business, Enterprise, Healthcare, Edu only | Upload under Plugins → Skills | ✅ | ⚠️ Not documented how | ❓ | `@name` |
| Codex | ✅ | Folder in `~/.agents/skills/` or `.agents/skills/` | ✅ | ✅ | ❓ | `$name`, `/skills` |
| Copilot CLI | ✅ | Folder in `~/.copilot/skills/`, `.github/skills/`, `.agents/skills/` or `.claude/skills/`, or `copilot skill add` | ✅ | ✅ | ❓ | `/name` |
| Copilot in VS Code | ✅ | Folder in `.github/skills/`, `.agents/skills/`, `.claude/skills/`, or the same three under `~/` (`~/.copilot/skills/` for the first); more via the *Agent Skills Locations* setting | ⚠️ Only files linked from `SKILL.md` | ⚠️ Through the terminal tool | ❓ | `/name`, or `/plugin:name` |
| Copilot in Visual Studio | ✅ 2026 v18.5+ | Same folders as VS Code | ✅ | ⚠️ Not documented how | ❓ | ❓ Automatic |
| Copilot in JetBrains | ⚠️ Preview | ❓ | ❓ | ❓ | ❓ | ❓ |
| Copilot cloud agent (github.com) | ✅ | Committed to `.github/skills/`, or `gh skill install` | ✅ | ✅ In its sandbox | ❓ | ❓ Automatic |
| Microsoft 365 Copilot | ✅ Premium licence | Upload `SKILL.md`, or a ZIP with `SKILL.md` at its root | ⚠️ 20 files, 5 MB each, 10 MB total | ⚠️ Runtime not documented | ⚠️ Not confirmed | ⚠️ Pick in the Agents and Skills list |
| Copilot Studio | ✅ | Upload `.md` or ZIP | ✅ | ❓ | ❓ | ❌ Automatic only |
| Genie Code | ✅ | Upload the unzipped folder, or put it in `.assistant/skills/` | ✅ Relative paths | ✅ | ❌ Shares Genie One's folders | `@name` |
| Genie One | ✅ | Upload the unzipped folder | ⚠️ 50 files, 3 folders deep | ❓ | ❌ Text only | `/name` |
| Genie Agents | ❌ | — | — | — | — | — |

## Skills: frontmatter and special syntax

"Claude Code fields" means `when_to_use`, `argument-hint`, `arguments`,
`disable-model-invocation`, `user-invocable`, `hooks`, `shell`, `model`,
`context` and `paths`.

| Agent | `name` / `description` limits | `allowed-tools` | Claude Code fields | Unknown fields | `$ARGUMENTS`, `` !`command` `` |
|---|---|---|---|---|---|
| Claude Code | `description` + `when_to_use` cut at 1,536 characters | ✅ | ✅ All | Ignored | ✅ |
| Claude chat & Cowork | 64 / 1,024; no "claude" or "anthropic" in the name | ✅ Accepted | ❌ **Upload rejected** | ❌ **Upload rejected** | ❌ |
| ChatGPT | ❓ | ❓ | ❓ Uses its own `agents/openai.yaml` | ❓ | ❓ |
| Codex | Single line each; lengths ❓ | ❓ | ❓ Uses `agents/openai.yaml` | ❓ | ❓ |
| Copilot CLI | 64 / 1,024 | ✅ | ⚠️ `argument-hint`, `user-invocable`, `disable-model-invocation` | ❓ | ❓ |
| Copilot in VS Code | 64, must match folder / 1,024 | ❓ | ⚠️ Same three, plus `context: fork` (experimental) | ❓ An invalid name fails silently | ❓ |
| Copilot in Visual Studio | 64, must match folder / 1,024 | ✅ | ❌ | ❓ | ❓ |
| Copilot in JetBrains | ❓ | ❓ | ❓ | ❓ | ❓ |
| Copilot cloud agent | Lowercase with hyphens | ✅ | ❓ | ❓ | ❓ |
| Microsoft 365 Copilot | 64, must match folder / 1,024: **too long and it never loads**; `SKILL.md` ≤ 1 MB; 50 skills per user | ❓ | ❌ | ❓ | ❓ |
| Copilot Studio | Too long, or invalid YAML: **skipped** | ❓ | ❓ | ❓ | ❓ |
| Genie Code | ❓ | ❓ | ❓ | ❓ | ❓ |
| Genie One | 100 skills active at once | ❓ | ❓ | ❓ | ❓ |

Our checks enforce the 64 / 1,024 limits and a matching folder name, so a
skill that passes `make validate` meets every documented limit above. They
**don't** stop Claude Code fields in a standalone skill, because those fields
are legitimate inside a plugin. See
[Writing for every agent](writing-skills.md#writing-for-every-agent-not-just-claude).

## Plugins: installing

| Agent | Installs plugins | From this marketplace | Who adds the marketplace | Manual install | Updates |
|---|---|---|---|---|---|
| Claude Code | ✅ | ✅ | Each user (admins can preset it) | `--plugin-dir`, for one session | Manual by default; users can turn on auto-update |
| Claude chat & Cowork | ✅ | ✅ | Each user, or an owner with **Sync from GitHub** (repository must be private or internal) | ZIP upload, ≤ 200 MB, ≤ 5,000 files | Automatic |
| ChatGPT | ✅ Every plan, including Free | ✅ | **Workspace admin only** | ZIP upload (**Add → Upload plugin archive**); in a workspace, needs the *Upload plugins* permission | Synced daily |
| Codex | ✅ CLI and desktop app; not the IDE extension | ✅ | Each user | Copy the folder in | Manual (`marketplace upgrade`) |
| Copilot CLI | ✅ | ✅ | Each user | `copilot plugin install ./path` | Manual; users can opt in to auto-update |
| Copilot in VS Code | ✅ | ✅ | Each user | **Install Plugin from Source** | Automatic with extension auto-update |
| Copilot in Visual Studio | ❓ | ❓ | — | — | — |
| Copilot in JetBrains | ⚠️ Announced, not yet documented | ❓ | ❓ | ❓ | ❓ |
| Copilot cloud agent | ⚠️ Enabled in `.github/copilot/settings.json` | ✅ | Repository writers | ❌ | ❓ |
| Microsoft 365 Copilot | ⚠️ Converts a Claude plugin ZIP on upload | ❌ | — | ZIP upload | ❓ |
| Copilot Studio | ❌ | ❌ | — | — | — |
| Genie Code, Genie One, Genie Agents | ❌ | ❌ | — | — | — |

## Plugins: which parts work

Only for agents that install plugins. "Local MCP" means a server the agent
starts on the user's machine (stdio); "remote MCP" means a URL.

| Part | Claude Code | Claude chat | Cowork | ChatGPT | Codex | Copilot CLI | VS Code | M365 Copilot |
|---|---|---|---|---|---|---|---|---|
| Skills | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Remote MCP | ✅ | ⚠️ User connects it | ⚠️ User connects it | ⚠️ Desktop only | ✅ | ✅ | ✅ | ⚠️ HTTPS, admin consent |
| Local MCP | ✅ | ❌ | ⚠️ Local sessions only | ⚠️ Desktop only | ✅ | ✅ | ✅ | ❌ |
| Hooks | ✅ | ❌ | ✅ | ❌ | ⚠️ User must trust them | ✅ Claude events | ⚠️ Copilot hook format | ❌ |
| Sub-agents (`agents/`) | ✅ | ❌ | ✅ | ❌ | ❌ | ✅ | ⚠️ Not guaranteed | ❌ |
| Commands (`commands/`) | ✅ | ⚠️ Loaded as skills | ✅ | ❌ | ❌ | ⚠️ Only if listed in `plugin.json` | ⚠️ Not guaranteed | ❌ |
| `bin/` | ✅ | ❌ **Plugin refused** | ❌ **Plugin refused** | ⚠️ | ⚠️ | ❓ | ❓ | ❌ |
| `userConfig` prompts | ✅ | ❌ | ❌ | ❌ | ❌ | ❓ | ❓ | ❌ |
| LSP servers | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ | ❓ | ❌ |
| `${CLAUDE_PLUGIN_ROOT}` | ✅ Everywhere, including skill text | ❓ | ❓ | ❓ | ⚠️ Hooks only | ⚠️ MCP config only | ⚠️ Hooks and MCP config | ❌ |

## MCP servers outside plugins

Every agent can use MCP somehow, but not always the way a plugin would set it
up. When a plugin's MCP server should reach an agent that doesn't install
plugins, an admin usually has to register it there.

| Agent | Local (stdio) | Remote (URL) | Who sets it up |
|---|---|---|---|
| Claude Code | ✅ | ✅ | Each user; admins can manage them |
| Claude chat & Cowork | ⚠️ Desktop app only, as an extension | ✅ Must be reachable from the internet | Individual plans: each user. Team and Enterprise: an owner |
| ChatGPT | ⚠️ Desktop app only | ✅ | Needs the admin permission "Create plugins with MCPs" |
| Codex | ✅ | ✅ | Each user |
| Copilot CLI, VS Code, Visual Studio | ✅ | ✅ | Each user; enterprise allowlists apply |
| Copilot in JetBrains | ✅ | ✅ | Each user; enterprise allowlists apply |
| Copilot cloud agent | ✅ | ✅ | Repository admin, in repository settings |
| Microsoft 365 Copilot | ❌ | ✅ HTTPS only | Admin consent required |
| Copilot Studio | ❌ | ✅ Streamable HTTP only | Agent makers, under admin data policies |
| Genie Code | ❌ | ✅ Or hosted as a Databricks App | Admins approve, users choose |
| Genie One | ❌ | ✅ | Users connect, admins govern |
| Genie Agents | ❌ | ✅ Agent mode only, up to 10 per agent | The agent's author |

## Notes by agent

**Claude Code** is the reference: it supports every feature in these tables.
That's also the trap. Test anything Claude Code-specific in at least one other
agent before relying on it.

**Claude chat & Cowork** check uploaded skills strictly. Frontmatter outside
the six standard fields fails the upload with an error naming the field. In
plugins, chat ignores hooks, sub-agents and local MCP servers. Cowork runs more
of them. A top-level `bin/` blocks the plugin in both.

**ChatGPT** only gets this marketplace through a workspace admin import, though anyone can upload a plugin ZIP by hand. Any
plugin with an MCP server is limited to the desktop app. ChatGPT's own skill
settings live in an optional `agents/openai.yaml`, which other agents ignore.

**Codex** reads our `.claude-plugin/marketplace.json` as a "legacy" location.
It still works, but if Codex ever drops it, Codex users will need the
manual route.

**GitHub Copilot** (CLI and VS Code) is the closest match to Claude Code,
including `argument-hint`, `user-invocable`, `disable-model-invocation`, and
plugin hooks. If your organization uses Copilot, it's the agent to test in
first.

**Microsoft 365 Copilot** has the tightest limits. Its skill ZIP needs
`SKILL.md` at the root, so users re-zip ours (see
[the overview](../getting-started/README.md#whats-inside-a-zip)). A Claude
plugin uploaded to it keeps only its skills and remote MCP servers.

**Genie** installs skills only, from unzipped folders, and Genie One accepts
text files only. Genie Agents don't use skills at all.

## References

- **Claude:** [Skills](https://code.claude.com/docs/en/skills) ·
  [Plugins reference](https://code.claude.com/docs/en/plugins-reference) ·
  [Plugin support by app](https://claude.com/docs/plugins/platform-support) ·
  [Skills how-to](https://claude.com/docs/skills/how-to) ·
  [Org sync](https://claude.com/docs/plugins/org-sync) ·
  [Custom connectors](https://claude.com/docs/connectors/custom/add-unlisted.md)
- **OpenAI:** [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) ·
  [Plugins in ChatGPT](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt) ·
  [Importing marketplaces from GitHub](https://help.openai.com/en/articles/20001504-importing-and-syncing-plugin-marketplaces-from-github) ·
  [Porting a Claude plugin](https://developers.openai.com/plugins/guides/submit-claude-plugin.md) ·
  [Codex skills](https://learn.chatgpt.com/docs/build-skills.md) ·
  [Codex plugins](https://developers.openai.com/codex/plugins/build/) ·
  [Codex MCP](https://learn.chatgpt.com/docs/extend/mcp)
- **GitHub and Microsoft:** [Copilot CLI reference](https://docs.github.com/en/copilot/reference/cli-command-reference) ·
  [Copilot CLI plugins](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference) ·
  [Cloud agent skills](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills) ·
  [Enterprise managed settings](https://docs.github.com/en/copilot/reference/enterprise-administrators/enterprise-managed-settings) ·
  [VS Code agent skills](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference) ·
  [VS Code agent plugins](https://code.visualstudio.com/docs/agents/reference/agent-plugin-reference) ·
  [Visual Studio skills](https://learn.microsoft.com/en-us/visualstudio/ide/copilot-agent-skills) ·
  [Microsoft 365 Copilot plugin development](https://learn.microsoft.com/en-us/microsoft-365/copilot/cowork/cowork-plugin-development) ·
  [Copilot Studio skills](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/skills-add-existing)
- **Databricks:** [Genie Code skills](https://docs.databricks.com/aws/en/genie-code/skills) ·
  [Genie Code MCP](https://docs.databricks.com/aws/en/genie-code/mcp) ·
  [Genie One skills](https://docs.databricks.com/aws/en/genie-one/skills) ·
  [Genie One external sources](https://docs.databricks.com/aws/en/genie-one/external-sources) ·
  [Genie Agents external tools](https://docs.databricks.com/aws/en/genie-agents/external-tools)
