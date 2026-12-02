# Claude

Claude by Anthropic comes in three forms: **Claude chat**, **Claude Desktop**
(chat, Cowork, and Code in one app), and **Claude Code**. All of them can use
this marketplace's skills **and** plugins.

| Surface | Desktop app | Web browser | Marketplace | Manual (ZIP) |
|---|---|---|---|---|
| [**Claude chat** and **Cowork**](#claude-chat-and-cowork) | ✅ Claude Desktop | ✅ claude.ai | ✅ | ✅ Skills and plugins |
| [**Claude Code**](#claude-code) | ✅ Code tab in Claude Desktop, VS Code, JetBrains, terminal | ✅ claude.ai/code | ✅ | ✅ Skills and plugins |
| [**Whole organization**](#for-organization-owners) | | ✅ Admin settings on claude.ai | ✅ | ✅ |

> **Install once, use everywhere.** A plugin or skill added through
> **Customize** is saved to your Claude account. It then appears in chat on
> the web, desktop, and mobile, in Cowork, and in Claude Code. You only need
> the Claude Code steps for plugins you want in Claude Code alone.

Release ZIPs are covered in the [overview](README.md#getting-the-zip-files).
**For Claude, always use the ZIP exactly as downloaded.** Don't re-zip it.

---

## Claude chat and Cowork

The **Claude Desktop** app (macOS, Windows) and **claude.ai** in a web browser
use the **same Customize pages**, and the steps are identical in both. On the
web you can go straight to
[claude.ai/customize/plugins](https://claude.ai/customize/plugins) or
[claude.ai/customize/skills](https://claude.ai/customize/skills).

The screenshots below are from Claude Desktop for Mac. Red boxes show what to
click, and the numbers match the steps.

### Before you start

Skills need **Code execution and file creation** turned on, under
**Settings → Capabilities** (sometimes labelled *Create and edit files*). On a
Team or Enterprise plan, an organization owner may have to allow it first.

### Find Customize

**Customize** is the last item in the sidebar's main list.

![Claude Desktop sidebar with Customize highlighted at the bottom of the list](../images/claude/desktop-sidebar-customize.png)

### The Customize page

Everything you add to Claude is managed from this one page.

![The Customize page with three areas highlighted: the Skills, Connectors and Plugins tabs; the Yours and Discover switch; and the Add button](../images/claude/customize-overview.png)

1. **Skills · Connectors · Plugins** chooses what you're looking at. A skill
   is a single set of instructions. A plugin is a bundle that can hold several
   skills and connectors. Connectors link Claude to other services; you don't
   need that tab for anything in this guide.
2. **Yours · Discover** switches between what you already have (*Yours*) and
   what you can add (*Discover*). Plugins from a marketplace you've added
   appear under *Discover*.
3. **Add** opens a menu, and **the menu depends on the tab you're on**:

| Tab | Add menu item | Use it to |
|---|---|---|
| **Plugins** | **Add marketplace** | Connect this marketplace, so you can install its plugins and get updates. **Recommended.** |
| **Plugins** | **Manage marketplaces** | See, refresh or remove marketplaces you've added |
| **Plugins** | **Upload plugin** | Install a plugin from a release ZIP by hand |
| **Skills** | **Upload skill** | Install a skill from a release ZIP by hand |

The other items (*Create a plugin*, *Create a skill*, *Create with Claude*,
*Record your screen*) are for writing your own, and aren't needed here.

> **Can't find Upload skill?** You're on the **Plugins** tab. Switch to
> **Skills** first; the Add menu changes with it.

### Marketplace

```mermaid
flowchart LR
    a["Customize<br/>(sidebar)"] --> b["Plugins tab"] --> c["Add"] --> d["Add marketplace"]
    d --> e["Enter<br/>&lt;owner&gt;/&lt;repo&gt;<br/>then Sync"]
    e --> f{"Asked to<br/>connect GitHub?"}
    f -->|Yes| g["Connect GitHub and allow the<br/>Claude GitHub App on the repo"] --> h["Discover → Add<br/>the plugins you want"]
    f -->|No| h
```

1. Open **Customize**, then the **Plugins** tab.
2. Select **Add**, then **Add marketplace**.

   ![Customize, Plugins tab, Add menu open: 1 Plugins tab, 2 Add button, 3 Add marketplace](../images/claude/customize-plugins-add-marketplace.png)

3. In the **URL** box, enter `<owner>/<repo>`, or pick it from the list if you've
   already connected GitHub. A full Git repository URL works too. Then select
   **Sync**.

   ![The Add marketplace dialog: 1 the URL box, 2 the Sync button](../images/claude/customize-add-marketplace-dialog.png)

4. The repository is private, so Claude may show **Connect GitHub** or
   **Install the Claude GitHub App**. Follow it and grant access to
   `<owner>/<repo>`.
5. On the **Plugins** tab, switch to **Discover**, find the plugins you want,
   and select **Add** on each.

If your organization owner has already added the marketplace for everyone,
its plugins are already listed under **Discover** and you can skip to step 5.

To check for updates or remove the marketplace later, use
**Add → Manage marketplaces** on the same tab.

### Manual

Use the release ZIP **exactly as downloaded**. Don't unzip it.

```mermaid
flowchart LR
    z["Release ZIP<br/>(as downloaded)"] --> q{"Skill or<br/>plugin?"}
    q -->|Plugin| p["Customize → Plugins tab<br/>→ Add → Upload plugin"]
    q -->|Skill| s["Customize → Skills tab<br/>→ Add → Upload skill"]
```

#### Upload a plugin

1. Open **Customize**, then the **Plugins** tab. Select **Add**, then
   **Upload plugin**.

   ![Customize, Plugins tab, Add menu open: 1 Plugins tab, 2 Add button, 3 Upload plugin](../images/claude/customize-plugins-upload-plugin.png)

2. Drag the release ZIP onto the box, or click it to browse for the file. You
   can add several at once. Then select **Upload**.

   ![The Upload a plugin page: 1 the drop box, 2 the Upload button](../images/claude/customize-upload-plugin.png)

The page accepts `.zip` and `.plugin` files. Our plugin ZIPs already contain
the `.claude-plugin/plugin.json` it asks for.

#### Upload a skill

1. Open **Customize**, then the **Skills** tab. Select **Add**, then
   **Upload skill**.

   ![Customize, Skills tab, Add menu open: 1 Skills tab, 2 Add button, 3 Upload skill](../images/claude/customize-skills-upload-skill.png)

2. Drag the release ZIP onto the box, or click it to browse for the file. You
   can add several at once. Then select **Upload**.

   ![The Upload a skill page: 1 the drop box, 2 the Upload button](../images/claude/customize-upload-skill.png)

3. Find the skill under **Yours** on the **Skills** tab and make sure its
   toggle is on.

The page also accepts a lone `.md` file or a `.skill` file, but **always
upload the ZIP**: a skill's `SKILL.md` on its own leaves behind the reference
files and scripts packed alongside it.

To update a manually installed package, delete it and upload the new ZIP.

### What works where

Chat and Cowork use each plugin's **skills, commands, and remote
connectors**. Plain chat ignores a plugin's sub-agents, hooks, and local MCP
servers. Cowork also runs on the web, but anything that touches files on your
computer needs the desktop app open.

---

## Claude Code

Claude Code is Claude's coding agent. It runs in several places. The ones on
your computer share settings: install a plugin in one and it's in all of them.

| Where | Kind | How to install |
|---|---|---|
| **Code tab** in Claude Desktop | Desktop app | [Desktop app and VS Code](#desktop-app-and-vs-code) |
| **VS Code** extension | Desktop app | [Desktop app and VS Code](#desktop-app-and-vs-code) |
| **JetBrains** IDEs, **terminal** | Desktop app | [Terminal and JetBrains](#terminal-and-jetbrains) |
| **Claude Code on the web**, [claude.ai/code](https://claude.ai/code) | Web browser | [Claude Code on the web](#claude-code-on-the-web) |

### Desktop app and VS Code

- **Claude Desktop, Code tab:** click **+** next to the prompt box, then
  **Add plugins**. Older versions have it under **Plugins → Browse plugins**.
  The Code tab is the **</>** button at the top of the sidebar.

  ![Top of the Claude Desktop sidebar with the Code button highlighted](../images/claude/desktop-code-tab.png)

- **VS Code:** type `/plugins` in the Claude panel to open **Manage plugins**.
  Add the marketplace on the **Marketplaces** tab, then use **Install** on the
  **Plugins** tab.

If a screen doesn't offer **Add marketplace**, run the terminal command below
once. Every Claude Code app on your computer shares it.

### Terminal and JetBrains

JetBrains has no plugin browser of its own, so use its built-in terminal.

```
claude plugin marketplace add <owner>/<repo>
claude plugin install <plugin>@<marketplace-name>
```

Or inside a Claude Code session:

```
/plugin marketplace add <owner>/<repo>
/plugin install <plugin>@<marketplace-name>
```

Installing asks for a **scope**: *user* (just you, every project), *project*
(everyone working in this repository), or *local* (just you, this
repository). Check the result with `/plugin`.

**GitHub access.** Claude Code uses the git sign-in already on your computer,
such as `gh auth login` or an SSH key, and never prompts for one. If adding
the marketplace fails with an access error, run `gh auth login` first. For
automatic background updates, also set `GITHUB_TOKEN` or `GH_TOKEN`.

### Manual

**Skill:** unzip the release ZIP into a skills folder. It already contains the
`<skill>/` folder.

| Scope | Folder |
|---|---|
| Just you, every project | `~/.claude/skills/` |
| One project, shared through its repository | `.claude/skills/` in that project |

```
unzip example-budget-review-1.2.0-mp0.4.0.zip -d ~/.claude/skills/
```

**Plugin:** unzip it and load it for one session:

```
unzip example-my-plugin-1.0.0.zip -d ~/claude-plugins/
claude --plugin-dir ~/claude-plugins/example-my-plugin
```

For a permanent install, use the marketplace, or upload the ZIP through
[Customize](#manual), which also reaches Claude Code.

### Claude Code on the web

Cloud sessions at [claude.ai/code](https://claude.ai/code) don't see what you
installed on your computer. They use your **account's** plugins and skills, so
install through [Customize](#claude-chat-and-cowork) and start a new session.
Skills committed to a repository's `.claude/skills/` folder are also picked up
in that repository.

---

## For organization owners

Owners of a Claude **Team** or **Enterprise** organization can provide plugins
to every member, in chat, Cowork, and Claude Code, under
**Organization settings → Plugins & skills**. The plain *Admin* role doesn't
see this page; you need *Owner* or *Primary Owner*.

**Marketplace (recommended):**

1. **Add → Sync from GitHub → Connect to GitHub.**
2. Choose `<owner>/<repo>`. If it isn't listed, choose **Install
   the Claude GitHub App** and give it access to the repository.
3. Leave **Sync automatically** on, so every merge to `main` updates members.
4. Set **Default access** and select **Create**.

Members don't need their own access to the repository with this route. For
each plugin, choose *Not available*, *Available to install*, *Installed by
default*, or *Required*. Enterprise can set this per group.

**Manual:** **Add → Upload plugin** or **Upload a skill**, using release ZIPs
as downloaded.

The **Policy** tab controls whether members may upload their own skills and
add their own marketplaces.

## References

- [Discover and install plugins (Claude Code)](https://code.claude.com/docs/en/discover-plugins)
- [Claude Code skills](https://code.claude.com/docs/en/skills)
- [Claude Code desktop app](https://code.claude.com/docs/en/desktop)
- [Plugins overview](https://claude.com/docs/plugins/overview) and [platform support](https://claude.com/docs/plugins/platform-support)
- [Install plugins in Cowork](https://claude.com/docs/cowork/guide/plugins)
- [Using skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude)
- [Manage plugins for your organization](https://claude.com/docs/plugins/admin) and [sync from GitHub](https://claude.com/docs/plugins/org-sync)
