# Learn 99% Of Claude Code in One Video

* **Speaker/Author:** Tech With Tim
* **Source URL:** https://www.youtube.com/watch?v=3TwbE7gv6qo&list=PLVZPD3VE4-Bo
* **Core Shift:** Moves developers from running ad-hoc prompts in an unconfigured chat window to orchestrating a persistent, multi-agent workspace governed by project-level instructions, hooks, isolated worktrees, and strict context hygiene.

---

### 1. Setup, Models & Execution Modes
* **Multi-Surface Access:** Runs on web, desktop app (recommended for 90% of workflows), mobile app (for tracking agent progress and quick prompts on the go), IDE extensions, and terminal CLI (launched via `claude` after OS-specific installation such as PowerShell on Windows).
* **Subscription Tiers:** Free tier supports standard chat; **Pro**, **Max 5X**, and **Max 20X** plans unlock the **Code** tab and terminal CLI.
* **Model Hierarchy:** Four tiers from lowest to highest capability and credit usage: **Haiku 5.5** (fast, repetitive tasks), **Sonnet 5.5** (balanced mid-tier), **Opus 5.5** (default for most coding tasks), and **Fable** (highest capability for specialized workflows).
* **Effort Levels:** Controls thinking depth, self-verification, runtime, and credit burn across six levels: **Low** (fast prototypes), **Medium** (everyday default), **High** (~2x time and credit usage vs. Medium), **Extra**, **Max**, and **Ultra Code** (multi-hour/overnight runs for security audits or critical checks).
* **Permission Modes:** **Auto** (default; prompts only on destructive actions or first-time tool calls), **Manual** (approves every tool call), **Accept Edits** (auto-approves file modifications), **Plan** (read-only planning before execution), and **Bypass Permissions** (auto-approves all commands without prompts).
* **Interview-First Planning Workflow:** Start new projects in **Plan** mode, instruct Claude to ask clarifying questions first, review the generated plan in the right-hand pane, and select **Accept and Auto Mode** to begin building.

### 2. Project Configuration, Context & Memory
* **Workspace & Integrated UI Tools:** Open a dedicated folder per project; top-right controls toggle an integrated terminal, Git diff viewer, integrated browser (with dev server preview, element selector, and draw/annotate tool), file explorer, and keep-awake mode.
* **`CLAUDE.md` Conventions:** Run `/init` to generate `CLAUDE.md` in the project root (and optionally nested subdirectories); Claude automatically reads it at the start of every session for stack rules, commands, and architecture context.
* **Persistent Memory:** Explicitly instruct Claude to remember facts; stored locally per project under `~/.claude` (`memory.md` and user identity files) or saved inside the project directory as `memory.md` when requested for shared repositories.
* **Project Settings (`.claude/settings.json`):** Defines repository-level command allowlists (e.g., `npm run dev`, `npm run build`), confirmation rules (e.g., package installs), deny lists (e.g., `.env` files), and custom loading spinner verbs alongside `.claude/launch.json`.
* **Targeted Context Tagging:** Use `@` to reference specific files, folders, or previous sessions, and click the `+` button on code lines to attach inline edit comments directly to the prompt.

### 3. Extensibility & Automation Ecosystem
* **Skills (`/skills`):** Reusable Markdown instruction files (`SKILL.md`) stored globally (`~/.claude`) or per project (`.claude/skills`), installed from the marketplace, or generated via prompt; invoked via `/<skill-name>`.
* **Subagents:** Specialized background agents configured in `.claude/agents` with dedicated models, effort levels, and tool permissions; run concurrently in **Background Tasks** without consuming the main session's context window.
* **MCP Servers (`/mcp`):** Connects external tools and services via Model Context Protocol using built-in connectors or custom server URLs.
* **Hooks:** Deterministic shell commands configured in `.claude/settings.json` that execute automatically across 30+ lifecycle events (`PreToolUse`, `PostToolUse`, `UserPromptSubmit`, `Stop`) using an event, optional matcher, and command (e.g., running a `.ps1` desktop notification script on `Stop`).
* **Plugins (`/plugins`) & Mods:** **Plugins** bundle skills, MCP configs, hooks, and subagents (e.g., `/frontend-design`); **Mods** ship inside plugins as function hooks to customize the Claude Code harness itself with live panes, status lines, or toasts.
* **Routines:** Scheduled workflows (e.g., PR reviews, release notes, system health checks, briefings, email triage) configured to run automatically at set times locally or in the cloud.

### 4. Context Hygiene, Recovery & Parallel Workflows
* **Context Monitoring (`/context` & `/usage`):** Displays real-time context window usage (up to 1M tokens) and detailed token/cache breakdowns to prevent accuracy drops and excessive usage.
* **Compacting & Clearing (`/compact` & `/clear`):** `/compact` summarizes conversation history to shrink token count while keeping continuity (also triggered automatically near limits); `/clear` resets the active session; up/down arrow keys cycle through prompt history.
* **Rewinding (`/rewind`):** Restores conversation history, code changes, or both to an earlier checkpoint by stashing subsequent edits (with support for undoing the rewind).
* **Parallel Sessions & Git Worktrees:** Run multiple concurrent sessions in split panes; enabling **Worktrees** (disabled by default in the desktop app; requires an initialized GitHub repository) clones the codebase per session so parallel agents do not overwrite each other's files before merging.
* **Code Review (`/code-review`):** Audits uncommitted changes, issues, or pull requests against a connected Git repository without modifying files.