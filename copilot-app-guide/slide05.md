# Custom Agents & Sub-Agents

## Personas you select, and isolated workers they spawn

---

### Custom agents — specialist personas

A custom agent is a **specialist version of Copilot** with its own
instructions, tool restrictions, and context. In the app you invoke one by
typing **`/agent`** in a session and choosing it.

```
.github/agents/
├── reviewer.md
├── migration-bot.md
└── docs-writer.md
```

```markdown
---
name: 'reviewer'
description: 'Read-only senior reviewer — finds bugs, never edits code'
tools: ['read', 'grep', 'view']
---
# Reviewer
You perform a thorough, read-only review. Report findings with severity.
Never modify files. Always run the test suite before concluding "no issues."
```

Custom agents can live at several levels (most specific wins):

| Level | Location |
|-------|----------|
| Repository | `.github/agents/AGENT-NAME.md` |
| Organization | `/agents/AGENT-NAME.md` in the org `.github` / `.github-private` repo |
| Enterprise | `/agents/AGENT-NAME.md` in a designated `.github-private` repo |
| Personal | Your user profile |

---

### Sub-agents — delegation with isolation

A **sub-agent** is a separate agent the main agent spawns to handle delegated
work in an **isolated context**. Key facts to get right:

- It is **not a new file format** — it is a *runtime process*, not something you
  configure on disk.
- It runs in its **own context window**, so a noisy subtask (research, running
  the full test suite) never pollutes the main thread.
- It is triggered **automatically**, or you can reference one directly in your
  prompt.

```mermaid
graph TD
    U[You] -->|/agent planner| P[Planner]
    P -->|spawns, isolated| R[Research sub-agent]
    P -->|spawns, isolated| T[Test-runner sub-agent]
    R -->|summary only| P
    T -->|pass/fail only| P
    P -->|integrated result| U
    style U fill:#333,color:#fff
    style P fill:#1a73e8,color:#fff
    style R fill:#34a853,color:#fff
    style T fill:#34a853,color:#fff
```

---

### The app's parallelism is the real superpower

Two different axes — don't confuse them:

```
Sub-agents   = one session delegates internally (isolated context windows)
Sessions     = YOU run many agents at once, each on its own branch/worktree
```

The app is built for the second. Spin up parallel sessions for independent
tasks and let each own its branch. Built-in helpers reinforce this:

- **Rubber duck agent** — a built-in critic on a *different* model that reviews
  your plan/implementation/tests. Copilot can consult it automatically, or run
  `/rubber-duck` to ask for a critique.

> **Rule of thumb:** Reach for a **custom agent** when you'd assign the job to a
> specific role. Let the model reach for a **sub-agent** when a subtask deserves
> its own clean context. Open a **new session** when two tasks are independent.
