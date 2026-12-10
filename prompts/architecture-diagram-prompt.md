Based on the `summary.md` above, let's build the system architecture documentation in English using a lean, non-narrative, straightforward Markdown style.

Follow this **strict step-by-step approval workflow** (do NOT generate everything at once; stop after each step for my review):

1. **Step 1 — `level-0.md` (High-Level Architecture & Accountability):**
   - Provide 1 Mermaid `flowchart LR` showing macro stages, accountability boundaries (Human vs Autonomous System), and primary feedback loops.
   - Include a concise Accountability Table and numbered stage bullets. Stop and wait for my approval.

2. **Step 2 — `level-1.md` (Subsystem & Flow Breakdown):**
   - Propose the subsystem diagrams (e.g., 1A, 1B, 1C, 1D) first.
   - Generate them **one by one** for my review: use `flowchart` for setup/decision-filter pipelines and `sequenceDiagram` for chronological interactions and inner/outer loops.
   - Once all are approved, compile them into a single `level-1.md` with brief mechanics/policy tables.

3. **Step 3 — `level-2.md` (Implementation Specs & Templates):**
   - Include a Config Wiring Map (`flowchart LR`) plus concrete repository artifacts/checklists.
   - Explicitly separate every rule and snippet using two tags:
     - `[SOURCE SPEC]` — Rules, commands, and thresholds directly stated in the source material.
     - `[GENERATED EXAMPLE]` — Illustrative code/config snippets extrapolated for practical implementation.