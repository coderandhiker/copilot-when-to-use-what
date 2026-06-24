# The Copilot App Era

## The desktop home for agent-driven development (GA, June 2026)

---

### The orchestration hub moved

For years the answer to "where do agents live?" was *VS Code*. In June 2026 the
**GitHub Copilot App** went GA — a standalone desktop app (macOS, Windows, Linux)
built natively on GitHub, purpose-built to **orchestrate many agents at once**.

```
┌──────────────────────────────────────────────────────────────┐
│                     GitHub Copilot App                        │
│                                                              │
│  Session ↺ branch+worktree   Session ↺ branch+worktree  …    │
│  ┌────────────────────────┐  ┌────────────────────────┐      │
│  │ Canvas: plan / PR /     │  │ Canvas: terminal /      │      │
│  │ terminal / browser      │  │ browser / diff          │      │
│  └────────────────────────┘  └────────────────────────┘      │
│                                                              │
│  My Work dashboard · Agent merge · Cloud automations         │
│  Bring your own model · MCP servers · native GitHub context  │
└──────────────────────────────────────────────────────────────┘
```

---

### What's new at GA

- **Parallel sessions** — start from an issue, PR, or prompt; each runs on its
  own **branch + worktree**, so agents never step on each other.
- **Canvases** — bidirectional surfaces where you and the agent operate on the
  *same* plan, PR, terminal, or browser. Progress is **visible and steerable**,
  not buried in chat.
- **Cloud automations** — schedule recurring agent work in the cloud, so it
  doesn't depend on your machine being awake.
- **Bring your own model & tools** — pick the model per session; connect
  external tools through **MCP servers**.
- **My Work + Agent merge** — one view of every session, issue, PR, and
  automation; review and merge agent work without context-switching.

---

### Your customizations come along for free

Every primitive in this talk **works in the Copilot App** because it's built on
the same foundation as the cloud agent and CLI:

```
✓ Custom instructions   ✓ Skills        ✓ Custom agents
✓ Sub-agents (sessions) ✓ MCP servers   ✓ Hooks
```

Write your skills, agents, and instructions once → they apply in the IDE, on
GitHub.com, in the CLI, **and** in the Copilot App.

---

### Still cross-agent: AGENTS.md & the open standards

The portability story is stronger than ever — the key formats are **open
standards** shared across ecosystems:

| Concept        | GitHub Copilot                | Claude Code               |
|----------------|-------------------------------|---------------------------|
| Instructions   | `copilot-instructions.md` / `AGENTS.md` | `CLAUDE.md` / `AGENTS.md` |
| Skills         | `.github/skills/**/SKILL.md`  | `.claude/skills/**/SKILL.md` (same spec) |
| Agents         | `.github/agents/*.md`         | `.claude/agents/*.md`     |
| Tools          | MCP servers                   | MCP servers (same protocol) |

> **Learn the concepts once → apply them everywhere.** `SKILL.md`, `AGENTS.md`,
> and MCP are the same across Copilot and Claude. The surface changed; the mental
> model didn't.

> **Coming next in this series:** a hands-on deck showing the *correct* way to use
> instructions, skills, agents, MCP, and automations **inside the Copilot App**.
