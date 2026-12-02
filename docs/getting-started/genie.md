# Genie (Databricks)

Databricks' Genie family has three members. They all work with your organization's data in
Databricks, but they take skills differently:

| Product | What it is | Desktop app | Web browser | Marketplace | Manual |
|---|---|---|---|---|---|
| [**Genie Code**](#genie-code) | Coding agent inside the Databricks workspace (formerly *Databricks Assistant*) | ❌ | ✅ | ❌ | ✅ Skills |
| [**Genie One**](#genie-one) | The everyday "AI coworker" for business users (formerly *Databricks One*) | ✅ macOS, Windows | ✅ | ❌ (skill sharing in beta) | ✅ Skills |
| [**Genie Agents**](#genie-agents) | Curated data agents for one subject area (formerly *Genie Spaces*) | via Genie One | ✅ | ❌ | ❌ No skills, MCP only |

None of them can install the Claude-format **plugins** in this marketplace.
For a plugin, install the skills inside it (see the
[overview](README.md#using-a-skill-from-inside-a-plugin)), and ask a
workspace admin about any MCP servers it uses.

> **Genie Code and Genie One share skills.** Both read the same workspace
> folders. A skill you add in one shows up in the other.

## Where skills live

Each skill is its own folder with `SKILL.md` directly inside it:

| Scope | Workspace folder |
|---|---|
| Just you | `/Users/<your-email>/.assistant/skills/<skill>/` |
| Everyone in the workspace (workspace admins only) | `/Workspace/.assistant/skills/<skill>/` |

A workspace-level skill replaces any existing workspace skill with the same
name, for everyone.

## Before you start: unzip

Genie uploads **folders, not ZIPs**. Download the skill's release ZIP from the
[Releases page](https://github.com/<owner>/<repo>/releases/latest)
and unzip it. You'll upload the `example-<skill>/` folder inside.

---

## Genie Code

Genie Code lives in the Databricks workspace, in your web browser. The
screenshots below are from the Databricks web UI. Red boxes show what to
click, and the numbers match the steps.

### Open Customizations

1. Open the Genie Code pane with the **Genie Code** button at the top right of
   the workspace. It's also available from any notebook or editor.

   ![The top bar of the Databricks workspace with the Genie Code button highlighted](../images/genie/genie-code-open.png)

2. In the pane, open the **⋮** menu and choose **Customizations**.

   ![The Genie Code pane: 1 the ⋮ menu, 2 Customizations](../images/genie/genie-code-menu-customizations.png)

Customizations has three sections: **Skills**, **Instructions** (standing
guidance Genie Code always follows) and **Connectors** (MCP servers and other
tools).

### Manual (web)

```mermaid
flowchart LR
    a["Genie Code pane<br/>⋮ → Customizations"] --> c["Skills"] --> d["New"] --> gWho for?
    g -->|Just me| h["Just for me →<br/>Upload from computer"]
    g -->|"Everyone<br/>(admins)"| i["For everyone in this workspace →<br/>Upload from computer"]
    h --> f["Pick the unzipped<br/>example- folder → Upload"]
    i --> f
```

1. In **Customizations**, select **Skills**, then **New**.
2. The menu is split by **who the skill is for**. Under **Just for me**,
   choose **Upload from computer**. Workspace admins can use **Upload from
   computer** under **For everyone in this workspace** instead, to give it to
   everyone.

   ![Customizations, Skills: 1 Skills, 2 New, 3 Upload from computer under Just for me](../images/genie/genie-code-skills-upload.png)

3. Drag in the unzipped `example-<skill>` folder, or use **Browse folders**, and
   select **Upload**.
4. Check it arrived: search for it on the **Skills** page. The list starts
   filtered to **Enabled** skills; if yours is missing, select **Reset
   filters**.

   ![The Skills page: 1 the search box, 2 the Enabled filter and Reset filters](../images/genie/genie-code-skills-list.png)

The **Create with Genie** items are for writing your own skill, and aren't
needed here.

Changes apply to **new** chats. If a skill looks out of date, refresh the
browser tab.

### Manual (Databricks CLI)

If you use the [Databricks CLI](https://docs.databricks.com/dev-tools/cli/):

```
unzip example-budget-review-1.2.0-mp0.4.0.zip
databricks workspace import-dir ./example-budget-review \
  "/Users/<your-email>/.assistant/skills/example-budget-review"
```

Add `--overwrite` when updating. Afterwards, open the skill in **Customizations
→ Skills** to check it came through intact. The CLI is built for notebooks,
so confirm `SKILL.md` kept its name and contents.

### Keeping skills in another folder

You can keep skills anywhere in the workspace and register the **parent**
folder: **Customizations → Skills → New → Add from workspace folder** (under
**Just for me**). Pick the folder that *contains* the skill folders, not a
skill folder itself. Registered folders apply only to you.

![Customizations, Skills: 1 Skills, 2 New, 3 Add from workspace folder](../images/genie/genie-code-skills-workspace-folder.png)

### Connections (MCP)

Genie Code can use MCP servers. Open **Customizations → Connectors** to see
the ones available to you, and filter by **Connected** or **Not connected**,
or by where each comes from: **System**, **Workspace** or **Marketplace**.

![Customizations, Connectors: 1 Connectors, 2 the System, Workspace and Marketplace filters](../images/genie/genie-code-connectors.png)

Your workspace admin controls which servers are available, and you connect
the ones you need. (Databricks documents an **Add MCP server** option here;
if you don't see it, your admin manages servers for you.) Servers must be
hosted online or as a Databricks App; servers that run on your own computer
aren't supported.

---

## Genie One

Genie One is available in a **web browser**, as a **desktop app** for macOS
and Windows, on mobile (preview), and in Slack (`@Genie`). The desktop app
works the same as the web version, so the steps are the same in both.

### Manual

```mermaid
flowchart LR
    a["Sidebar<br/>Customizations"] --> b["Skills"] --> c["+ New"] --> d["Upload from<br/>computer"] --> e["Pick the unzipped<br/>example- folder"]
```

1. Open **Customizations** in the sidebar.

   ![The Genie One sidebar with Customizations highlighted](../images/genie/genie-one-sidebar.png)

2. Select **Skills**, then **+ New**, then **Upload from computer**.

   ![Genie One Customizations: 1 Skills, 2 New, 3 Upload from computer](../images/genie/genie-one-skills-upload.png)

3. Select the unzipped `example-<skill>` folder. You can also select a folder
   containing several skills, or individual `SKILL.md` files.
4. Check it arrived: the **Skills** list starts filtered to **Owned by me**.
   If you can't find a skill, select **Reset filters**.

Unlike Genie Code, Genie One's **+ New** menu has no *for everyone* option: a
skill you upload here is just for you. To give a skill to the whole workspace,
an admin uploads it from [Genie Code](#manual-web). **Create with Genie** is
for writing your own skill, and isn't needed here.

Skills from Genie Code show up here automatically and are on by default.
Workspace skills are read-only in Genie One. Call a skill directly with
`/<skill-name>`.

Limits: text files only, up to three folder levels deep, and 50 files per
skill.

### Connections (MCP)

Genie One has the same **Customizations → Connectors** page as Genie Code,
with the same filters. The servers your admin makes available can be
connected from either.

![Genie One Customizations: 1 Connectors, 2 the System, Workspace and Marketplace filters](../images/genie/genie-one-connectors.png)

### Sharing skills (beta)

Once an admin turns it on, Genie One can **publish** a skill to a Unity
Catalog location so others can install it from **+ → Skills → Browse skills**.
This is the closest Genie has to a marketplace. It needs two previews enabled:
**Enhanced Unity AI Gateway** (account admin) and **Unity Gateway skills in
Genie** (workspace admin).

---

## Genie Agents

Genie Agents (formerly Genie Spaces) are data agents that a data team builds
for one subject area, such as sales data or support tickets. You
use them in the browser or through Genie One.

**They don't use skills.** A Genie Agent is customized by its author with
instructions, example SQL, and trusted data, not with `SKILL.md`. This
marketplace's skills don't apply to it.

**They can use MCP.** An agent's author can add connections under the agent's
**Sources** tab → **Add**, choosing Databricks connectors or MCP servers your
admin has registered. If a plugin in this marketplace includes an MCP server a
Genie Agent should use, ask your Databricks admin to register it.

## References

- [Extend Genie Code with agent skills](https://docs.databricks.com/aws/en/genie-code/skills)
- [Genie Code MCP servers](https://docs.databricks.com/aws/en/genie-code/mcp)
- [Genie One](https://docs.databricks.com/aws/en/genie-one), [desktop app](https://docs.databricks.com/aws/en/genie-one/desktop), and [skills](https://docs.databricks.com/aws/en/genie-one/skills)
- [Set up a Genie Agent](https://docs.databricks.com/aws/en/genie-agents/set-up) and [external tools](https://docs.databricks.com/aws/en/genie-agents/external-tools)
- [Workspace CLI commands](https://docs.databricks.com/aws/en/dev-tools/cli/reference/workspace-commands)
