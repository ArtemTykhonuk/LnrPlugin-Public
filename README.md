<p align="center">
  <img src="assets/lnr-icon.svg" alt="Lnr Logo" width="80" height="80">
</p>

<h1 align="center">Lnr — Linear for JetBrains IDEs</h1>

<p align="center">
  <a href="https://linear.app">Linear</a> issue tracking and project management inside your JetBrains IDE.<br>
  Browse, create and edit issues, start work on a Git branch, follow cycles and your inbox, and draft descriptions with AI, without leaving the editor.
</p>

<p align="center">
  <a href="https://plugins.jetbrains.com/plugin/30909-lnr"><img src="https://img.shields.io/jetbrains/plugin/v/30909-lnr.svg?label=Marketplace&color=6C63FF" alt="JetBrains Marketplace"></a>
  <a href="https://plugins.jetbrains.com/plugin/30909-lnr"><img src="https://img.shields.io/jetbrains/plugin/d/30909-lnr.svg?color=6C63FF" alt="Downloads"></a>
  <a href="https://plugins.jetbrains.com/plugin/30909-lnr/reviews"><img src="https://img.shields.io/jetbrains/plugin/r/rating/30909-lnr?color=6C63FF" alt="Rating"></a>
</p>

<p align="center">
  <a href="#-getting-started">Getting started</a> ·
  <a href="#-features">Features</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="https://github.com/ArtemTykhonuk/LnrPlugin-Public/issues">Issues</a>
</p>

---

## 🎉 What's new in 1.4.0

- **One Issues view** — a List / Board switch replaces the separate Board tab. Start from *My issues*, *All issues*, the *Active cycle* or one of your Linear custom views, and filter by team, status, assignee, priority and label.
- **Edit in place** — change status, priority, assignee, labels, project, cycle, estimate, due date and parent from pickers in the issue view. Each change is saved at once and the issue stays open. Descriptions and comments render Markdown.
- **Start Work** — one action creates and checks out the issue's branch, assigns the issue to you and moves it to its first started status. In a project with a Linear task server it also makes the issue the active task in Tasks & Contexts. Each step can be turned off in the settings.
- **Open Task** — the IDE's *Open Task* popup lists every open Linear issue, not only the ones assigned to you, and finds an issue by part of a title word or by its number.
- **Issue menu** — right-click any issue for Start Work, Open in Linear, copy actions, Change Status, Set Priority, Assign To and Subscribe. Every action can be given a shortcut in the keymap.
- **Current issue in the status bar** — shows the Linear issue of the branch you are on, next to your unread count.
- **Inbox** — every kind of notification, snooze, and a balloon when new notifications arrive.
- **Create Issue** — Linear issue templates, label groups, *Create more*, and *Create Linear Issue from Selection* in the editor.
- **Fixes** — the issue view no longer jumps to the top on refresh, saving no longer closes the issue, and the due date can be cleared.

Some defaults changed in this release: the Issues tab opens on *My issues* with closed issues hidden, **Create Branch** became **Start Work**, and **Refresh** no longer has a default shortcut. See [CHANGELOG.md](CHANGELOG.md) for the full list.

---

## ✨ Features

### Issues: list and board
- **One Issues view** — a list grouped by status, or a kanban board with a column per status. Your choice is remembered.
- **View sources** — *My issues*, *All issues*, the *Active cycle*, or any of your Linear custom views (read-only in the IDE).
- **Filter and search** — by team, status, assignee, priority and label, in one team or across all of them. Type an identifier such as `ENG-123` to go straight to that issue.
- **Drag and drop** — drag an issue to another status in the list or on the board.
- **Issue menu** — right-click for Start Work, Open in Linear, Copy Branch Name / Issue ID / Issue URL, Change Status, Set Priority, Assign To, Subscribe and Delete.

