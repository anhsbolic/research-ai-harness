* **Title:** Mastering Claude Code in 30 minutes

* **Speaker/Author:** Boris Cherny (Creator of Claude Code, Anthropic)

* **Source URL:** https://www.youtube.com/watch?v=6eBSHbLKuN0&list=PLVZPD3VE4-Bo&index=2

* **Core Shift:** Moving from passive, line-by-line IDE code completion to an agentic, terminal-first engineering workflow that directly explores repositories, executes bash commands, and iterates on multi-file features.

### 1. Setup, Architecture & Privacy

* **Terminal-First Design:** Operates directly in the terminal as a common denominator across IDEs (VS Code, Zed, Xcode, JetBrains, Vim, Emacs) and remote SSH/tmux environments.

* **Zero Code Indexing:** Does not upload code, store it in a remote database, or train generative models on it; explores repositories dynamically on demand.

* **Initial Configuration:** Requires Node.js; first-run setup configures terminal bindings (such as `Shift+Enter` for newlines), light/dark themes, allowed tool permissions, and the GitHub app for `@` mentions in issues and PRs.

### 2. Core Tips & Codebase Onboarding

* **Tip #1 — Codebase Q&A Onboarding:** Use codebase Q&A to dip your feet into Claude Code by asking about usage patterns, class instantiation, and Git commit history instead of immediately editing files; reduced technical onboarding at Anthropic from 2–3 weeks to 2–3 days.

* **Tip #2 — Calibrate Prompting:** Practice prompting to learn what Claude Code understands immediately versus what requires more specific instructions.

* **Tip #3 — Teach Custom Tools:** Instruct Claude to use internal CLI tools (using `--help` to learn flags) and connect Model Context Protocol (MCP) servers.

* **Tip #4 — Tailor Workflows to the Task:** Adapt your execution sequence depending on whether you are debugging, building features, or matching UI mocks.

* **Tip #5 — Maximize Context:** The more context you give Claude, the smarter its outputs become.

* **Tip #6 — Tune Context Scope & Loading:** Decide whether context is meant for individual use or the whole team, and whether it should load automatically or lazily.

* **Tip #7 — Check Team Configs into Git:** Configure shared `CLAUDE.md`, MCP servers, permissions, and slash commands for your team and commit them to version control.

### 3. Agentic Workflows & Iterative Execution

* **Built-in Toolset:** Ships with built-in tools for file search, file read/write, bash command execution, web fetch/search, TODO management, and parallel sub-agents.

* **Explore > Plan > Confirm > Code > Commit:** Investigate root causes and ask Claude to propose fixes before writing code (e.g., `"Figure out the root cause for issue #983, then propose a few fixes. Let me choose an approach before you code. ultrathink"`).

* **Write Tests > Commit > Code > Iterate > Commit:** Use test-driven loops by having Claude write failing tests for a target file (e.g., `@utils/markdown.ts`), commit them, and iterate on the implementation until tests pass.

* **Write Code > Screenshot Result > Iterate:** Implement visual designs (e.g., `[mock.png]`), capture screenshots via Puppeteer or the iOS simulator, and iterate until the rendered UI matches the mock.

* **Git Automation & Reasoning:** Trigger end-to-end version control workflows using shorthand prompts like `"commit, push, pr"`, and append keywords like `"think hard"` or `"ultrathink"` for complex debugging.

### 4. Context Hierarchy & Team Configuration

* **Enterprise Policy (Shared):** Enforced organization-wide via `/<enterprise root>/CLAUDE.md` (`/Library/Application Support/ClaudeCode/CLAUDE.md`) for memory and `/Library/Application Support/ClaudeCode/policies.json` for permissions.

* **Global User Config (Just Me):** Applied across all personal projects via `~/.claude/CLAUDE.md` (memory), `~/.claude/commands/` (slash commands), `~/.claude/settings.json` (permissions), and `claude mcp` (MCP servers).

* **Project Config (Shared in Git):** Checked into the repository root via `CLAUDE.md` (memory), `.claude/commands/` (slash commands), `.claude/settings.json` (permissions), and `.mcp.json` (MCP servers).

* **Project Config (Local / Just Me):** Excluded from Git via `CLAUDE.local.md` (memory), `.claude/settings.local.json` (permissions), and local `claude mcp` setups.

* **On-Demand Context:** Pull specific files or directories lazily using `@` mentions (e.g., `@src/components/Button.tsx`) or save new persistent memories quickly with the `#` shortcut.

### 5. Power-User Shortcuts, Safety & Multi-Claude Parallelism

* **Terminal Keybindings:** Use `Shift+Tab` to auto-accept file edits, `#` to save persistent memories to `CLAUDE.md`, `!` to execute local bash commands and add output to context, `Esc` to safely interrupt execution, `Esc` twice to jump back in history, and `Ctrl+R` to view full tool outputs.

* **Multimodal & Voice Input:** Drag, paste, or reference image file paths directly in the terminal for visual context, or use macOS dictation to speak detailed prompts.

* **Bash Safety & Permissions:** Mitigates shell execution risks using static analysis to validate combined commands alongside a tiered allow/block permission system.

* **Multi-Claude Parallel Execution:** Run concurrent Claude instances across four patterns: (1) multiple checkouts in separate terminal tabs, (2) one checkout with `git worktrees`, (3) `SSH + TMUX`, and (4) launching parallel jobs via GitHub Actions.

* **Headless SDK Automation:** Use the CLI `-p` flag (Claude Code SDK) with JSON/streaming outputs and Unix pipes (e.g., `git status`, GCP logs, Sentry CLI) for CI/CD pipelines.