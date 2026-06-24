# MCP Servers & Your Own Model

## Bring the tools — and the model — each session needs

---

### MCP servers — external tools & data

MCP (Model Context Protocol) servers connect the agent to **external systems,
APIs, and databases** — issue trackers, browsers, design tools, your internal
services. In the app:

- **Auto-inherited:** any MCP server configured for your **repository** or
  **Copilot CLI** is automatically available in the app.
- **Add in-app:** app **Settings → MCP servers**. There's a **catalog of
  popular servers** (e.g. GitHub, Playwright, Azure DevOps, Sketch), or add a
  **custom server**.
- **Grouped by origin:** servers are organized into *On this device*,
  *Plugins*, and *Built-in* so you can see where each one comes from.

```
Where MCP config can live
─────────────────────────
mcp.json                         (per-tool path)
repository MCP settings on GitHub (cloud agent + code review)
mcp-servers: in a custom agent's config   ← scope tools to one persona
```

> The session's context-window breakdown in the app counts **MCP tools**
> explicitly — every connected server's tools consume budget.

---

### Doing MCP right

```
✅ Enable only the servers a task needs        ❌ Connect everything "just in case"
✅ Scope sensitive tools to one custom agent    ❌ Give every session DB write tools
✅ Prefer hosted/remote presets when offered    ❌ Force a local npx server you must babysit
✅ Ask for a tool by name when you want it       ❌ Assume the agent guesses the right one
```

Too many tools is not free: it spends context budget and gives an autonomous
agent more ways to do the wrong thing. Treat tool access like least-privilege.

---

### Bring Your Own Key (BYOK) — your model, per session

The app supports **model providers** — connect your own API keys from OpenAI,
Anthropic, Azure, and others in **Settings → Model providers**.

```mermaid
graph LR
    BYOK["🔑 Your provider key<br/>(OpenAI / Anthropic / Azure / …)"] --> PICK["Model picker<br/>per session"]
    BUILTIN["Built-in Copilot models<br/>+ Auto"] --> PICK
    PICK --> SESS["This session runs on<br/>your chosen model<br/>+ reasoning effort"]
    style BYOK fill:#fef3c7,stroke:#f59e0b
    style BUILTIN fill:#dbeafe,stroke:#3b82f6
    style PICK fill:#e0e7ff,stroke:#6366f1
    style SESS fill:#d1fae5,stroke:#10b981
```

- Your BYOK models appear **alongside** the built-in ones in the picker.
- **`Auto`** selects a fit-for-task model (and is billed at a discount).
- Set **model + reasoning effort per session**, and change them mid-flight.

> **Rule of thumb:** Match the model to the task — a light model for mechanical
> edits, a high-reasoning model for design and gnarly debugging. MCP gives the
> agent *reach*; BYOK gives you *control over the brain*.
