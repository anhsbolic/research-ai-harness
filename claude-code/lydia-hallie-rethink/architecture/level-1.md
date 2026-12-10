# Level-1 Architecture: Subsystem & Phase Breakdown

Zoom-in specifications for the four stages defined in `level-0.md`.

---

## Level 1A: Setup & Planning

```mermaid
flowchart LR
    subgraph HumanPlane ["Human Control Plane (Local Repo)"]
        direction TB
        G1(["1. Define Feature Goal"]) --> C1["2. Prune CLAUDE.md\n(/doctor prompt-audit)"]
        C1 --> C2["3. Set Deny Rules & Auto Policy\n(.claude/settings.json)"]
        C2 --> C3["4. Configure Hooks & Secrets\n(Exit Code 2 + Network Secrets)"]
    end

    subgraph OrchPlane ["Autonomous Orchestrator (Main Session - Fable)"]
        direction TB
        O1["5. Ingest Goal & Repo Policies"] --> O2["6. Decompose into\nIndependent Subtasks"]
        O2 --> O3(["7. Dispatch Task Queue\n(Isolated Worker Contexts)"])
    end

    C3 -->|"Audited Config + Spec"| O1
```

### Key Mechanics
- **Policy Hardening:** Strip micromanagement from `CLAUDE.md`; enforce hard `deny` rules (`.env`, SSH keys) and plain-English `auto` mode trust rules in `.claude/settings.json`.
- **Orchestrator Delegation:** A high-reasoning model (e.g., Fable) breaks specs into independent subtasks, avoiding manual `/compact` or `/clear` management.

---

## Level 1B: Build & Guardrails Pipeline

```mermaid
flowchart LR
    subgraph WorkerPlane ["Worker Thread (Opus 5.5)"]
        direction TB
        W1(["1. Receive Subtask\n(Fresh Context)"]) --> W2["2. Write Code &\nInvoke Tool / Shell"]
        W2 --> W3(["6. Output: Scoped\nFile Changes"])
    end

    subgraph GuardPlane ["Guardrails Harness (Deterministic + Classifier)"]
        direction TB
        G1{"3. Matches\nDeny Rule?"} -->|"Yes"| G_Block["Hard Block\n(Classifier Bypassed)"]
        G1 -->|"No"| G2{"4. Auto-Mode\nClassifier"}
        G2 -->|"Untrusted / Risky"| G_Ask["Block / Escalate\nto Human"]
    end

    subgraph EnvPlane ["Isolated Execution Environment"]
        direction TB
        E_Local["5a. Local OS Sandbox\n(Restrict Child Process & Hosts)"]
        E_Cloud["5b. Ephemeral Cloud VM\n(Zero Local .env + Domain Allowlist)"]
    end

    W2 -->|"Every Call"| G1
    G2 -->|"Safe (Local)"| E_Local
    G2 -->|"Safe (Cloud)"| E_Cloud
    E_Local & E_Cloud -.->|"Execution Result"| W2
```

### Defense-in-Depth Order

| Layer | Mechanism | Protection Scope |
| :--- | :--- | :--- |
| **1. Deny Rules** | Pre-classifier pattern match | Blocks irreversible actions before `auto` mode evaluates them. |
| **2. Auto Classifier** | Secondary safety model | Approves safe commands (e.g., tests); flags unapproved domains/repos. |
| **3. OS / Cloud Sandbox** | Kernel & network isolation | Blocks compromised child processes (e.g., in `npm test`) from reading local secrets or reaching untrusted hosts. |

---

## Level 1C: Local Verification & Inner Loop

```mermaid
sequenceDiagram
    actor Worker as Worker Agent (Opus 5.5)
    participant Hook as Deterministic Hooks (Cloud VM)
    participant Git as Remote Git (PR Target)

    loop Inner Loop: Until All Verification Gates Pass
        Worker->>Hook: 1. Edit File (Triggers Post-Edit Hook)
        Hook->>Hook: Run Linter
        alt Linter Fails (Exit Code 2)
            Hook-->>Worker: Return Lint Errors (Exit 2)
            Worker->>Worker: Patch Lint Issues
        end

        Worker->>Hook: 2. Mark Subtask Done (Triggers Pre-Complete Hook)
        Hook->>Hook: Run Scoped Unit Tests
        alt Unit Test Fails (Exit Code 2)
            Hook-->>Worker: Return Failure Logs (Exit 2)
            Worker->>Worker: Backtrack & Fix Logic
        end
    end

    Worker->>Hook: 3. Finish Session (Triggers Session-End Hook)
    Hook->>Hook: Run Full Test Suite
    alt Full Suite Fails (Exit Code 2)
        Hook-->>Worker: Block Completion & Return Logs (Exit 2)
        Worker->>Worker: Re-enter Inner Loop to Fix
    else All Checks Green (Exit Code 0)
        Hook-->>Worker: Verified Green (Exit 0)
        Worker->>Git: 4. Push Branch & Open Pull Request
    end
```

### Key Mechanics
- **Exit Code `2` Enforcement:** Failing hook scripts **must** return `exit code 2` to force Claude to backtrack and fix errors (`exit code 1` is treated as completed).
- **Progressive Gates:** Fast checks run on file edit (linter), scoped tests run on subtask completion, and the full suite gates PR creation.

---

## Level 1D: CI, Multi-Agent Review & Release Gate

```mermaid
sequenceDiagram
    participant Git as Git Server (PR)
    participant CI as CI Runner + Autofix
    participant Rev as Reviewer Agents (Fresh Context)
    actor Human as Human Reviewer

    Git->>CI: 1. PR Opened (Trigger CI Pipeline)

    loop Outer Loop: Until All CI Checks Green
        CI->>CI: Run Build, Lint & Full Test Suite
        alt CI Check Fails
            CI->>CI: CI Autofix Agent Commits Patch
        end
    end

    CI->>Rev: 2. All Checks Green (Request Independent Audit)
    Rev->>Rev: Inspect Diff & Scan Bugs (Zero Writer Bias)

    alt Low Risk Change (e.g., Docs, Copy)
        Rev->>Git: 3a. Auto-Merge to Main Branch
    else Medium / High Risk Change
        Rev->>Human: 3b. Escalate to Human Gate (1-2 Reviewers)
        Human->>Human: Review Critical Diff & Architecture
        Human->>Git: 4. Approve & Merge to Main Branch
    end
```

### Release Policy

| Risk Tier | Example Changes | Required Sign-Off |
| :--- | :--- | :--- |
| **Low Risk** | Docs, copy, minor non-logic updates | CI Green + Fresh-Context Agent Audit (Auto-Merge) |
| **Medium Risk** | Standard feature or bugfix | CI Green + Agent Audit + 1 Human Reviewer |
| **High Risk** | Auth, billing, infra, core architecture | CI Green + Agent Audit + 2 Human Reviewers |