### Issue view
- **Edit in place** — status, priority, assignee, labels, project, cycle, estimate, due date and parent each change from a picker and save at once.
- **Markdown** — descriptions and comments are rendered; the title and description edit in place.
- **Comments** — threaded replies, emoji reactions with a searchable picker, thread resolution, and a draft kept per issue. Send with `Cmd+Enter` / `Ctrl+Enter`.
- **Sub-issues, relations and pull requests** — browse and open them, and add or remove relations.
- **Attachments** — open, delete, and upload by file picker or drag and drop (25 MB per file).

### Create issues
- **Create Issue** — team, status, priority, assignee, labels, project, cycle, estimate, due date, parent and relations, with *Create more* for several in a row.
- **Templates** — your workspace's Linear issue templates, plus local templates you save yourself.
- **From the editor** — *Create Linear Issue from Selection* adds the selected code with its file path and line range.
- **AI descriptions** — generate a structured description from a title and a few words of context, using **JetBrains AI Assistant** or any **OpenAI-compatible** endpoint with your own key. Optional and off by default.

### Git workflow
- **Start Work** — creates and checks out the issue's branch, assigns the issue to you and moves it to its first started status. Each step can be turned off.
- **Active task** — in a project with a Linear task server, Start Work also makes the issue the active task in Tasks & Contexts.
- **Branch names** — Linear's own branch name, or your format with `{username}`, `{identifier}` and `{title}`.
- **Status bar** — shows the Linear issue of the branch you are on and your unread count.
- **Commit messages** — prefixed with the current issue identifier.

### Inbox and cycles
- **Inbox** — your Linear notifications with an unread badge in the status bar, mark as read, snooze and archive, and an optional balloon when new ones arrive.
- **Cycles** — a team's active, upcoming and past cycles (Linear's sprints) with dates, days left, progress and scope, and the issues in each.
- **Open in the IDE** — a `jetbrains://` link opens an issue in the Lnr tool window; **Settings → Tools → Lnr** shows the link for your IDE.

### Tasks & Contexts
- **Linear as a task server** — every open issue appears in the IDE's own *Open Task* (`Alt+Shift+N`) and *Switch Task* (`Alt+Shift+T`) popups. Search by title or issue number.
- **Context switching** — opening a task restores its editor tabs, bookmarks, breakpoints, run configurations and branch.
- **Close Task** — pick a workflow state from the issue's own team and it is written back to Linear.

