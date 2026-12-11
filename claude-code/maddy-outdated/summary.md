# Video Summary

* **Title:** Everything you Know About Claude Code is Outdated (also titled: I Wasted 1000+ Hours using Claude Code Wrong. Here's What I'd Do Instead)

* **Speaker/Author:** Maddy Zhang (`@maddyzhang`)

* **Source URL:** https://www.youtube.com/watch?v=O7DN7V65F4k&list=PLVZPD3VE4-Bo

* **Core Shift:** Transitioning from traditional single-prompting in Claude Code to running parallel, autonomous, self-verifying multi-agent engineering workflows.

## 1. Setup & Interface Modes

* **Desktop App & Parallel Sessions:** Run multiple agents simultaneously across parallel sessions instead of relying on a single linear terminal session.

* **Voice Mode:** Activate hands-free prompting in the terminal using `/voice` (hold spacebar) or `/voice tap` (tap spacebar to start and tap again to send).

* **Browser Integration:** Connect and control a web browser directly from the session using `/chrome`.

* **Session & Remote Management:** Use `/remote-control` to generate a link for controlling a local Claude session via the web/GUI from other devices, or manage isolated terminal workspaces using `cmux` and git worktrees.

## 2. Prompting & Planning Workflows

* **Plan Mode:** Explicitly separate architectural planning from execution to structure complex engineering tasks before writing code.

* **4-Part Prompt Calibration Framework:** Structure prompts for agentic execution using four explicit components:
  1. **The Goal:** Define what should exist when the task is done.
  2. **The Constraints:** Specify which files not to touch, which APIs need to stay stable, and what not to do.
  3. **The Definition of Done:** Establish how you will know it worked (ideally via verifiable checks).
  4. **Context Claude Can't Get From Code:** Provide the *why* behind the change, decisions already made, and approaches already tried that failed.

## 3. Autonomous Execution & Verification

* **Auto Mode & Permission Rules (`.claude/settings.json`):** Configure explicit permission boundaries before action classification occurs. For example, block sensitive file reads and destructive git actions using a `"deny"` array (`"Read(./.env)"`, `"Read(./.env.*)"`, `"Bash(git push --force*)"`, `"Bash(git push -f*)"`). Claude Code will pause and ask for user intervention after **3 blocked actions** or **20 actions per session**.

* **Self-Verification Loops:** Force Claude to validate its own output against the Definition of Done using concrete verification artifacts:
  * Automated tests
  * Project builds
  * Type checkers
  * UI screenshots
  * Custom scripts returning `PASS` or `FAIL`

* **Code Review & Ultra Review:** Utilize built-in `Code Review` and `Ultra Review` features to catch bugs before finalizing changes.

## 4. Configuration, Memory & Automation

* **Project Memory (`CLAUDE.md`) Rule of Thumb:** Keep `CLAUDE.md` strictly limited to the small set of universal rules that are true every time; move task-specific or conditional workflows into a **Skill** or a **Hook**.

* **Hard Rules vs. Soft Preferences:**
  * *If it should never happen:* Enforce it deterministically with a **`deny` rule** in `settings.json` or a **Hook**.
  * *If it is just a preference:* Write it in plain language inside `CLAUDE.md`.

* **Skills, MCP Servers & Scheduled Tasks:** Extend agent capabilities via reusable Skills and Model Context Protocol (MCP) servers, and automate recurring engineering workflows using scheduled tasks that run independently.