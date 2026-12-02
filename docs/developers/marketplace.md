# How the marketplace works

This page explains how Claude Code turns this repository into installable
packages, and what each file and directory here is for. It's written for a
developer about to contribute a skill, a plugin, or an MCP server.

Claude Code defines the marketplace format, but it isn't the only reader.
ChatGPT, Codex, GitHub Copilot CLI and VS Code all read the same
`.claude-plugin/marketplace.json`. That's one reason we stick closely to the
standard format: every extension we invent is one those other readers may
ignore or reject.

**Contents**

- [The big picture](#the-big-picture)
- [Vocabulary](#vocabulary)
- [What's in this repository](#whats-in-this-repository)
- [The catalog: `marketplace.json`](#the-catalog-marketplacejson)
- [Anatomy of a plugin](#anatomy-of-a-plugin)
- [Standalone skills in the catalog](#standalone-skills-in-the-catalog)
- [What happens on a user's machine](#what-happens-on-a-users-machine)
- [Versions, updates and renames](#versions-updates-and-renames)
- [Sharing files between skills in a plugin](#sharing-files-between-skills-in-a-plugin)
- [Shipping an MCP server](#shipping-an-mcp-server)
- [Testing locally](#testing-locally)
- [Releases and ZIP files](#releases-and-zip-files)
- [What protects what](#what-protects-what)
- [References](#references)

## The big picture

A marketplace is a **git repository with a catalog file in it**. There's no
server and no build step: publishing means merging to `main`.

```mermaid
flowchart LR
    subgraph repo["GitHub: &lt;owner&gt;/&lt;repo&gt;"]
        cat[".claude-plugin/<br/>marketplace.json"]
        pkgs["plugins/ and skills/"]
    end
    subgraph machine["Developer's machine: ~/.claude/plugins/"]
        clone["marketplaces/&lt;name&gt;/<br/>clone of the repo"]
        cache["cache/&lt;marketplace&gt;/&lt;plugin&gt;/&lt;version&gt;/<br/>installed copy"]
    end
    session["Claude Code session"]
    repo -->|"1 marketplace add"| clone
    clone -->|"2 install"| cache
    cache -->|"3 loaded at start"| session
```

1. **Add the marketplace.** `/plugin marketplace add <owner>/<repo>`
   clones the repository and reads the catalog.
2. **Install a plugin.** Claude Code finds the entry in the catalog, follows
   its `source` to a directory, and copies that directory into a versioned
   cache.
3. **Use it.** Every session loads the enabled plugins from the cache. The
   skill descriptions go into the prompt; everything else loads on demand.

Users never run anything from our repository directly. They run the **cached
copy**, which is why a plugin can only reach files inside its own directory.

## Vocabulary

| Term | Meaning here |
|---|---|
| **Marketplace** | This repository, as Claude Code sees it. Users refer to it by the `name` in `marketplace.json`, written `<marketplace-name>` on this page until it's chosen. |
| **Catalog** | `.claude-plugin/marketplace.json`, the list of everything installable. |
| **Entry** | One object in the catalog's `plugins` array. Every installable thing, including a standalone skill, is an entry. |
| **Plugin** | A directory under `plugins/` with a `.claude-plugin/plugin.json`. It bundles skills and optionally MCP servers, hooks, agents and commands. |
| **Standalone skill** | A directory under `skills/` holding a `SKILL.md`. Works in every agent, not only Claude. |
| **Source** | Where an entry's files live. Ours are always relative paths such as `./plugins/example-team-toolkit`. |
| **Scope** | Where an install is recorded: `user` (just you), `project` (committed for a team) or `local` (this checkout only). |

## What's in this repository

```
.claude-plugin/
  marketplace.json              # the catalog; Claude Code reads it by exact filename
  marketplace.reference.jsonc   # every catalog field, annotated; never loaded
plugins/
  example-<name>/                  # one directory per plugin (see Anatomy below)
skills/
  example-<name>/SKILL.md          # one directory per standalone skill
scripts/                        # the checks, the release stager, the git hook
tests/                          # unit tests for scripts/
.github/workflows/              # CI: validate pull requests, publish releases
docs/                           # the documentation you are reading
Makefile                        # every command; CI calls the same targets
CLAUDE.md, AGENTS.md            # rules for AI assistants (one is a symlink to the other)
dist/                           # ZIPs built by `make package-all` (gitignored)
```

Only three things matter to a user's agent: the catalog, `plugins/`, and
`skills/`. Everything else is tooling that keeps those three correct.

| Path | Read by | Purpose |
|---|---|---|
| `.claude-plugin/marketplace.json` | Claude Code, ChatGPT, Codex, Copilot CLI, VS Code | The catalog. Strict JSON: a comment is a parse error and the marketplace stops loading. |
| `.claude-plugin/marketplace.reference.jsonc` | People | Every field the catalog accepts, with notes on version requirements and pitfalls. Copy fields from here; never point anything at it. |
| `plugins/example-*/` | The agent installing it | A plugin's complete contents. It gets copied to the cache, so nothing in it may reference files outside it. |
| `skills/example-*/` | The agent installing it, or a person uploading the ZIP | A standalone skill. |
| `Makefile` | You and CI | Discovers packages by glob, so a new package needs no Makefile change. |
| `scripts/check-*.py` | `make validate` | The checks described in [What protects what](#what-protects-what). |
| `scripts/prepare-release.py` | The release workflow | Renames built ZIPs to `<package>-<version>-mp<marketplace version>.zip` (or `<package>-<version>.zip` with `ASSET_MARKETPLACE_SUFFIX: "false"`) and writes release notes. |
| `scripts/hooks/pre-commit` | git, after `make install-hooks` | Runs the fast checks before every commit. |

## The catalog: `marketplace.json`

The catalog has a few root fields and a list of entries:

```json
{
  "$schema": "https://json.schemastore.org/claude-code-marketplace.json",
  "name": "<marketplace-name>",
  "description": "Our collection of Skills and Plugins for AI agents.",
  "version": "0.4.0",
  "owner": { "name": "Example Org" },
  "plugins": [
    {
      "name": "example-team-toolkit",
      "source": "./plugins/example-team-toolkit",
      "description": "Team scheduling, thank-you letters and hour reports."
    },
    {
      "name": "example-budget-review",
      "source": "./skills/example-budget-review",
      "description": "Reviews a project budget against company cost guidelines."
    }
  ],
  "renames": {}
}
```

| Field | What it does | Our rule |
|---|---|---|
| `name` | The marketplace's identity. Users type it in `/plugin install <plugin>@<name>`. Some names are reserved for Anthropic and silently never load. | Lowercase kebab-case, not reserved. Checked by `make validate-coverage`. |
| `owner.name` | Who maintains it. Required. | |
| `version` | The catalog's own version, separate from any package's version. | We use it as the **release version**: bumping it publishes GitHub Release `v<version>`. |
| `plugins[]` | The entries. Each needs `name` and `source`. | Every package on disk must have one, with an `example-` name. |
| `plugins[].description` | Catalog copy shown when browsing. | One plain sentence for people. Not the `SKILL.md` description, which is written for the model. |
| `plugins[].source` | Where the entry's files are. Claude Code also supports GitHub, git URL, npm and archive sources. | Always a relative path starting with `./`, resolved from the repository root. Never `../`. |
| `renames` | Maps a former plugin name to its new name, or to `null` if removed. | Add an entry whenever you rename or remove a published package. |

Two things the catalog **doesn't** check for you. `claude plugin validate`
doesn't verify that a relative `source` exists, so a typo only shows up when
someone tries to install. And Claude Code ignores unknown fields when loading,
so a misspelled field just has no effect. `make validate-coverage` covers the
first and `--strict` validation covers the second.

`version` belongs in a plugin's own `plugin.json`, **not** on its catalog entry.
A version on an entry pins it, and installed users stop receiving updates until
someone remembers to bump it. `make validate-coverage` warns about it.

## Anatomy of a plugin

```
plugins/example-team-toolkit/
  .claude-plugin/
    plugin.json                 # the manifest; the only file in this folder
  skills/
    example-thank-you-letter/
      SKILL.md
      references -> ../../references    # symlink to shared files (see below)
    example-hours-report/
      SKILL.md
  references/                   # shared by the skills above
  .mcp.json                     # MCP servers (optional)
  hooks/hooks.json              # hooks (optional)
  agents/                       # sub-agents (optional)
  commands/                     # slash commands (optional)
  README.md                     # for people browsing the repository
```

Only `plugin.json` goes inside `.claude-plugin/`. Everything else sits at the
plugin root, where Claude Code finds it by convention:

| Path at plugin root | Becomes |
|---|---|
| `skills/<name>/SKILL.md` | A skill, invoked as `/<plugin>:<skill>` |
| `.mcp.json` | MCP servers, started while the plugin is enabled |
| `hooks/hooks.json` | Hooks that run on events such as `PreToolUse` or `SessionStart` |
| `agents/*.md` | Sub-agents Claude can hand work to |
| `commands/` | Slash commands |
| `bin/` | Executables added to the Bash tool's `PATH` while the plugin is enabled. **Don't use it:** Claude chat and Cowork refuse to install any plugin with a top-level `bin/` |
| `.lsp.json`, `output-styles/`, `monitors/` | Language servers, output styles, background monitors |

A minimal `plugin.json`:

```json
{
  "name": "example-team-toolkit",
  "version": "1.0.0",
  "description": "Team scheduling, thank-you letters and hour reports.",
  "author": { "name": "Example Org" },
  "license": "GPL-3.0-or-later"
}
```

`name` must match the directory and the catalog entry. `make validate-coverage`
fails if any of the three disagree. `claude plugin validate --strict` fails on a
missing `version`, `description` or `author`, so treat all three as required.

**Namespacing.** A plugin's skills are invoked with the plugin's name in front:
`/example-team-toolkit:example-thank-you-letter`. That's long, but users mostly
don't type it. Claude picks skills by their description, and the prefix
guarantees our names never clash with another marketplace's.

**Not every part works everywhere.** Every agent that installs plugins loads
their skills. Hooks, sub-agents, commands, `userConfig` and LSP servers work
fully only in Claude Code, partly in Cowork, Copilot CLI and VS Code, and not
at all in Claude chat or ChatGPT. Microsoft 365 Copilot converts an uploaded
plugin and keeps only its skills and remote MCP servers. Genie doesn't install
plugins at all. Put the core of what a plugin does in its skills, and treat
the rest as extras. [What works in which agent](agent-support.md#plugins-which-parts-work)
has the details.

## Standalone skills in the catalog

A standalone skill under `skills/` is also a catalog entry, so Claude users can
install it from the marketplace like any plugin. Point the entry's `source`
straight at the skill directory:

```json
{ "name": "example-budget-review", "source": "./skills/example-budget-review" }
```

A directory with a `SKILL.md` and no `plugin.json` loads as a plugin holding
exactly that one skill. The entry `name` must equal the skill's frontmatter
`name`, and `make validate-coverage` checks it.

`make validate-coverage` fails on any skill in `skills/` that no entry reaches,
because users couldn't install it from the marketplace.

## What happens on a user's machine

Everything Claude Code keeps lives under `~/.claude/plugins/`:

| Path | Holds |
|---|---|
| `known_marketplaces.json` | Each added marketplace: its source, where it's cloned, when it last updated, and whether it auto-updates |
| `marketplaces/<marketplace>/` | The clone of this repository |
| `installed_plugins.json` | Each install: scope, path and version |
| `cache/<marketplace>/<plugin>/<version>/` | The copy of the plugin that actually runs |
| `data/<plugin-id>/` | Persistent data for a plugin, as `${CLAUDE_PLUGIN_DATA}`; survives updates |

The useful commands, as typed in a terminal (inside a session, use `/plugin`
with the same words):

```
claude plugin marketplace add <owner>/<repo>
claude plugin marketplace update <marketplace-name>
claude plugin install example-team-toolkit@<marketplace-name> --scope user
claude plugin list
claude plugin disable example-team-toolkit@<marketplace-name>
claude plugin uninstall example-team-toolkit@<marketplace-name>
```

**Scopes** decide which settings file records the install: `user` writes
`~/.claude/settings.json`, `project` writes `.claude/settings.json` (committed,
so the whole team gets it), and `local` writes `.claude/settings.local.json`.

**Team setup.** Another repository in your organization can ask everyone who opens it to add
this marketplace and enable a plugin, by committing this to its
`.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "<marketplace-name>": {
      "source": { "source": "github", "repo": "<owner>/<repo>" }
    }
  },
  "enabledPlugins": {
    "example-team-toolkit@<marketplace-name>": true
  }
}
```

## Versions, updates and renames

There are two separate version numbers:

| Version | Lives in | Bump it when | Effect |
|---|---|---|---|
| **Package** | A plugin's `plugin.json` | Every change you publish to that plugin | Installed users get the new code. If it doesn't change, they keep the cached copy. |
| **Marketplace** | Root `version` in `marketplace.json` | You want new ZIPs on the Releases page | The release workflow publishes GitHub Release `v<version>`. |

A standalone skill has no `plugin.json`, so it has no version field. Claude
Code falls back to the repository's commit, so users get a skill's changes
the next time their copy of the marketplace updates.

**Auto-update is off by default** for marketplaces like ours. Users get updates
when they run `claude plugin marketplace update`, or when they turn on
auto-update for this marketplace under **Marketplaces** in `/plugin`. Either
way, a plugin updates only when its version changes, and the new version loads
in the next session or after `/reload-plugins`.

**A plugin's `name` is permanent.** Users' settings refer to it, so renaming one
breaks every existing install. If you have to rename one, add the old name to
`renames` in the catalog (`"example-old-name": "example-new-name"`). To remove a
package, map its name to `null`. Treat `renames` as append-only history. To
change only the label people see, set `displayName` on the entry instead.

## Sharing files between skills in a plugin

Several skills in one plugin often need the same reference material. Keep **one
copy** at the plugin root and symlink it into each skill:

```
cd plugins/example-team-toolkit/skills/example-thank-you-letter
ln -s ../../references references
```

The skill then reads `references/tone-guide.md` with a plain relative path.
This works because:

- Claude Code keeps a symlink that stays **inside** the plugin when it copies
  the plugin to the cache. A symlink pointing outside the plugin gets copied as
  a real file or skipped.
- `make package-plugins` follows the links when it zips, so a skill pulled out
  of a release ZIP still has real files.

**Don't** reach shared files with `${CLAUDE_PLUGIN_ROOT}` inside a skill.
Claude Code substitutes it, but Claude Desktop and other agents leave it as
literal text and the read fails. It's fine in `.mcp.json` and hooks, which
only Claude Code reads.

## Shipping an MCP server

An MCP server gives agents a live connection to a system: the customer
database, a document library, an internal API. ([What is MCP?](../common/mcp.md)
explains the idea.) In this marketplace, an MCP server ships **inside a
plugin**, declared in the plugin's `.mcp.json`. A standalone skill can't carry
one.

There are two shapes, and the first is usually the better choice:

| | Remote (HTTP) server | Bundled local (stdio) server |
|---|---|---|
| Runs | On a server your organization hosts | On each user's machine, started by the agent |
| `.mcp.json` holds | A URL | A command, such as `node ${CLAUDE_PLUGIN_ROOT}/server/index.js` |
| Users need | Network access and sign-in | The right runtime (Node, Python…) installed |
| Updating | Deploy once and everyone has it | Each user's plugin has to update |
| Other agents | Works in almost every agent; admins can register the same URL in Copilot Studio, Genie and others | Not in Claude chat, ChatGPT on the web, or Microsoft 365 Copilot |

A remote server:

```json
{
  "mcpServers": {
    "example-crm": {
      "type": "http",
      "url": "https://mcp.example.org/crm"
    }
  }
}
```

A bundled server, whose code lives in the plugin:

```json
{
  "mcpServers": {
    "example-crm": {
      "command": "node",
      "args": ["${CLAUDE_PLUGIN_ROOT}/server/index.js"],
      "env": { "CACHE_DIR": "${CLAUDE_PLUGIN_DATA}" }
    }
  }
}
```

Guidelines:

- **Never commit secrets.** For an API key or token, declare a `userConfig`
  field with `"sensitive": true` in `plugin.json`. Claude Code asks the user
  for it when they enable the plugin, stores it in the system keychain, and
  substitutes it as `${user_config.<key>}`. The field schema is in
  `marketplace.reference.jsonc`.
- **Use `${CLAUDE_PLUGIN_ROOT}`** for files in the plugin and
  **`${CLAUDE_PLUGIN_DATA}`** for anything that must survive an update. The
  plugin root path changes on every update.
- **Write a skill alongside the server.** The server provides the tools; a
  skill tells the model when and how to use them. In the skill, refer to tools
  by their fully qualified name (`example-crm:find_contact`), so the
  model can't confuse them with another server's.
- **Document the admin side.** If the server needs to be registered in an
  agent that doesn't install plugins, say so in the plugin's README and in the
  relevant [getting-started guide](../getting-started/README.md).

In ChatGPT, any plugin that includes an MCP server, remote or local, is
labelled **Desktop only** and doesn't run on the web. See
[MCP servers outside plugins](agent-support.md#mcp-servers-outside-plugins)
for how each agent registers servers.

We haven't published an MCP server yet, so there's no house convention for
where larger server code lives. Keep a small server under the plugin, for
example `plugins/example-<name>/server/`. For anything bigger, raise it in your
pull request before you build it.

## Testing locally

Test a package in a real session before you open a pull request. Validation
proves the files are well-formed, not that the skill triggers when it should.

| Want to | Run |
|---|---|
| Load one plugin for one session, without installing it | `claude --plugin-dir ./plugins/example-team-toolkit` |
| Try a standalone skill as a personal skill | `ln -s "$PWD/skills/example-budget-review" ~/.claude/skills/` (remove the link when you're done) |
| Install from your working copy exactly as users would | `claude plugin marketplace add ./` then `claude plugin install <plugin>@<marketplace-name>` |
| Pick up edits without restarting | `/reload-plugins` inside the session |
| Check the manifests the way CI does | `make validate` |

A marketplace added from a local path is loaded in place, so your edits show
up after `/reload-plugins` with no reinstall. Remove it afterwards with
`claude plugin marketplace remove <marketplace-name>`, or it will shadow the
real one.

To test with an agent other than Claude, build the ZIPs with `make package-all`
and follow that agent's [manual install](../getting-started/README.md).

## Releases and ZIP files

The marketplace serves Claude, ChatGPT, Codex and Copilot straight from git.
ZIP files exist for everyone else: Claude chat uploads, Genie, Microsoft 365
Copilot, and anyone who can't add a marketplace.

```mermaid
flowchart LR
    pr["Pull request"] -->|"validate.yml"| merge["Merge to main"]
    merge --> live["Live in the marketplace<br/>right away"]
    merge -->|"release.yml, only if the<br/>marketplace version changed"| rel["GitHub Release v&lt;version&gt;<br/>one ZIP per package"]
```

- `make package-all` zips each package into `dist/`, following symlinks.
- Each ZIP holds a single `example-<name>/` folder, the layout Claude expects. The
  [getting-started overview](../getting-started/README.md#whats-inside-a-zip)
  explains how other agents handle it.
- `scripts/prepare-release.py` names each asset
  `<package>-<package version>-mp<marketplace version>.zip`. A standalone
  skill has no version, so its ZIP is `<package>-mp<marketplace version>.zip`.
  Set `ASSET_MARKETPLACE_SUFFIX: "false"` in the release workflow to drop the
  `-mp<marketplace version>` part.

## What protects what

| Part | Checked by | Catches |
|---|---|---|
| Catalog and plugin manifests | `make validate-manifests` (`claude plugin validate --strict`) | Wrong shape, unknown fields, missing `version`, `description` or `author`, rename cycles |
| Catalog against the files on disk | `make validate-coverage` | Unregistered packages, `source` paths that don't exist or leave the repository, names that disagree, a reserved marketplace name, names missing the `NAME_PREFIX` (when one is set) |
| Every `SKILL.md` | `make validate-skills` | See [Writing a skill](writing-skills.md#the-rules-we-enforce) |
| `CLAUDE.md` and `AGENTS.md` | `make validate-agent-docs` | The symlink breaking, the two files drifting apart, or the source set in the `Makefile` being the symlink |
| The checks themselves | `make test` | A check that has quietly stopped catching anything |

The same checks run in the pre-commit hook, on every pull request, and again
before each release.

## References

- [Create and distribute a plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces)
- [Plugins reference](https://code.claude.com/docs/en/plugins-reference)
- [Plugin CLI reference](https://code.claude.com/docs/en/plugins/cli-reference)
- [Connect Claude Code to tools via MCP](https://code.claude.com/docs/en/mcp)
- [Model Context Protocol](https://modelcontextprotocol.io)
- [`.claude-plugin/marketplace.reference.jsonc`](../../.claude-plugin/marketplace.reference.jsonc) in this repository