> On IntelliJ IDEA, DataGrip and Rider **2026.2 and later**, install the free [Issue Trackers](https://plugins.jetbrains.com/plugin/11545-issue-trackers) plugin by JetBrains first; it is no longer bundled there. Earlier versions and WebStorm include it.

---

## 📸 Screenshots

| Board | Board with an issue open | Issue list with an issue open |
|:---:|:---:|:---:|
| ![Board](assets/screenshots/screenshot-board.png) | ![Board with an issue open](assets/screenshots/screenshot-board-details.png) | ![Issue list with an issue open](assets/screenshots/screenshot-issue-list.png) |

| Cycles | Cycles with an issue open | Inbox |
|:---:|:---:|:---:|
| ![Cycles](assets/screenshots/screenshot-cycles.png) | ![Cycles with an issue open](assets/screenshots/screenshot-cycles-details.png) | ![Inbox](assets/screenshots/screenshot-inbox.png) |

| Inbox with an issue open | Comments | Editing a description |
|:---:|:---:|:---:|
| ![Inbox with an issue open](assets/screenshots/screenshot-inbox-details.png) | ![Comments](assets/screenshots/screenshot-comments.png) | ![Editing a description](assets/screenshots/screenshot-edit-issue.png) |

| Create Issue | Settings | Linear task server |
|:---:|:---:|:---:|
| ![Create Issue](assets/screenshots/screenshot-create-issue.png) | ![Settings](assets/screenshots/screenshot-settings.png) | ![Linear task server](assets/screenshots/screenshot-tasks-server.png) |

---

## 🚀 Getting Started

### 1. Install

1. Open your JetBrains IDE and go to **Settings → Plugins → Marketplace**.
2. Search for **Lnr**, click **Install** and restart the IDE.

You can also install from the [JetBrains Marketplace page](https://plugins.jetbrains.com/plugin/30909-lnr), or download the `.zip` there and use **Settings → Plugins → ⚙️ → Install Plugin from Disk...**. Lnr is a paid plugin with a 30-day free trial; pricing is on the same page.

### 2. Connect to Linear

1. Create a personal API key under [Linear Settings → API](https://linear.app/settings/api).
2. Open **Settings → Tools → Lnr**, paste the key and click **Test Connection**.
3. Open the **Lnr** tool window from the tool window bar or **View → Tool Windows → Lnr**. The **Issues** tab opens on *My issues*; **Cycles** and **Inbox** are beside it.

### 3. Set up AI (optional)

On the same settings page, choose an **AI provider**:

- **JetBrains AI Assistant** — no configuration; uses the AI Assistant plugin you already have.
- **OpenAI-compatible** — enter your own API key, endpoint and model (OpenAI, or any service or local model that speaks the same API).

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+Shift+L` / `Cmd+Shift+L` | Create Linear Issue |
| `Enter` | Open the selected issue or notification |
| `Esc` | Close the open issue |
| `Cmd+Enter` / `Ctrl+Enter` | Send a comment |
| `Delete`, `U` (Inbox) | Archive the notification, toggle read |
| `Alt+Shift+N`, `Alt+Shift+T` | The IDE's Open Task and Switch Task |

Every other action (Start Work, Copy Branch Name, Open in Linear, Refresh and the rest) can be given a shortcut under **Settings → Keymap**; search for `Lnr`.

---

## 🖥 Supported IDEs

IntelliJ IDEA · WebStorm · PyCharm · Rider · GoLand · PhpStorm · CLion · RubyMine · DataGrip · DataSpell · RustRover · Android Studio, and other IntelliJ-based IDEs. The [Marketplace page](https://plugins.jetbrains.com/plugin/30909-lnr/versions) lists the exact versions each release supports.

## 📋 Requirements

- A JetBrains IDE, version **2024.1** or later
- A [Linear](https://linear.app) account and a personal API key
- A Git repository in the project, for Start Work and the current-issue status bar
- *Optional:* the JetBrains AI Assistant plugin, for AI descriptions without your own key
- *Optional:* the free [Issue Trackers](https://plugins.jetbrains.com/plugin/11545-issue-trackers) plugin, for Tasks & Contexts on 2026.2 and later

---

## 🐛 Bugs and feature requests

- **Found a bug?** [Open a bug report](https://github.com/ArtemTykhonuk/LnrPlugin-Public/issues/new?template=bug_report.md) with steps to reproduce, your IDE version and your Lnr version.
- **Have an idea?** [Submit a feature request](https://github.com/ArtemTykhonuk/LnrPlugin-Public/issues/new?template=feature_request.md).
- **Security issue?** Please follow the [Security Policy](SECURITY.md) instead of opening a public issue.

---

## 🔒 Privacy & Security

- **Your keys stay on your machine.** The Linear API key and any AI key are stored with the IDE's [PasswordSafe](https://plugins.jetbrains.com/docs/intellij/persisting-sensitive-data.html).
- **No servers of our own.** The plugin talks directly to Linear and, if you enable AI, to the provider you choose. It has no telemetry or analytics.
- **AI is opt-in.** Nothing is sent to an AI provider until you select one and press Generate.

See the [Privacy Policy](PRIVACY.md) and the [Security Policy](SECURITY.md) for details.

---

## 📄 License

Lnr is a proprietary, closed-source plugin. See [LICENSE](LICENSE) for details.

© 2026 Artem Bear. All rights reserved.

Lnr is an independent plugin and is not affiliated with or endorsed by Linear.
