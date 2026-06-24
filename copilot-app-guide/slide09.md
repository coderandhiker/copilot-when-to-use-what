# A Correct End-to-End Run

## Issue → session → canvas review → PR → checks → merge

---

### The whole loop, in one app

```mermaid
graph TD
    A["1 · My Work<br/>Pick up issue #482"] --> B["2 · Start session<br/>new worktree + branch"]
    B --> C["3 · Plan mode<br/>agent drafts plan, you approve"]
    C --> D["4 · Autopilot<br/>code + tests, hooks enforce format/lint"]
    D --> E["5 · Canvas review<br/>inspect diff & plan, steer directly"]
    E --> F["6 · Create PR<br/>'Closes #482', CI runs"]
    F --> G["7 · Agent Merge<br/>review threads, checks, merge conditions"]
    G --> H["8 · Merged ✅"]
    style A fill:#dbeafe,stroke:#3b82f6
    style E fill:#e0e7ff,stroke:#6366f1
    style G fill:#fce7f3,stroke:#ec4899
    style H fill:#d1fae5,stroke:#10b981
```

---

### Step by step (what "right" looks like)

1. **My Work** — find issue #482 ("rate-limit the upload endpoint") and start a
   session from it. Context comes along for free.
2. **New worktree** — let the session take its own branch so other work isn't
   disturbed. Reference the issue with `#482`, add files with `@`.
3. **Plan mode first** — validate scope and approach cheaply before any code.
   Approve the plan, or correct it.
4. **Switch to Autopilot** — now that scope is clear, let it implement and run
   tests. Your `postToolUse` hook formats/lints every edit; `preToolUse` blocks
   anything dangerous. `AGENTS.md` tells it `pnpm test` must pass.
5. **Review on a canvas** — open the diff/plan as a canvas, inspect it, and edit
   or redirect *on that surface* — not by re-prompting blindly.
6. **Open the PR** from the app — Conventional Commit title, `Closes #482`.
   Watch CI checks inline.
7. **Agent Merge (opt-in)** — let it shepherd the PR: respond to review threads,
   wait for **required checks and branch protection**, and merge only when the
   repo's merge conditions are satisfied. (It won't mark a PR ready while
   GitHub's merge requirements are unmet.)

---

### What carried the quality

```
AGENTS.md      → the agent knew how to build, test, and shape the PR
Skills         → repeatable steps (e.g. release-notes) ran the same way
Hooks          → format/lint/secret-scan happened every time, unprompted
Custom agent   → a read-only reviewer persona checked the diff
Agent Merge    → no merge until checks + branch protection passed
```

> **Rule of thumb:** Autonomy is only safe when the **guardrails are wired
> first**. Set up instructions, skills, and hooks *before* you hand a session
> the keys in Autopilot.
