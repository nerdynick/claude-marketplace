# Developer guide

For developers joining the project to build skills, plugins, and eventually
MCP servers for this marketplace. [Contributing](../contributing.md) is the short checklist;
these pages explain what sits behind each step of it.

| Page | Read it to learn |
|---|---|
| [How the marketplace works](marketplace.md) | How Claude Code finds, installs and updates packages from this repository, what every file and directory in it is for, and how to ship an MCP server inside a plugin |
| [What works in which agent](agent-support.md) | Which skill and plugin features each agent supports, and the rules for a skill or plugin that works everywhere |
| [Writing a skill](writing-skills.md) | How to write a `SKILL.md`, the habits that make skills work well, and every rule our checks enforce, with the reason behind each one |

## Suggested first day

1. Read [AI basics](../common/README.md) if skills, plugins or MCP are new to
   you. It takes about fifteen minutes.
2. Clone the repository and run `make install-hooks`, then `make validate` and
   `make test`. All three should pass on a clean checkout.
3. Read [How the marketplace works](marketplace.md),
   [Writing a skill](writing-skills.md), and
   [What works in which agent](agent-support.md).
4. Build a throwaway skill on a branch, load it locally (see
   [Testing locally](marketplace.md#testing-locally)), and watch it trigger.
5. Follow [Contributing](../contributing.md) to open your first real pull
   request.

The rules for AI assistants working in this repository are in
[`CLAUDE.md`](../../CLAUDE.md). Whenever a rule is described in these pages,
`CLAUDE.md` and the scripts in `scripts/` are the source of truth.
