# Level-2 Implementation: Specifications & Configuration Templates

Concrete repository artifacts required to operationalize `level-1.md`.

> **Traceability Legend:**
> - **`[VIDEO SPEC]`** — Directly specified in Lydia Hallie's talk.
> - **`[GENERATED EXAMPLE]`** — Illustrative syntax extrapolated for practical setup.

---

## Configuration Wiring Map

```mermaid
flowchart LR
    subgraph Repo ["Repository Artifacts (Committed)"]
        F1["CLAUDE.md\n[Hidden Context Only]"]
        F2[".claude/settings.json\n[Deny Rules + Auto Policy + Sandbox]"]
        F3[".claude/hooks/*\n[Exit Code 2 Scripts]"]
        F4["CI & Review Policy\n[Autofix + Risk Tiers]"]
    end

    subgraph Runtime ["Execution & Delivery"]
        R1["Orchestrator & Workers\n(Fable / Opus 5.5)"]
        R2["Guardrails Harness\n& OS/Cloud Sandbox"]
        R3["Verification Runner"]
        R4["CI Server & PR Gate"]
    end

    F1 --> R1
    F2 --> R2
    F3 --> R3
    F4 --> R4
```

---

## 1. Context Hygiene (`CLAUDE.md`)

### `[VIDEO SPEC]` Rules
- **Prune:** Remove micromanagement (`IMPORTANT!`, `NEVER DO THIS`), tech stack descriptions, and directory pointers (models infer these directly from code).
- **Keep:** Only context invisible in code (e.g., undocumented legacy service dependencies).
- **Maintenance:** Run `/doctor prompt-audit` when upgrading models (e.g., to Opus 5.5) to flag obsolete instructions.

### `[GENERATED EXAMPLE]` `CLAUDE.md`
```markdown
# System Context (Non-Codebase Only)
- Legacy billing reconciliation relies on an external webhook consumer (`billing-worker-v1`) not referenced in this repo. Do not alter `invoice_payload` schema keys.
- Staging database migrations require manual DBA ticket approval before merging to `release/*`.
```

---

## 2. Guardrails & Isolation (`.claude/settings.json`)

### `[VIDEO SPEC]` Rules
- **Hard `deny` Rules:** Evaluated *before* the `auto` mode classifier. Mandatory for irreversible actions (reading `.env`, SSH keys, force-pushing, committing secrets).
- **`auto` Mode Policy:** Configured in plain English to define trusted repos, buckets, and domains for the safety classifier.
- **OS Sandbox (Local):** Enforces file read/write and network host restrictions on shell commands and all spawned child processes (e.g., `npm test` dependencies).
- **Cloud Session (Remote):** Ephemeral VM with zero local `.env`/SSH keys, injected network secrets (hidden from model context), and strict domain allowlists.

### `[GENERATED EXAMPLE]` `.claude/settings.json`
```json
{
  "permissions": {
    "defaultMode": "auto",
    "deny": [
      "Read(**/.env*)",
      "Read(~/.ssh/**)",
      "Bash(git push --force*)",
      "Bash(git reset --hard*)"
    ],
    "autoModePolicy": "Trust commands within this repository, internal package registries, and staging deploy targets. Block external network uploads or credential access."
  },
  "sandbox": {
    "enabled": true,
    "allowUnsandboxedCommands": false
  }
}
```

---

## 3. Deterministic Verification Hooks

### `[VIDEO SPEC]` Rules
- **Lifecycle Triggers:**
  1. **Post-Edit:** Run linter on modified files.
  2. **Pre-Complete:** Run scoped unit tests for the changed module before marking a subtask done.
  3. **Session-End:** Run full test suite before ending the session / opening a PR.
- **Exit Code Contract:** Failing scripts **must** exit with **`code 2`** to force Claude to backtrack and fix errors. **`Exit code 1`** is treated as completed.

### `[GENERATED EXAMPLE]` `.claude/hooks/verify-subtask.sh`
```bash
#!/usr/bin/env bash
set -euo pipefail

# Run scoped tests; force Claude backtracking via exit code 2 on failure
if ! npm test -- --bail; then
  echo "Verification failed: scoped unit tests did not pass." >&2
  exit 2
fi

exit 0
```

---

## 4. CI Autofix & Risk-Tiered Release Gate

### `[VIDEO SPEC]` Rules
- **CI Autofix:** Failed CI checks automatically trigger Claude to commit a fix on the PR branch.
- **Independent Agent Review:** Every PR is audited first by a fresh-context agent session (zero writer bias) plus secondary bug-verification agents.
- **Human Sign-Off Tiers:**
  - **Low Risk** (docs, copy): `0` human reviewers (auto-merge when CI & agent checks pass).
  - **Standard Product Changes:** `1` human reviewer.
  - **High Risk** (auth, critical paths): `2` human reviewers.

### `[GENERATED EXAMPLE]` `.github/workflows/agent-pr-gate.yml`
```yaml
name: Agent PR Verification & Risk Gate
on: [pull_request]

jobs:
  ci-and-autofix:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npm test
      # On failure: trigger Claude CI autofix action to patch branch

  fresh-context-review:
    needs: ci-and-autofix
    runs-on: ubuntu-latest
    steps:
      - name: Run Unbiased Agent Diff Audit
        run: claude-ci review --fresh-context --risk-classify
```