# The Problem

## Seven terms. Overlapping definitions. A moving target.

---

You're building a repo. You want Copilot to "just know" your conventions —
and to actually *do* things reliably. You've heard about all of these:

| Term | What people *think* it means |
|------|------|
| **Prompt** | "The thing I type in chat" |
| **Instructions** | "Some markdown file… somewhere?" |
| **Prompt file** | "Wait, isn't that the same as instructions?" |
| **Skill** | "Like a plugin? Or a prompt? Or…?" |
| **Agent** | "Agent mode, right? The thing I'm already using?" |
| **Sub-agent** | "An agent… inside an agent?" |
| **MCP server** | "Some server thing for tools?" |
| **Hook** | "A git hook? For the AI?" |

---

### The real question

```
  You're about to add structure to your Copilot workflow.

  ┌────────────────────────────────────────────────────┐
  │                                                    │
  │   Should I put this in...                          │
  │                                                    │
  │     □ copilot-instructions.md / AGENTS.md ?        │
  │     □ a .prompt.md file ?                          │
  │     □ a SKILL.md ?                                 │
  │     □ an agent .md ?                               │
  │     □ a hook ?  □ an MCP server ?                  │
  │     □ just... type it in chat every time?          │
  │                                                    │
  └────────────────────────────────────────────────────┘
```

By the end of this talk you'll have a clear decision framework — and you'll
know **which way the industry is actually leaning in 2026**.

> **The 2026 twist:** these aren't just "five ways to write markdown" anymore.
> Some are *passive context*, some are *invokable capabilities*, and some run
> *your code deterministically*. Knowing which is which is the whole game.
