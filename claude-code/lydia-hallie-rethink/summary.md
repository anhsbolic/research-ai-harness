# Rethinking Claude Code Best Practices

- **Speaker:** Lydia Hallie (Member of Technical Staff, Anthropic)
- **Source:** [YouTube — AI Engineer](https://www.youtube.com/watch?v=vlfCjWuv4es)
- **Core Shift:** Transition from single-session human-in-the-loop coding to unattended, multi-session orchestration where engineers act as system managers.

---

## 1. Context Hygiene & Defaults
- **Prune `CLAUDE.md`:** Remove micromanagement rules (`IMPORTANT!`, `NEVER DO THIS`). Keep only non-codebase context (e.g., undocumented legacy dependencies).
- **Audit Tooling:** Run `/doctor prompt-audit` to strip instructions made obsolete by newer models (Opus 5.5, Fable 5.2).
- **Auto Mode:** Replace manual command approvals with `auto` mode (separate safety classifier). Define trusted repos, buckets, and domains in plain English via settings.

## 2. Guardrails & Execution Isolation
- **Hard `deny` Rules:** Evaluated *before* the `auto` mode classifier. Use for irreversible actions (reading `.env`, SSH keys, force-pushing).
- **OS-Level Sandbox:** Restricts file reads/writes and network hosts for shell commands and all spawned child processes (e.g., malicious scripts inside `npm test`).
- **Cloud Sessions:** Run long tasks in ephemeral cloud VMs with zero local secrets, injected network secrets (hidden from model context), and strict domain allowlists.

## 3. Deterministic Verification & CI
- **Lifecycle Hooks:** Enforce quality gates on file edits, task completion, and session end (linters, unit tests, full test suites).
- **Exit Code `2` Rule:** Failing hook scripts **must** exit with `code 2` (forces Claude to backtrack and fix). `Exit code 1` is treated as completed.
- **CI & Multi-Agent Review:** Enable CI autofix for failing builds. Route PRs through an independent fresh-context agent review before risk-tiered human sign-off.

## 4. Multi-Thread Orchestration
- **Role Separation:** Use a high-reasoning model (e.g., Fable) as the main orchestrator to decompose specs and evaluate results; dispatch coding subtasks to fast execution threads (e.g., Opus 5.5).
- **Zero Manual Context Management:** Delegating clean subtasks to isolated worker threads eliminates manual `/compact` or `/clear` intervention.