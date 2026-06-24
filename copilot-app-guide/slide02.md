# The Core Mental Model

## Five primitives you steer in the app

---

```mermaid
graph TB
    MW["🗂️ My Work<br/>Triage issues & PRs.<br/>Decide what to pick up next."]
    SESS["🌿 Sessions<br/>Isolated agent workspaces.<br/>Worktree · local · cloud."]
    CV["🎨 Canvases<br/>Shared, inspectable surfaces.<br/>Plans, diffs, boards, browser."]
    AUTO["⏰ Automations<br/>Recurring agent tasks.<br/>On a schedule or on demand."]
    AM["✅ Agent Merge<br/>Carry the PR through review,<br/>checks & merge conditions."]

    MW --> SESS --> CV --> AM
    AUTO -.-> SESS

    style MW fill:#dbeafe,stroke:#3b82f6
    style SESS fill:#d1fae5,stroke:#10b981
    style CV fill:#e0e7ff,stroke:#6366f1
    style AUTO fill:#fef3c7,stroke:#f59e0b
    style AM fill:#fce7f3,stroke:#ec4899
```

---

### Sessions — the unit of work

Each session runs in **its own isolated workspace** so you can run many in
parallel without branches or files colliding. When you start one, you choose
where it runs:

| Location | What it means | Use when |
|----------|---------------|----------|
| **New worktree** | A dedicated git worktree + branch on your machine | The default — parallel work, no collisions |
| **Local repository** | Runs directly in your existing checkout | You want changes in your working copy |
| **Cloud sandbox** *(public preview)* | A fully isolated GitHub-hosted environment | Keep work going even when your computer is off |

And you pick **how much autonomy** the agent gets:

- **Interactive** — you and the agent work together; it waits for your input.
- **Plan** — the agent drafts a plan; you approve before it executes.
- **Autopilot** — fully autonomous: writes code, runs tests, iterates.

> You can change the mode, model, and reasoning effort **at any time** during a
> session.

---

### Canvases, My Work, Automations, Agent Merge

- **Canvases** turn agent work into a **shared surface** you can see and edit —
  plans, terminals, browser previews, diffs, kanban boards — instead of burying
  it in a chat thread. They are *bidirectional*: the agent updates them while it
  works, and you edit on the same surface.
- **My Work** brings sessions, issues, pull requests, and repository context
  together so you can decide what needs attention next.
- **Automations** turn repeatable prompts into scheduled or background tasks.
- **Agent Merge** helps carry a PR through review, checks, and merge conditions
  — it is **opt-in per pull request**.

> **Rule of thumb:** Chat is for *intent*. Canvases are for *work*. Sessions are
> for *isolation*. My Work is for *deciding*. Automations are for *repetition*.
