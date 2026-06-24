# Sub-Agents

## Delegation with isolation — a runtime process, not a file

---

### What they are (corrected for 2026)

A sub-agent is a **separate agent the main agent spawns** to handle delegated work
in an **isolated context**. Per GitHub's cheat sheet, a subagent is **N/A as a
file** — it's a *runtime process*, not something you configure on disk.

> **Trigger:** Automatic (the main agent delegates), or **reference a subagent
> directly in your prompt** · **Best for:** complex subtasks that should run in
> isolation from the main agent — codebase research, running a test suite.

> **Nuance:** A custom agent *file* can define a persona that gets used **as** a
> subagent. The file is the persona; "subagent" is the *role it plays* when
> another agent calls it. The delegation itself is runtime.

---

### How it works

```mermaid
graph TD
    U[You] -->|"@planner build auth"| P[Planner Agent]
    P -->|spawns / isolated context| I[Implementer Sub-Agent]
    P -->|spawns / isolated context| T[Tester Sub-Agent]
    P -->|spawns / isolated context| R[Reviewer Sub-Agent]
    I -->|summary only| P
    T -->|summary only| P
    R -->|summary only| P
    P -->|final synthesis| U

    style U fill:#333,color:#fff
    style P fill:#1a73e8,color:#fff
    style I fill:#34a853,color:#fff
    style T fill:#34a853,color:#fff
    style R fill:#34a853,color:#fff
```

**You talk to the planner. The planner delegates. You get the result.**

---

### Why isolation matters

Without sub-agents (one shared context):
```
[feature reqs] [500 lines of code] [test output] [lint errors]
[review notes] [doc changes] …  → context gets noisy, focus drops
```

With sub-agents (isolated contexts):
```
Implementer:  [feature reqs] [relevant source files]
Tester:       [feature reqs] [implementation diff]
Reviewer:     [implementation diff] [test results]
              → each sees only what it needs. Focused. Accurate.
```

This is **context engineering**: the parent keeps a clean working set and only
absorbs each sub-agent's *summary*, not its full transcript.

---

### Where you'll see sub-agents

```
✓ VS Code agent mode        ✓ Copilot CLI
✓ JetBrains (preview)        ✗ Visual Studio (not yet)
```

The GitHub **Copilot App** leans into this hard: parallel **sessions**, each in
its own branch + worktree, are delegation made visible (more on that later).

> **Rule of thumb:** Same as before — *CC someone on the email* (share context)
> vs. *file them a separate ticket* (spawn a sub-agent). The difference is
> isolation, and isolation is what keeps quality high as tasks grow.
