# ChatGPT

OpenAI's agents come in two forms: **ChatGPT**, the assistant, and
**Codex**, its coding agent. ChatGPT and Codex share one **Plugins
Directory**, so a plugin installed for one is available to the other.

| Surface | Desktop app | Web browser | Marketplace | Manual (ZIP) |
|---|---|---|---|---|
| [**ChatGPT**](#chatgpt) | ✅ macOS, Windows | ✅ chatgpt.com | ✅ Imported by a workspace admin | ✅ Plugins (any plan); skills (business plans) |
| [**Codex**](#codex) | ✅ CLI, IDE extension, ChatGPT desktop app | ❔ Not documented | ✅ Codex CLI and ChatGPT desktop app | ✅ Skills |

**Plugins** are on every ChatGPT plan, including Free. **Skills** need a
**Business, Enterprise, Healthcare, or Edu** workspace; on any other plan the
Skills tab says *Skills aren't available for this account*. In a workspace,
your admin decides who can use, upload, and share both. If an option below is
missing, ask your admin.

Release ZIPs are covered in the [overview](README.md#getting-the-zip-files).

---

## ChatGPT

The ChatGPT **desktop app** (macOS, Windows) and **chatgpt.com** in a web
browser share the same **Plugins** area in the sidebar. A plugin installed in
one is available in the other, and on mobile.

The screenshots below are from chatgpt.com. Red boxes show what to click, and
the numbers match the steps.

![The ChatGPT sidebar with Plugins highlighted](../images/chatgpt/chatgpt-sidebar-plugins.png)

The **Plugins** page has two tabs at the top:

- **Plugins** is the directory of plugins you can install. Its **Add** menu
  has **Upload plugin archive**, for installing one of our plugin ZIPs by hand.
- **Skills** is where your skills live, with its own **Add** menu for
  uploading one.

There's less here than in Claude: you can't add a marketplace yourself. Our
plugins appear in the directory only after a workspace admin
[imports the marketplace](#for-workspace-admins).

> **Desktop only plugins.** A plugin that includes an MCP server (a
> connection to another system), whether it runs on your computer or online,
> shows a **Desktop only** label. You can find it on the web, but you have to
> install and use it in the desktop app.

### Marketplace

ChatGPT users can't add a marketplace themselves. A **workspace admin**
imports this repository once, and its plugins then appear in everyone's
Plugins Directory.

```mermaid
flowchart LR
    a["Sidebar<br/>Plugins"] --> b["Find an example- plugin<br/>in the directory"] --> c["Install plugin"] --> d{"Plugin needs<br/>an app?"}
    d -->|Yes| e["Connect"] --> f["Use it: @mention, or<br/>+ → Plugins in the composer"]
    d -->|No| f
```

1. Open **Plugins** in the sidebar.
2. Search for the `example-` plugin you want, then select the **+** beside it (or open it and
   choose **Install plugin**).

   ![The ChatGPT plugin directory: 1 the search box, 2 the + button that installs a plugin](../images/chatgpt/chatgpt-plugins-directory.png)

3. If the plugin uses an app or service, choose **Connect** and sign in.
4. Use it by `@`-mentioning it, or with **+ → Plugins** in the message box.

### Manual

Use the release ZIP exactly as downloaded.

#### Upload a plugin

1. In the sidebar, open **Plugins**.
2. On the **Plugins** tab, select **Add**, then **Upload plugin archive**, and
   choose the ZIP.

   ![The ChatGPT Plugins tab: 1 the Plugins tab, 2 the Add button, 3 Upload plugin archive](../images/chatgpt/chatgpt-plugins-upload-archive.png)

The other two items, **Create plugin** and **Add custom MCP server**, are for
building your own and aren't needed here. In a workspace, the admin's
*Upload plugins* permission must be on. A plugin with an MCP server is
[Desktop only](#chatgpt), so install it from the desktop app.

#### Upload a skill

Skills need a business plan (see the top of this page). If yours doesn't have
them, the Skills tab looks like this:

![The ChatGPT Skills tab on a Free account: 1 the Skills tab, 2 the message Skills aren't available for this account](../images/chatgpt/chatgpt-skills-unavailable.png)

Otherwise:

```mermaid
flowchart LR
    a["Sidebar<br/>Plugins"] --> c["Skills tab"] --> d["Add"] --> e["Upload from<br/>your computer"]
```

1. Download the skill's release ZIP.
2. In the sidebar, open **Plugins**.
3. Select the **Skills** tab, then **Add**, then **Upload from your
   computer**, and choose the ZIP.

   ![The Plugins page in ChatGPT: 1 the Skills tab, 2 the Add button, 3 Upload from your computer](../images/chatgpt/chatgpt-skills-upload.png)

4. ChatGPT scans every upload. A skill marked **Needs review** or **Blocked**
   has to be cleared by your admin.

If the upload is rejected, [re-zip it flat](README.md#whats-inside-a-zip) so
`SKILL.md` is at the top of the ZIP, and try again.

The other two items, **Create with chat** and **Create with editor**, are for
writing your own skill, and aren't needed here.

ChatGPT then uses the skill whenever it's relevant. To update it, delete it
and upload the new ZIP.

### For workspace admins

**Import this marketplace** at [admin.openai.com](https://admin.openai.com):

1. Open the workspace, then **Plugins → Add → Import marketplace**.
2. Enter `https://github.com/<owner>/<repo>`. Leave **Path**
   empty and **Branch/tag/commit** blank to track `main`.
3. Your GitHub account must be able to read the repository, and your
   GitHub organization may need to approve OpenAI's access.

ChatGPT reads `.claude-plugin/marketplace.json` directly. It re-syncs daily, or
immediately with **Sync now**. Imported plugins start as **Available**; set
any to **Installed** under **Workspace settings → Plugins** to turn them on for
everyone. Deleting the imported marketplace removes all its plugins.

**Permissions** are under **Workspace settings → Permissions & roles**:

| Area | Toggles |
|---|---|
| Skills | Enable skills, Enable skill uploading, Share skills, Publish skills to workspace, Enable skills installing |
| Plugins | Use plugins, Upload plugins, Create plugins with MCPs, Share plugins, Publish plugins to workspace |

---

## Codex

Codex runs in the **terminal (CLI)**, as an **IDE extension** (VS Code and
others), and inside the **ChatGPT desktop app**.

| Where | Plugins | Skills |
|---|---|---|
| Codex CLI | ✅ | ✅ |
| Codex in the ChatGPT desktop app | ✅ | ✅ |
| IDE extension | ❌ | ✅ |
| Codex on the web (cloud) | ❔ Not documented | ❔ Not documented |

### Marketplace

Codex reads this repository's `.claude-plugin/marketplace.json`:

```
codex plugin marketplace add <owner>/<repo>
```

Then install:

- **Codex CLI:** run `/plugins` in a session, install from the list, and
  start a new session.
- **ChatGPT desktop app:** restart the app, open the **Plugins Directory**,
  and install from there.

Codex reaches the private repository with your normal git sign-in. If adding
it fails, sign in with `gh auth login`, or use the SSH URL
`git@github.com:<owner>/<repo>.git`.

Update with `codex plugin marketplace upgrade`.

### Manual

Unzip a skill's release ZIP into a skills folder. It already contains the
`<skill>/` folder.

| Scope | Folder |
|---|---|
| Just you | `~/.agents/skills/` |
| One repository | `.agents/skills/` in that repository |

```
unzip example-budget-review-1.2.0-mp0.4.0.zip -d ~/.agents/skills/
```

Codex picks up new skills automatically; restart it if one doesn't appear.
Call a skill with `$` or `/skills`.

## References

- [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)
- [Plugins in ChatGPT](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt)
- [Importing a plugin marketplace (admins)](https://help.openai.com/en/articles/20001504)
- [Build skills (Codex)](https://learn.chatgpt.com/docs/build-skills)
- [Plugins (Codex)](https://learn.chatgpt.com/docs/plugins) and [building plugins](https://developers.openai.com/codex/plugins/build)
