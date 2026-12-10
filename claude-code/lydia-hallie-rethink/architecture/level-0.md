# Level-0 Architecture: Autonomous SDLC & Accountability

## System Diagram

```mermaid
flowchart LR
    subgraph HumanIn ["Human Accountability: Setup"]
        H1(["1. Goal & Guardrails\n(CLAUDE.md, Deny Rules)"])
    end

    subgraph Autonomous ["Autonomous Execution Plane (Unattended)"]
        direction LR
        P1["2. PLAN\n(Orchestrator)"] --> P2["3. BUILD\n(Sandboxed Workers)"]
        P2 <-->|"Inner Loop:\nHooks Exit 2"| P3["4. VERIFY\n(Local Tests)"]
        P3 --> P4["5. REVIEW & CI\n(Autofix + Fresh Audit)"]
        P4 -.->|"Outer Loop:\nCI Fail"| P4
    end

    subgraph HumanOut ["Human Accountability: Gate"]
        H2(["6. Risk Sign-Off\n(Med/High Risk PR)"])
    end

    H1 -->|"Spec & Policy"| P1
    P4 -->|"Low Risk: Auto-Merge"| Done(["Main Branch"])
    P4 -->|"Med/High Risk"| H2
    H2 -->|"Approved"| Done
```

---

## Accountability Planes

| Plane | Owner | Responsibility |
| :--- | :--- | :--- |
| **Human Control (Entry)** | Engineer | Define feature goals, hard `deny` rules, `auto` mode trust policies, and secrets. |
| **Autonomous Execution** | Orchestrator & Workers | Task decomposition, sandboxed code execution, self-healing tests, CI fixes, and fresh-context PR audits. |
| **Human Control (Exit)** | Engineer | Final approval gate strictly for medium/high-risk changes. |

---

## Execution Stages & Loops

1. **Goal & Guardrails:** Repo policies (`CLAUDE.md`, `settings.json`, hooks) lock boundaries before execution starts.
2. **Plan:** Orchestrator splits the spec into isolated subtasks.
3. **Build:** Parallel workers write and execute code inside OS sandboxes or ephemeral cloud VMs.
4. **Verify (Inner Loop):** Deterministic hooks run linters/tests locally. `Exit code 2` forces immediate self-correction before opening a PR.
5. **Review & CI (Outer Loop):** Remote CI runs full checks with autofix enabled, followed by an unbiased fresh-context agent review.
6. **Release Gate:** Low-risk diffs auto-merge; medium/high-risk diffs block for human review.