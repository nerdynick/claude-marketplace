# Using these docs in a new marketplace

This file is for whoever creates a marketplace from this template. Delete it
from your copy once you've worked through it.

`docs/` is a ready-made documentation set for a marketplace's users and
contributors: plain-language AI basics, install guides for Claude, ChatGPT,
Genie and Copilot, a developer guide, and a comparison of what each agent
supports. It cost a lot of vendor research to put together, so it lives here
to be copied forward rather than rewritten.

## 1. Replace the placeholders

| Placeholder | Replace with | Where it appears |
|---|---|---|
| `<owner>/<repo>` | Your repository, e.g. `acme/ai-skills-marketplace` | Install commands, Releases links, admin import steps |
| `<marketplace-name>` | `name` in `.claude-plugin/marketplace.json` | `/plugin install` commands |
| `example-` | Your package name prefix, e.g. `acme-` | Every example package name |
| `example-crm`, `example-team-toolkit` and similar | Real or realistic package names for your organization | Developer guide examples |
| "your organization", "Example Org" | Your organization's name | AI basics, developer guide |

A quick way to find them all:

```
grep -rn '<owner>/<repo>\|<marketplace-name>\|example-\|Example Org\|your organization' docs/
```

Then link `docs/README.md` from your repository's `README.md`.

## 2. Check the facts are still true

The vendor facts in `getting-started/` and `developers/agent-support.md` were
checked against vendor documentation on **1 December 2026**. These products
change monthly. Before you publish:

1. Re-check each guide against the pages in its **References** section.
2. Update `developers/agent-support.md` and the date at its top.
3. Keep anything the vendor doesn't document marked ❓, not guessed.

## 3. Match the docs to your repository

The docs describe this template's default behaviour. Three behaviours are
repository settings (see "Repository settings" in the root `README.md`); if
you change one, or change anything else below, update the docs that mention it:

| Template behaviour | Setting | Mentioned in |
|---|---|---|
| Release assets named `<package>-<version>-mp<marketplace version>.zip` | `ASSET_MARKETPLACE_SUFFIX` (release workflow) | `getting-started/README.md`, `contributing.md`, `developers/marketplace.md`, and examples in every getting-started guide |
| No enforced name prefix; `example-` is a convention | `NAME_PREFIX` (`Makefile`) | `contributing.md` ("Naming"), `developers/writing-skills.md` (rule 5) |
| `CLAUDE.md` is the source file and `AGENTS.md` the symlink | `AGENT_DOCS_SOURCE` / `AGENT_DOCS_MIRROR` (`Makefile`) | `contributing.md`, `developers/README.md`, `developers/marketplace.md` |
| Each ZIP holds one `<package>/` folder | — | `getting-started/README.md` ("What's inside a ZIP") and each guide's manual steps |
| A release is cut when the root `version` in `marketplace.json` changes | — | `contributing.md`, `developers/marketplace.md` |

Once you set `NAME_PREFIX`, drop the "the template leaves it empty" and
"until it's set" wording from those two pages: your prefix is enforced.

If your organization mainly uses one agent, say so in
`developers/writing-skills.md` and `developers/agent-support.md`, so
developers know where to test first.

## 4. If you don't host on GitHub

The docs assume GitHub, which every agent here supports best. On another host,
change the Releases links and the `gh` commands, and check these limits (as of
the date above):

| Agent | Non-GitHub hosts |
|---|---|
| Claude Code | Any git URL works, using the user's own git credentials |
| Claude chat & Cowork, users adding a marketplace | GitHub (including private repos, through the Claude GitHub App). GitLab and Bitbucket only if the repository is public |
| Claude chat & Cowork, organization sync | GitHub or GitLab. On github.com or gitlab.com the repository must be private or internal |
| ChatGPT, admin marketplace import | **github.com only** |
| Codex | `owner/repo`, any git URL, or a local path |
| Copilot CLI and VS Code | `OWNER/REPO`, a git URL (HTTPS or SSH), or a local path |
| Copilot cloud agent | GitHub only (it's part of github.com) |
| `gh skill install`, `gh release download` | GitHub only |

## 5. Screenshots

Every guide ships with annotated screenshots: Claude Desktop for Mac,
chatgpt.com, the Databricks web UI, Copilot on the web and VS Code, captured
December 2026. Account and workspace names are cropped or blurred, so they
work in any marketplace as they are.

Re-capture a screenshot when its page changes, from a real signed-in account,
and highlight it the way `images/README.md` describes.
