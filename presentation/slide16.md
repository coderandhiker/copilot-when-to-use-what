# Handoffs

## Guided workflows between agents — user in the loop

---

### What they are

Handoffs let an agent **recommend the next agent** to the user in a structured
way. Instead of the user needing to know which agent to select next, the current
agent suggests it — as a clickable next step.

This is **not** the same as sub-agents. Handoffs keep the user in control —
they're suggestions, not autonomous delegation. Custom agents are the cheat
sheet's pick for *"processes with distinct stages that need strict handoffs."*

---

### The difference

```
Sub-Agent:    Agent A spawns Agent B at runtime, in isolation
              User sees only the final result
              Agent A decides when and what to delegate

Handoff:      Agent A says "I recommend @reviewer for the next step"
              User decides whether to follow the recommendation
              User stays in the driver's seat
```

```mermaid
graph LR
    subgraph "Sub-Agent (autonomous)"
        A1[Planner] -->|spawns| B1[Implementer]
        B1 -->|summary| A1
    end
    subgraph "Handoff (guided)"
        A2[Planner] -.->|"suggests @implementer"| U[User]
        U -->|"@implementer do X"| B2[Implementer]
    end
    style A1 fill:#1a73e8,color:#fff
    style B1 fill:#34a853,color:#fff
    style A2 fill:#1a73e8,color:#fff
    style B2 fill:#34a853,color:#fff
    style U fill:#333,color:#fff
```

---

### Defining handoffs in an agent

```markdown
---
name: planner
description: 'Break down feature requests and guide implementation'
tools: ['search', 'edit']
handoffs:
  - label: Start Implementation
    agent: implementer
    prompt: Implement the tasks outlined above.
    send: false
  - label: Review Changes
    agent: reviewer
    prompt: Review the implementation for bugs and style issues.
  - label: Security Audit
    agent: security
    prompt: Audit the changes for OWASP Top 10 vulnerabilities.
---

# Planner
When you've finished breaking down a feature:
1. Present the task list to the user.
2. Recommend which agent should handle each task.
3. Suggest starting with the implementer for the first task.
```

When the planner finishes, the UI shows clickable handoff buttons. With
`send: true`, the prompt auto-submits to the next agent.

---

### When to use handoffs vs. sub-agents

```
┌────────────────────────────────┬─────────────────────────────────┐
│          Handoffs              │          Sub-Agents             │
├────────────────────────────────┼─────────────────────────────────┤
│ User stays in control          │ Agent orchestrates autonomously │
│ Good for learning workflows    │ Good for practiced workflows    │
│ Each step is visible           │ Only final result is visible    │
│ User can skip/reorder steps    │ Agent decides the order         │
│ Lower risk (human in the loop) │ Higher throughput (parallel)    │
└────────────────────────────────┴─────────────────────────────────┘
```

> **Rule of thumb:** Handoffs are training wheels for multi-agent workflows.
> Once your team trusts the flow, graduate to sub-agents — or to **parallel
> sessions in the Copilot App** — for speed.
