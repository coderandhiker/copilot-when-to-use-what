# The Mental Model

## Two questions: **how is it triggered?** and **what does it carry?**

---

```mermaid
graph TB
    subgraph "ALWAYS-ON (automatic)"
        I["📜 Instructions<br/>Auto-applied every request in scope.<br/>Your repo's constitution."]
    end

    subgraph "ON-DEMAND (you invoke)"
        PF["📋 Prompt File<br/>Reusable macro. Run by name."]
        AG["🤖 Agent<br/>A persona + tools you switch into."]
    end

    subgraph "MODEL-CHOSEN (Copilot decides when)"
        SK["🧰 Skill<br/>Packaged expertise + assets.<br/>Loaded when relevant to the task."]
        SA["🔀 Sub-agent<br/>Isolated worker spawned mid-task."]
        MCP["🔌 MCP Server<br/>External tools & live data."]
    end

    subgraph "DETERMINISTIC (your code runs)"
        HK["🪝 Hooks<br/>Shell commands at lifecycle points.<br/>Guaranteed, not suggested."]
    end

    I --> PF
    PF --> AG
    AG --> SK
    SK --> SA
    SA --> MCP
    MCP --> HK

    style I fill:#dbeafe,stroke:#3b82f6
    style PF fill:#e0e7ff,stroke:#6366f1
    style AG fill:#fce7f3,stroke:#ec4899
    style SK fill:#d1fae5,stroke:#10b981
    style SA fill:#f3e8ff,stroke:#8b5cf6
    style MCP fill:#fef3c7,stroke:#f59e0b
    style HK fill:#fee2e2,stroke:#ef4444
```

---

### The axis that matters most in 2026: **how it's triggered**

| Trigger | Features | You decide… |
|--|--|--|
| **Automatic** (always-on) | Instructions | nothing — it just applies |
| **Manual** (you invoke) | Prompt files, Agents | *when* and *which* |
| **Model-chosen** (Copilot picks when relevant) | Skills, Sub-agents, MCP | *what's available* — the model picks |
| **Lifecycle** (deterministic) | Hooks | *what must always happen* |

> **Key insight:** The big shift this year is toward **model-chosen** capabilities.
> You stock the workshop (skills, MCP tools, sub-agents); Copilot reaches for the
> right tool when the task calls for it. Less "remember to invoke X," more
> "make X discoverable."
