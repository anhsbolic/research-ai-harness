Create a single-page technical system design blueprint image (16:9 widescreen) summarizing this entire architecture.

**Before generating the image, present the text & box mapping first for my audit.** Enforce these exact visual rules:
- **Style:** Flat, front-facing, clean white background, crisp vector boxes, directional arrows, minimalist icons.
- **Header:** Bold title at the top + exact subtitle citing the source title, author, and URL.
- **Layout (3 Horizontal Accountability Lanes × 4 Vertical SDLC Stages):**
  - **Row 1 (Amber-Orange + Person Icon — `HUMAN CONTROL`):** Show human actions only at Stage 1 (Entry) and Stage 4 (Exit Sign-Off). Leave the middle stages as a dashed `"Human Out of the Loop (Unattended)"` zone.
  - **Row 2 (Blue + AI Robot Icon — `AI AGENTS`):** Place all orchestrator, worker, autofix, and reviewer agents here.
  - **Row 3 (Slate-Gray + Shield/Gear Icon — `HARNESS & INFRA`):** Place deterministic rules, sandboxes, hooks, CI runners, and main branch/output here.
- **Flow Hygiene:** Keep inner/outer verification loops as clean vertical bounces within their respective stage columns; avoid messy cross-column backward arrows.
- **Footer (`GOLDEN RULES`):** Add 3 compact summary cards across the bottom highlighting the top 3 non-negotiable rules from the source.