# The Spectrum

## All seven, side by side — straight from GitHub's cheat sheet

---

### How to trigger · best for (the official framing)

| Feature           | How to trigger                              | Best for                                                        |
|-------------------|---------------------------------------------|-----------------------------------------------------------------|
| **Instructions**  | Automatic                                   | Standards/guidelines that apply broadly across a context        |
| **Prompt files**  | Manual — chat reference or picker           | Focused single tasks you run once with different inputs         |
| **Custom agents** | Manual — agent dropdown (IDE / GitHub / CLI)| Multi-stage processes needing specialist skills or strict handoffs |
| **Subagents**     | Automatic, or reference directly            | Complex subtasks that should run in isolation                   |
| **Agent skills**  | Automatic — Copilot picks when relevant     | Multi-step workflows with bundled assets, loaded as needed      |
| **Hooks**         | Automatic — at lifecycle events             | Tasks needing guaranteed execution at a specific point          |
| **MCP servers**   | Automatic, or ask for a tool by name        | Tasks needing external tools or real-time data                  |

---

### Where each one lives

```
Instructions   .github/copilot-instructions.md · .github/instructions/*.instructions.md
               · AGENTS.md · personal/org/enterprise UI
Prompt files   .github/prompts/*.prompt.md
Custom agents  .github/agents/NAME.md · org & enterprise .github(-private) · user profile
Subagents      (runtime process — no file)
Agent skills   .github/skills/<n>/SKILL.md · .claude/… · .agents/… · ~/.copilot/…
Hooks          .github/hooks/*.json · ~/.copilot/hooks/*.json
MCP servers    mcp.json · repo MCP settings · agent mcp-servers config
```

---

### The passive → autonomous spectrum

```
  Passive                                                         Autonomous
  (context)                                                       (action)
     │                                                                │
     ▼                                                                ▼
 Instructions → Prompt files → Skills → Agents → Sub-agents → MCP/Hooks
     │              │            │         │          │            │
  always-on     on-demand    model-      persona   isolated    tools &
  guardrails    recipes      invoked     + tools   delegation  enforcement
```

---

### Decision flow — "which one do I need?"

```
START: I want to customize Copilot
  │
  ├─ A rule that should ALWAYS apply (esp. path/glob-scoped)?
  │     YES → Instructions (.instructions.md / AGENTS.md)
  │
  ├─ A repeatable, multi-step capability with assets,
  │  that Copilot should reach for automatically?
  │     YES → Skill (SKILL.md)         ← default choice in 2026
  │
  ├─ An explicit, IDE-local recipe I trigger by name?
  │     YES → Prompt file (.prompt.md)
  │
  ├─ A named persona with its own tools/model, shared org-wide?
  │     YES → Custom agent (agents/NAME.md)
  │
  ├─ Focused subtask that should run isolated from the main thread?
  │     YES → Sub-agent (delegated at runtime)
  │
  ├─ Need external tools or live data (issues, browser, DB)?
  │     YES → MCP server
  │
  └─ Something that must ALWAYS happen at a lifecycle point?
        YES → Hook (.github/hooks/*.json)
```

> **The concepts are layers, not alternatives.** A mature project uses all
> seven — each at the right level of abstraction.
