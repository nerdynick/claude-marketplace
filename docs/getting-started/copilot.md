# Copilot

"Copilot" is two separate products from Microsoft and GitHub, and they install
skills differently:

- **[GitHub Copilot](#github-copilot)** helps with code, in your editor, your
  terminal, and on github.com.
- **[Microsoft 365 Copilot](#microsoft-365-copilot)** helps with everyday
  work in Outlook, Word, Excel, PowerPoint, and Teams.

| Surface | Desktop app | Web browser | Marketplace | Manual (ZIP) |
|---|---|---|---|---|
| [Copilot CLI](#copilot-cli) | ✅ Terminal | | ✅ | ✅ Skills and plugins |
| [VS Code](#vs-code) | ✅ | | ✅ | ✅ Skills and plugins |
| [Visual Studio](#visual-studio-and-jetbrains), [JetBrains](#visual-studio-and-jetbrains) | ✅ | | ❌ | ✅ Skills |
| [github.com](#githubcom) | | ✅ | ❌ | ✅ Skills, per repository |
| [Microsoft 365 Copilot](#microsoft-365-copilot) | ✅ Microsoft 365 Copilot app | ✅ | ❌ | ✅ Skills (flat ZIP) |
| [Copilot Studio](#copilot-studio) | | ✅ | ❌ | ✅ Skills |

Release ZIPs are covered in the [overview](README.md#getting-the-zip-files).

---

## GitHub Copilot

GitHub Copilot reads this repository's `.claude-plugin/marketplace.json` and
installs Claude-format plugins, so the marketplace works directly in Copilot
CLI and VS Code. You need a GitHub account with access to
`<owner>/<repo>`.

### Copilot CLI

**Marketplace:**

```
copilot plugin marketplace add <owner>/<repo>
copilot plugin install <plugin>@<marketplace-name>
```

Inside a `copilot` session, the same commands work as `/plugin marketplace add
…` and `/plugin install …`. Adding the marketplace only makes its plugins
browsable; you still install each one. Manage them with `copilot plugin list`,
`copilot plugin update <name>`, and `copilot plugin uninstall <name>`.

**Manual:**

```
# A skill: unzip into your personal skills folder
unzip example-budget-review-1.2.0-mp0.4.0.zip -d ~/.copilot/skills/

# A plugin: unzip, then install from the folder
unzip example-my-plugin-1.0.0.zip -d ~/copilot-plugins/
copilot plugin install ~/copilot-plugins/example-my-plugin
```

### VS Code

VS Code supports Claude-format plugins and marketplaces through **Agent
Plugins**.

**Marketplace:**

```mermaid
flowchart LR
    a["Agent Customizations<br/>editor"] --> b["Browse"] --> c["Source menu"] --> d["Configure<br/>Marketplaces"] --> e["Add Marketplace"] --> f["Enter<br/>&lt;owner&gt;/&lt;repo&gt;"]
```

1. Open the **Agent Customizations** editor from the Chat view.
2. Choose **Browse**, open the source menu, then **Configure Marketplaces →
   Add Marketplace**.
3. Enter `<owner>/<repo>`.
4. Install plugins from the list.

**Or add it in Settings.** VS Code keeps its marketplace list in a setting,
which is quicker when the Browse view isn't showing:

1. Open Settings (from the Chat view's **⋯** menu, choose **Chat Settings**)
   and search for `marketplace`.
2. Make sure **Chat › Customizations › Marketplace: Enabled** is ticked. It
   switches the Agent Customizations editor to the **Browse** view used above.
3. Under **Chat › Plugins: Marketplaces**, the list of marketplaces VS Code
   checks, select **Add Item**.
4. Enter `<owner>/<repo>` and press Enter. A full Git URL (`https://…git` or
   `git@…`) works too, optionally ending in `#<branch>`.

![VS Code Settings searched for marketplace: 1 the search box, 2 the Marketplace Enabled checkbox, 3 the Plugins Marketplaces list, 4 Add Item](../images/copilot/vscode-marketplace-settings.png)

Both settings are marked *Preview* or *Experimental*, so their names may
change.

If plugins don't appear, check that the `chat.plugins.enabled` setting is on.

**Manual:**

- **Plugin:** unzip it, then in **Agent Customizations → Plugins**, choose
  **+** next to *User* or *Workspace* and pick the folder. Or run **Chat:
  Install Plugin from Source** from the Command Palette.
- **Skill:** unzip it into any of the skills folders below. VS Code checks
  all of them by default.

| Scope | Folders |
|---|---|
| Just you, every project | `~/.copilot/skills/`, `~/.agents/skills/`, `~/.claude/skills/` |
| One repository, shared with everyone who clones it | `.github/skills/`, `.agents/skills/`, `.claude/skills/` in that repository |

`~/.agents/skills/` is the most useful choice for a personal skill, because
Codex and other agents read it too.

**Using a different folder.** VS Code calls this list **Agent Skills
Locations**, and you can add to it:

1. In the Chat view, select the **⋯** button at the top. Its menu has
   **Chat Settings**.

   ![The top of the VS Code Chat view with the ⋯ button highlighted](../images/copilot/vscode-chat-more-menu.png)

2. Settings opens filtered to chat (`@feature:chat`). Under **Chat**, select
   **Context**.
3. Find **Chat: Agent Skills Locations**. It lists every folder VS Code
   checks, each set to `true`.
4. Select **Add Item** and enter the folder that *contains* your skill
   folders (for `my-skills/<skill>/SKILL.md`, enter `my-skills`). Relative
   paths start from the root of your workspace.

   ![VS Code Settings: 1 Context, 2 the Agent Skills Locations list, 3 Add Item](../images/copilot/vscode-skills-locations.png)

Folders added here are only read by VS Code's own chat agent. Copilot CLI and
other agents running inside VS Code keep their own folders; the
**Migrations** tab in the Agent Customizations editor helps move skills to a
folder they read.

### Visual Studio and JetBrains

Both use **skills** only. Unzip the release ZIP into one of the folders
above. Visual Studio also reads `~/.claude/skills/` and `.claude/skills/`.

- **Visual Studio** needs Visual Studio 2026 version 18.5 or later.
- **JetBrains** needs a recent GitHub Copilot plugin, with skills turned on
  under **Settings → GitHub Copilot → Chat → Agent**.

### github.com

On github.com in your browser, Copilot's cloud agent and code review use
skills **committed to a repository** in `.github/skills/`. Add a skill to a
repository you work in by unzipping it into that folder and committing it.

With [GitHub CLI](https://cli.github.com) 2.90 or later, `gh skill` can do
this for you:

```
gh skill install <owner>/<repo> example-budget-review --scope project
```

`gh skill` is in preview. Run `gh skill install --help` for the current
options.

### For GitHub enterprise owners

Enterprise owners can pre-approve this marketplace and turn plugins on for
everyone through `copilot/managed-settings.json` in the enterprise's
`.github-private` repository. The keys are `extraKnownMarketplaces`,
`enabledPlugins`, and `strictKnownMarketplaces`.

---

## Microsoft 365 Copilot

Skills in Microsoft 365 Copilot need a **Microsoft Copilot (Premium)**
license. They aren't in the free Copilot Chat (Basic). Plugins can't be
installed; for a plugin, install the skills inside it (see the
[overview](README.md#using-a-skill-from-inside-a-plugin)).

The steps below are for the **web browser**
([m365.cloud.microsoft](https://m365.cloud.microsoft)), and the screenshots
are from it. The **Microsoft 365 Copilot desktop app** has the same pages, but
menus may sit in slightly different places. Red boxes show what to click, and
the numbers match the steps.

### Manual

Microsoft requires `SKILL.md` at the **top** of the ZIP, so **re-zip the
release ZIP flat first.** The [overview](README.md#whats-inside-a-zip) shows
how. A skill with no other files can be uploaded as its `SKILL.md` alone.

```mermaid
flowchart LR
    z["Release ZIP"] --> r["Re-zip flat<br/>(SKILL.md at top)"] --> a["Sidebar: Agents"] --> b["Plugins page"] --> c["▾ beside<br/>New agent"] --> d["Upload skill"]
```

1. Select **Agents** in the sidebar.

   ![The Copilot sidebar with Agents highlighted](../images/copilot/m365-sidebar-agents.png)

2. This opens the **Plugins** page, and **Plugins** now appears in the
   sidebar too. Select the small **▾** arrow beside **New agent**, not the
   **New agent** button itself, and choose **Upload skill**.

   ![The Copilot Plugins page: 1 Plugins in the sidebar, 2 the arrow beside New agent, 3 Upload skill](../images/copilot/m365-plugins-upload-skill.png)

3. Select the flat ZIP.

> **Not in Settings.** Settings (from the **⋯** menu, or the gear by your
> name) has an **Agents & skills** page, which looks like the place to add a
> skill. It isn't: it only lists agents that need permission to reach outside
> data, and has no upload option.
>
> ![Copilot Settings, Agents & skills, outlined in amber: this page has no way to add a skill](../images/copilot/m365-settings-not-here.png)

If an upload is rejected, check that `SKILL.md` is saved as UTF-8 **without** a
byte-order mark. The ones in this repository are.

### For Microsoft 365 admins

Admins see and control skills, plugins, and MCP servers in the **Microsoft 365
admin center → Agents → Tools**, where each can be blocked or unblocked, and
can deploy skills for the organization from there.

### Copilot Studio

For agents built in Copilot Studio on the Microsoft Copilot harness: open the
agent, then **Build → Skills → Add skill → Upload a skill**, and select the
flat ZIP or a `SKILL.md`.

## References

- [Finding and installing plugins for Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/plugins-finding-installing) and the [CLI plugin reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference)
- [Agent plugins in VS Code](https://code.visualstudio.com/docs/copilot/customization/agent-plugins) and [agent skills in VS Code](https://code.visualstudio.com/docs/copilot/customization/agent-skills)
- [Agent skills in Visual Studio](https://learn.microsoft.com/en-us/visualstudio/ide/copilot-agent-skills)
- [About agent skills (GitHub)](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) and [`gh skill install`](https://cli.github.com/manual/gh_skill_install)
- [Enterprise plugin controls](https://github.blog/changelog/2026-10-28-repository-plugin-defaults-and-enterprise-plugin-controls-generally-available)
- [Create and edit skills in Microsoft 365 Copilot](https://support.microsoft.com/en-us/microsoft-365-copilot/create-edit-skills-copilot)
- [Agent tools in the Microsoft 365 admin center](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/agent-tools-overview)
- [Add a skill in Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/skills-add-existing)
