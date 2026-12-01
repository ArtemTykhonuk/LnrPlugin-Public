# Lnr — Changelog

All notable changes to the Lnr plugin will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com), and this project adheres to [Semantic Versioning](https://semver.org).

## [1.4.0] - 2026-12-01

### Added
- **One Issues view with a List / Board switch.** See your issues as a list grouped by status or as a board with a column per status; the choice is remembered.
  - **View sources:** *My issues* (the default), *All issues*, *Active cycle*, or any of your Linear custom views. Custom views are read-only in the IDE.
  - **Filters:** team, status, assignee, priority and label, a search box, **Show closed** and **Clear filters**. The source and filters are remembered across restarts.
  - **Paging in every source,** as you scroll or with **Load more**. "All teams" no longer stops at 50 issues per team.
  - **Drag to change status** in the list and on the board. The board always shows the Done columns, so there is always somewhere to drop a card.
  - **Keyboard:** arrow keys move without opening anything, Enter opens the issue, Left and Right fold a group or move between columns, and typing searches the list.
- **Inline editing in the issue view.** Status, priority, assignee, agent, labels, project, cycle, estimate, due date and parent each change from a picker and save at once, and the issue stays open. A change Linear rejects is rolled back with an error balloon.
  - **Title and description** edit in place, and closing with unsaved text asks first.
  - **Markdown** is rendered in descriptions and comments.
  - **Sub-issues and relations** open on click, and relations can be added and removed.
  - **Pull requests** linked from GitHub or GitLab have their own section.
  - **Labels** respect Linear's label groups, and the **date picker** has Today, month navigation and Clear.
- **Issue menu and toolbar actions.** Right-click an issue in the list, on the board, in a cycle or in its header for Start Work, Open in Linear, Copy Branch Name / Issue ID / Issue URL, Change Status, Set Priority, Assign To, Assign to Me, Subscribe / Unsubscribe and Delete Issue. Each is an IDE action, so it can be given a shortcut under **Settings | Keymap**.
- **Start Work.** Creates and checks out the issue's branch (or switches to it when it exists), assigns the issue to you and moves it to its team's first *started* status. Both extra steps, and the choice between Linear's branch name and your own format, are under **Settings | Tools | Lnr**.
- **Start Work makes the issue the active task.** In a project with a Linear server under **Settings | Tools | Tasks | Servers**, Start Work also makes the issue the IDE's active task and records its branch on it, so the toolbar task combo, *Switch Task* and *Close Task*, including its merge back into the branch you started from, follow. For a new task your open editor tabs stay open. Starting work again on an issue you left for another one resumes its task, as *Switch Task* does: you are back on its branch with the tabs you had open for it, and the issue you left keeps its own tabs for later. When the issue's task already has a branch, Start Work uses that branch. If the checkout fails, nothing changes in Linear and the task you were on stays active. Untick *Make the issue the active task in Tasks & Contexts* under **Settings | Tools | Lnr | Start Work** to turn it off.
- **Current issue in the status bar.** `Lnr: ENG-12` shows the issue of the branch you are on, followed by your unread count. Click it for that issue, the Inbox or Create Issue. It works without opening the tool window first.
- **Inbox.** Every kind of Linear notification is shown, with **Snooze** (1 hour, tomorrow, next week), **Archive all…** with a confirmation, keyboard shortcuts (Enter opens, Delete archives, U toggles read) and one balloon when new notifications arrive. Clicking a notification opens its issue even when the issue is not in your list.
- **Cycles tab rebuilt.** The active cycle comes first, upcoming and past cycles load when you open them, and each shows its dates, days left, progress and scope / started / completed counts.
- **Create Issue.** Linear's issue templates sit next to your local ones, with label groups, the team's default status, a collapsible **More** section (cycle, estimate, due date, parent, relations) and **Create more**. Afterwards the new issue opens and a balloon offers **Open**, **Start Work** and **Copy Link**.
- **Create Linear Issue from Selection** in the editor's context menu starts an issue from the selected code, with its file path and line range.
- **Open an issue from a link.** `jetbrains://<ide>/lnr/open?issue=ENG-12` opens that issue in the tool window. **Settings | Tools | Lnr | Open in IDE link** shows the link for your IDE, ready to paste into Linear's custom coding tool setting.
- **Comments.** Threads read like an activity feed, with replies under their comment and **Add reaction**, **Reply** and **More** appearing when you point at or tab into a comment; a whole thread can be resolved from its first comment's More menu. The text you were typing is kept per issue while the IDE is open, comments from Linear agents show their status and a link to the session, authors have avatars, and a comment that fails to send keeps its text.
- **Failures and rate limits are reported.** When Linear refuses an action, a balloon says why instead of the action failing silently. When Linear asks the plugin to slow down, background updates pause and you get a single notice.

### Changed
- **The Issues tab opens on *My issues* with closed issues hidden.** Switch the view source for *All issues*, and turn on **Show closed** for finished work.
- **The Board tab is merged into Issues.** The tabs are now **Issues | Cycles | Inbox**, and the open issue stays beside whichever tab you switch to.
- **Create Branch is now Start Work.** It also assigns the issue to you and moves it to its first started status. Untick both checkboxes under **Settings | Tools | Lnr | Start Work** for the old behaviour. Existing key bindings carry over.
- **Delete moves the issue to Linear's trash,** together with its sub-issues, where it can be restored for 30 days. Delete Issue now lives in the More Actions and context menus.
- **Refresh no longer has a default shortcut,** because Ctrl/Cmd+Shift+R is the IDE's Replace in Files. The single-letter tool window shortcuts (`C`, `O`, `R`) and Ctrl/Cmd+Shift+B and Ctrl/Cmd+Shift+C are gone too. **Create Linear Issue** keeps Ctrl/Cmd+Shift+L, and every other action can be bound under **Settings | Keymap**.
- **The tool window toolbar is an IDE action toolbar** instead of a row of buttons.
- **Open Task lists every open Linear issue.** The Linear task server behind the IDE's *Open Task* (`Alt+Shift+N`) used to list only issues assigned to you. It now lists every issue that is not done or cancelled, whatever its status and whoever it is assigned to. Tick **Only issues assigned to me** under **Settings | Tools | Tasks | Servers | Linear** to narrow it again. A 1.3.0 setup that never changed that option now lists everyone's issues.
- **Lighter on Linear's API.** Lists ask Linear for less, "All teams" is one query instead of one per team, and the issue list stops refreshing while the tool window is hidden, then catches up when it is shown again.

### Fixed
- **The issue view jumped back to the top** on every refresh, reaction or edit. It now updates in place.
- **Saving a change closed the issue.**
- **An open issue disappeared on refresh** when it was not in the loaded list, as with issues opened from the Inbox or from a relation.
- **The due date could not be cleared.**
- **"Archive all" in the Inbox archived only unread notifications.**
- **Walking the list with the arrow keys opened every issue it passed.**
- **Searching the Issues view for an identifier found nothing.** Typing an identifier such as `ENG-123` now finds that issue wherever it lives, even when it is closed.
- **Active cycle with no team chosen showed an empty view** when several teams had an active cycle.
- **Search text containing quotes or backslashes** could cause Linear errors.
- **Long Markdown and comments made the issue view scroll sideways.**
- **Lists in descriptions and comments showed no bullets or numbers,** and a long code line cut off the text around it in a narrow tool window. Code blocks now wrap.
- **The title and description fields kept the old theme's colours** when the IDE theme was switched while no issue was open: after a switch to a light theme, Edit showed them dark. Everything the tool window hides and shows again now follows the theme, including the view shown before connecting to Linear and the issue suggestions when adding a relation.
- **"..." in the Open Task popup could show almost nothing new** after the popup was reopened or text was typed, which looked like the end of the list. Each press now brings the next issues, up to the 100 most recently updated; type to find older ones.
- **Search now matches part of a title word and a bare issue number** (`140` finds `ENG-140`), in the Open Task popup and in the Issues view's search box.

### Removed
- **The whole-issue edit mode** and its buttons for creating a project or a label. Properties are edited one at a time, and a label can still be created from the Create Issue dialog.
- **The Board tab and the old filter bar,** replaced by the Issues tab described above.

### Notes
- **To turn off the new-notification balloon,** untick **Show a balloon when new notifications arrive** under **Settings | Tools | Lnr | Inbox**.
- **Start Work needs a Git repository** in the project, and checks the branch out in every repository the project has.
- **The Agent property** appears in the issue view only when your workspace has agents or the issue already has one.

## [1.3.0] - 2026-09-22

### Added
- **Task Management Integration:** Linear is now available as a task repository provider, so issues appear in the IDE's native *Open Task* (`Alt+Shift+N`) and *Switch Task* (`Alt+Shift+T`) popups and take part in context save/restore — editor tabs, bookmarks, breakpoints, run configurations, changelists and branches.
  - Configure under **Settings | Tools | Tasks | Servers | + | Linear**; credentials come from your existing Lnr settings, so there is no second token to manage
  - Defaults to issues assigned to you, unresolved, most recently updated first, with an optional team filter
  - Search is sent to Linear rather than filtered locally, and typing an identifier such as `BE-37` resolves that issue directly
  - *Close Task* offers the issue's own team workflow states and writes the transition back to Linear
  - New `{lnrBranch}` and `{identifier}` placeholders for Task Management's branch and commit message formats, so a branch opened from a task matches Lnr's own **Create Branch** naming
- **Clearer Linear API errors:** messages now prefer Linear's human-readable text over its terse internal one.

### Fixed
- **Issue detail panel scrolled sideways instead of reflowing.** A long issue title dictated the panel's width, most visibly on issues opened from the Inbox. The title now wraps and the panel adapts to the tool window.
- **Refreshes reported cancellation as failure.** Cancelling a refresh — which happens by design on every subsequent refresh and on reset — surfaced as "Failed to refresh all data" and set an error state, and the auto-refresh loop counted each one toward its consecutive-error limit, which could eventually stop polling.

### Changed
- `LnrCommitMessageProvider` stands down when an active Linear task is configured to supply the commit message, so the identifier is never prefixed twice. Behaviour is unchanged unless you enable "Add commit message" on the repository.

### Notes
- **IntelliJ IDEA, DataGrip and Rider 2026.2+** no longer bundle the Task Management plugin. Install the free **Issue Trackers** plugin from the JetBrains Marketplace to use this feature there. WebStorm still bundles it, as do all supported IDEs up to 2025.3.
- Configuring a task repository activates the platform's branch-context tracking, which may prompt to restore contexts when you switch branches.
- Creating a task from the *Open Task* popup makes an IDE-local task only; it does not create a Linear issue. This matches every other task server — the platform's repository API has no create capability. Use Lnr's own **Create Issue** dialog for that.

## [1.2.0] - 2026-05-19

### Added
- **Inbox / Notifications:** New "Inbox" tab in the Lnr Tool Window mirrors Linear's Inbox, letting you stay updated without leaving the IDE.
  - Paginated list of notifications with relative timestamps ("5m ago", "2h ago", etc.)
  - Bold text + unread dot for unread notifications; per-type icons for visual distinction
  - Click a notification to open the related issue in the Detail Panel
  - Right-click context menu: "Mark as read/unread", "Archive"
  - Header actions: "Mark all as read" and "Archive all" with optimistic UI updates
  - Scroll-to-bottom pagination loads more notifications automatically
- **Status Bar Unread Badge:** The Lnr status bar widget now displays `Lnr [N]` (capped at `[99+]`) when unread notifications are present; clicking the widget focuses the Inbox tab.
- **Background Notification Polling:** Notifications are fetched on startup and refreshed every 60 seconds independently of the issue polling cycle.
- **Emoji Reactions on Comments:** Each comment card now shows aggregated reaction pills (one per emoji, with reactor count and a tooltip listing names) and an Add-reaction button that opens a full Unicode emoji picker. Clicking your own reaction toggles it off; clicking someone else's emoji adds your reaction.
- **Full Unicode Emoji Picker:** The reaction picker ships with a curated Unicode catalog (~600 emojis across 8 categories — Smileys, Hands, Hearts, Symbols, Objects, Nature, Food, Activities), a live **search field** that filters by name or shortcode (e.g. `heart` → ❤️ 🧡 💛), and a **Recently used** strip that persists across IDE restarts.
- **Comment Thread Resolution:** Replies in a comment thread can now be marked as the thread's *resolution*. A small `✓ Mark as resolution` button sits in the reply footer, and every reply card also carries a `⋮` menu with the same action plus `Reopen thread` when that reply is the current resolver. The resolving reply renders a green **Resolution** badge above its body.
- **Attachments Management:** A new **Attachments** section in the Issue Detail Panel lets you work with files without leaving the IDE.
  - View existing attachments with MIME-typed icons (image, text, archive, JSON, generic), title, human-readable size, and uploader name
  - Left-click an attachment to open it in the browser; right-click for "Open in Browser" / "Delete"
  - Upload a new file via the toolbar **Upload** button (single-file chooser) or by dragging a file from the OS onto the panel
  - Indeterminate progress bar is shown while the file streams to Linear; the section refreshes automatically on success
  - Pre-flight checks reject multi-file drops and files larger than Linear's 25 MB limit with a clear notification

### Deferred from v1.2.0
- **Multi-workspace Support** — moved to **v1.3.0**.
- **Saved Filters & Custom Views** — moved to **v1.2.1**.

## [1.1.0] - 2026-04-07

### Added
- **Sub-issues support:** Full hierarchical display in list and Kanban views, parent navigation, and creation with autocomplete.
- **Due Dates:** View and edit due dates on issues with color-coded overdue indicators.
- **Threaded Comment Replies:** View nested comment threads and reply directly within the IDE.
- **Issue Relations:** View "Blocks", "Blocked by", and "Related" issue dependencies in the detail panel.
- **Issue Estimates:** Support for team-specific estimation scales (Fibonacci, Exponential, T-Shirt, etc.) in view and edit modes.

### Improved
- **Auto-connect on Startup:** Plugin now automatically restores credentials and connects on IDE startup.

## [1.0.2] - 2026-04-01

### Fixed
- Fixed user name not being remembered after IDE restart, causing branch names to use "user/" instead of the actual username
- Fixed duplicate "Loading" indicators appearing at the bottom of Issues and Kanban tabs during refresh
- Fixed empty space appearing in the issue detail view after editing labels

## [1.0.1] - 2026-03-30

### Fixed
- Improved compatibility with JetBrains IDEs version 2024.1 and newer
- Resolved an issue where opening plugin settings could cause a brief UI freeze

### Improved
- Enhanced plugin listing and discoverability on JetBrains Marketplace

## [1.0.0] - 2026-03-25

### Added

#### Issue Management
- Browse, search, and filter Linear issues directly from the IDE
- "All Teams" mode — view and manage issues across all your Linear teams in one place
- Filter by team, workflow state, assignee, and priority
- Create issues with full field support: title, description, team, state, priority, assignee, project, cycle, and labels
- Edit issues inline — modify all fields in the detail panel without opening Linear
- View and post comments on issues (Cmd+Enter / Ctrl+Enter to send)
- Delete issues from the detail panel
- Issue detail panel with full metadata, labels, and comments

#### Kanban Board
- Board view — columns grouped by workflow state with color-coded status headers
- List view — collapsible grouped rows in Linear's style
- Toggle between Board and List views — preference is remembered across sessions
- Drag-and-drop to change issue status (works on columns, row headers, and individual rows)
- Multi-team support with merged status columns in "All Teams" mode

#### AI-Powered Description Generation
- ✨ Generate structured issue descriptions from a title and optional context
- Dual AI provider support:
  - **JetBrains AI Assistant** — zero configuration, uses your existing AI Assistant setup
  - **OpenAI-compatible (BYOK)** — bring your own API key (GPT-4o, GPT-4o-mini, Claude, Ollama, etc.)
- Available in both Create Issue dialog and Edit Issue panel
- AI provider selection and configuration in Settings → Tools → Lnr
- Model dropdown with 9 presets + custom model name support

#### Issue Templates
- Save frequently used issue configurations as reusable local templates
- Quick-apply templates from a dropdown in the Create Issue dialog
- Templates store title, description, team, state, priority, and assignee

#### Git Integration
- Create and auto-checkout Git branches named after the selected issue (e.g. `feature/BE-123-issue-title`)
- Copy formatted branch name to clipboard
- Auto-detect Linear issue identifiers from current branch name
- Smart commit message prefixing with the current issue identifier

#### Cycles & Workflow
- Cycle tracking with progress indicators for active and completed cycles
- Team selector in the Cycles tab to switch between teams
- Auto-refresh with configurable polling interval and exponential backoff on errors
- Status bar widget showing Linear connection status
- Balloon notifications for errors and important events
- Open any issue in the Linear web app with one click

#### Keyboard Shortcuts
- `C` — Create Issue
- `Ctrl+Shift+B` / `Cmd+Shift+B` — Create Branch
- `Ctrl+Shift+C` / `Cmd+Shift+C` — Copy Branch Name
- `O` — Open in Browser
- `R` — Refresh
- `Esc` — Close detail panel

#### Cross-IDE Support
- Compatible with all JetBrains IDEs: IntelliJ IDEA, WebStorm, PyCharm, Rider, GoLand, PhpStorm, CLion, RubyMine, DataGrip, and more
- Native platform icons (`AllIcons`) for toolbar buttons with automatic light/dark theme support
- HiDPI-scaled UI via `JBUI.scale()` for retina displays
- Dark theme icon variant (`pluginIcon_dark.svg`)

#### Settings & Authentication
- API key authentication via JetBrains PasswordSafe (secure credential storage)
- Test Connection button to verify API key before saving
- Configurable auto-refresh interval
- AI provider configuration (JetBrains AI / OpenAI-compatible / Disabled)
