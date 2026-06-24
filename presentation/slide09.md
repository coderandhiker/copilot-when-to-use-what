# MCP Servers

## Giving agents hands — external tools & live data

---

### What they are

An **MCP server** (Model Context Protocol) connects Copilot to **external systems,
APIs, and databases**. Where instructions and skills shape *what the agent knows
and does with the repo*, MCP gives it **tools and real-time data beyond the repo**.

> **Trigger:** Automatic (Copilot calls a tool when relevant), or **ask for a
> specific tool by name** · **Best for:** tasks that require external tools or
> live data — managing issues/PRs, browser automation, querying a database.

> MCP is an **open protocol** — the same servers work across Copilot, Claude, and
> other MCP-aware agents. It's the universal adapter of the agent ecosystem.

---

### Where MCP is configured

```
IDE (VS Code, etc.):   mcp.json   (path varies by IDE)
On GitHub:             repository MCP settings
                       → applies to the cloud agent and Copilot code review
Custom agents:         mcp-servers property in the agent's config
```

```jsonc
// mcp.json — illustrative
{
  "servers": {
    "github":     { "url": "https://api.githubcopilot.com/mcp/" },
    "playwright": { "command": "npx", "args": ["@playwright/mcp@latest"] }
  }
}
```

---

### Common servers

| MCP server            | What it unlocks                                  |
|-----------------------|--------------------------------------------------|
| **GitHub MCP server** | Manage issues & PRs, search code, read workflows |
| **Playwright MCP**    | Drive a real browser for end-to-end testing      |
| Database MCP          | Query/inspect a live database safely             |
| Vendor/internal MCP   | Your company's systems (tickets, deploys, data)  |

---

### Skill vs. MCP — they compose, they don't compete

```
Skill:  "Here's the PROCEDURE to debug a failing GitHub Action,
         with the scripts to do it."          (knowledge + assets)

MCP:    "Here's a live TOOL to read that Action's logs and
         re-run the job."                      (capability + data)

Best results: a skill that knows the procedure, calling MCP tools
              to actually reach the outside world.
```

---

### When to reach for MCP

✅ The task needs data the repo doesn't contain (tickets, prod metrics, the web)
✅ The agent must *act* on an external system (open a PR, run a browser, query a DB)
✅ You want one integration reused across many skills and agents

❌ Pure in-repo knowledge or procedure → that's instructions or a skill
❌ A deterministic, guaranteed local command → that's a hook

> **Rule of thumb:** Instructions and skills are about your **code**. MCP is about
> **everything outside it**. When the agent needs to reach past the repo, it needs
> a tool — and tools come from MCP.
