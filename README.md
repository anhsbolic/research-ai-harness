# research-ai-harness

Structured, non-narrative architectural research on AI agent harnesses, context engineering, execution guardrails, and autonomous SDLC workflows.

---

## Documentation Standard (Zoom-In Architecture)

Every research topic is organized under `<harness-or-tool>/<topic>/` and follows a 4-tier breakdown from high-level accountability down to repository-level artifacts:

| Artifact | Scope | Format |
| :--- | :--- | :--- |
| **`summary.md`** | Core paradigm shift, tools, commands, and non-negotiable rules | Lean Markdown bullets |
| **`summary.jpeg`** | Single-page Matrix Swimlane architecture overview (3 Lanes × 4 Stages) | 16:9 visual diagram |
| **`architecture/level-0.md`** | Macro SDLC stages & Human vs. Autonomous accountability planes | Mermaid `flowchart LR` + table |
| **`architecture/level-1.md`** | Subsystem decision filters (`flowchart`) & inner/outer verification loops (`sequenceDiagram`) | Hybrid Mermaid diagrams |
| **`architecture/level-2.md`** | Concrete repository artifacts, wiring map, and config templates | Mermaid + tagged specs |

---

## Traceability Rules

To prevent mixing primary source facts with implementation assumptions, all `level-2.md` documents enforce explicit tagging:
- **`[SOURCE SPEC]`** — Rules, commands, thresholds, and workflows explicitly stated in the original talk, paper, or blog post.
- **`[GENERATED EXAMPLE]`** — Illustrative configuration files, scripts, or YAML snippets extrapolated for practical setup.

---

## Repository Structure

```text
research-ai-harness/
├── claude-code/
│   └── lydia-hallie-rethink/
│       ├── architecture/
│       │   ├── level-0.md
│       │   ├── level-1.md
│       │   └── level-2.md
│       ├── summary.jpeg
│       └── summary.md
├── prompts/
│   ├── architecture-diagram-prompt.md
│   ├── blog-doc-research-prompt.md
│   ├── blueprint-image-prompt.md
│   └── youtube-research-prompt.md
└── README.md
```

---

## Studies Index

| Harness | Topic | Source | Core Focus | Artifacts |
| :--- | :--- | :--- | :--- | :--- |
| **Claude Code** | **Rethinking Claude Code Best Practices** | Lydia Hallie, Anthropic ([YouTube](https://www.youtube.com/watch?v=vlfCjWuv4es)) | Unattended multi-session orchestration, `/doctor prompt-audit`, hard `deny` rules, OS/Cloud sandboxes, `exit code 2` hooks, and fresh-context PR audits | [`claude-code/lydia-hallie-rethink/`](./claude-code/lydia-hallie-rethink/) |

---

## Research Workflow

1. **Extract:** Run `prompts/youtube-research-prompt.md` or `prompts/blog-doc-research-prompt.md` to generate `summary.md`.
2. **Architect:** Run `prompts/architecture-diagram-prompt.md` to iteratively build and review `architecture/level-0.md`, `level-1.md`, and `level-2.md`.
3. **Visualize:** Run `prompts/blueprint-image-prompt.md` to audit the node mapping and generate `summary.jpeg`.