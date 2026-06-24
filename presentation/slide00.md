# Agents, Skills, Prompts, Instructions, MCP & Hooks

## The GitHub Copilot Customization Stack — When to Use What

---

```
  ┌─────────────────────────────────────────────────────────────┐
  │                                                             │
  │   "I have seven knobs. Which one do I turn?"                │
  │                                                             │
  │   ┌────────────┐ ┌──────────────┐ ┌────────────────┐       │
  │   │  Prompts    │ │ Instructions │ │     Skills      │       │
  │   └────────────┘ └──────────────┘ └────────────────┘       │
  │   ┌────────────┐ ┌──────────────┐ ┌────────────────┐       │
  │   │  Agents     │ │  Sub-agents  │ │  MCP · Hooks    │       │
  │   └────────────┘ └──────────────┘ └────────────────┘       │
  │                                                             │
  └─────────────────────────────────────────────────────────────┘
```

---

**Chris** · AI Talks · Updated June 2026

> *These concepts form a shared vocabulary across GitHub Copilot, Claude Code,
> and the broader agent ecosystem. Today we'll map them to the **GitHub Copilot
> App** (now GA), **Agent Mode in VS Code**, the **Copilot CLI**, and the
> **Copilot SDK** — and anchor every claim to GitHub's official
> [customization cheat sheet](https://docs.github.com/en/copilot/reference/customization-cheat-sheet).*

> **What changed since the last version of this talk?** Skills went GA and are
> quietly eating prompt files. Custom agents now scale to **org and enterprise**.
> Hooks and skills landed on **GitHub.com and the CLI**. And the **GitHub Copilot
> App** shipped as the desktop home for agent-driven development. The mental model
> still holds — but the center of gravity moved.
