* **Title:** Pocock vs Pstack vs Osmani: Which Skill Pack Wins?

* **Speaker/Author:** Rob Shocks (Switch Dimension)

* **Source URL:** https://www.youtube.com/watch?v=sU9MW8Ycq2M&list=PLVZPD3VE4-Bo

* **Core Shift:** Moving from indiscriminately installing massive, rigid AI skill packs for blind trust to selectively matching lightweight, risk-calibrated verification harnesses to specific software engineering failure points.

### 1. Addy Osmani’s Lifecycle & Core Mechanics (`agent-skills`)

* **Six-Stage Slash Command Workflow:** Structures AI development into a traditional end-to-end SDLC using `/spec` (or Define: establish objectives, boundaries, style, tests), `/plan` (break into atomic tasks with acceptance criteria), `/build` (implement one thin vertical slice at a time), `/test` (Verify: check each slice), `/review` (examine quality/issues), and `/ship` (CI/CD, observability, deprecation, launch).

* **Autonomous Execution (`/build auto`):** *"Removes the human between tasks. Not the tests."* — Executes an approved plan autonomously task-by-task, running tests and creating isolated commits for each step while pausing immediately on failure or risky operations.

* **Specialized Commands & Personas:** Includes `/constraints` (interviews users to generate a quality standards file), `/web-perf` (audits web performance), `/code-simplify` (refactors hard-to-maintain code), and four distinct review personas (Staff Engineer, Test Engineer, Security Auditor, Web-Performance Auditor).

* **Anti-Rationalization Table (`test-driven-development` skill):** Embeds explicit excuse-vs-reality rebuttals to stop agents from skipping rigor:
  * *"I'll write tests after the code works"* $\rightarrow$ **You won't.**
  * *"Tests slow me down"* $\rightarrow$ **They speed you up every time you change the code later.**
  * *"It's just a prototype"* $\rightarrow$ **Prototypes become production code.**

* **Doubt-Driven Development (*"Doubt during the build, not just at the end"*):** Triggers a fresh-context adversarial review loop during mid-build decisions:
  1. **Claim:** Name the decision.
  2. **Extract:** Isolate the artifact + contract only.
  3. **Doubt:** Spawn a fresh-context **Doubter Agent** (*Biased To Disprove*) to find what's wrong.
  4. **Reconcile:** Classify every finding and re-loop back to *Claim* if issues remain.
  5. **Stop:** Exit only when clean or after a maximum of 3 cycles.

* **Codified Engineering Principles (*"It's Just Good Practice"*):** Translates classic software engineering discipline into agent rules: Test-Driven Development (Beyoncé Rule: *"if it matters, put a test on it"*), Small Vertical Slices, Agree On Requirements First, Write Down Why You Decided (ADRs), Know Why The Fence Is There (Chesterton's Fence), and Prove It On The Real Thing.

### 2. Three Packs, Three Questions & When To Reach For Each

* **Matt Pocock (`skills`) — Before Code (*"Do we agree on what we're building?"*):**
  * **Focus:** Targets intent alignment before code is written using composable tools (`grill-with-docs`, shared glossaries, ADRs) while avoiding rigid process frameworks.
  * **Reach For When:** Facing **Fuzzy Requirements**, working in a **Long-Lived Codebase**, or when **You Want Control** (*Install First: `/grill-me`*).

* **Addy Osmani (`agent-skills`) — Before, During & After Code (*"Did we follow the whole process?"*):**
  * **Focus:** Covers the full lifecycle across ~70 agent tools (Claude Code, Cursor, Codex), extending from specification through production deployment.
  * **Reach For When:** Scaling across **Teams**, shipping to **Production**, requiring a **Predictable Process**, or needing **Quality Gates Built In**.

* **Lauren Tan / Cursor (`pstack`) — After Code (*"Can you prove it works?"*):**
  * **Focus:** Skips upfront planning (*"the best spec is the code"*) to enforce post-code artifact verification via multimodal checks, `arena` (parallel competing attempts), `swarm` (parallel slice workers), and `interrogate` (cross-model diff breaking).
  * **Reach For When:** Tackling **Gnarly Bugs**, executing **Migrations**, running **Overnight Runs**, or utilizing **Multi-Model In Cursor**.

### 3. Risk-Calibrated Process Selection (*"Ceremony Should Match Stakes"*)

* **Small Tweak:** **Just Do It** $\rightarrow$ **Check It Yourself** (make changes directly, refresh, and inspect visually; skip PRDs and formal reviews).

* **Small Feature:** **`/grill-me`** $\rightarrow$ **TDD** (run a brief discovery interview to align on intent, then apply test-driven development).

* **Big Or Fuzzy Feature:** **Spec + Plan** $\rightarrow$ **Phases, Verified In Between** (write a formal specification, break into phased plans, and verify each phase sequentially).

* **Production, Security, Irreversible:** **Full Review** $\rightarrow$ **Doubt-Driven** $\rightarrow$ **Security Hardening** (deploy full multi-persona reviews, adversarial doubt loops, and security hardening).

### 4. Practical Harness Engineering & Anti-Patterns

* **Read Before Installing (*"Even if you never install it, read the skills"*):** Treat skill packs as reference material—extract specific checks (like anti-rationalization tables) into a lightweight, custom harness rather than blindly installing entire packs that bloat context and create conflicting rules.

* **Prune Your `AGENTS.md`:** Strip generic LLM filler and rigid bloat to keep only concrete, repo-specific constraints:
  * **Keep:** `- Use pnpm, not npm`, `- Run the tests before committing`, `- Never edit files in /generated`
  * **Cut:** ~~`- You are a senior software engineer`~~, ~~`- Always think step by step`~~, ~~`- Write a PRD before every change`~~

* **Codify Personal Workflow, Not Model Capability (*"Skills are how I like to work. Not teaching the agent anything new."*):** Use skills to enforce your team's preferred engineering habits and verification gates rather than lecturing capable models on basic coding concepts, updating rules iteratively only when an agent makes a real mistake.