# Key Takeaways

## How to do it right in the GitHub Copilot app

---

### The customization stack, app-aware

```mermaid
graph TB
    I["📜 AGENTS.md + instructions<br/>the always-on foundation"]
    S["🧰 Skills<br/>repeatable, auto-loaded jobs"]
    A["🤖 Custom agents + sub-agents<br/>personas + isolated delegation"]
    M["🔌 MCP + BYOK<br/>reach + the right brain"]
    H["🪝 Hooks<br/>deterministic guardrails"]
    AU["⏰ Automations<br/>unattended recurring work"]
    AM["✅ Agent Merge<br/>checks-gated landing"]

    I --> S --> A --> M --> H --> AU --> AM

    style I fill:#dbeafe,stroke:#3b82f6
    style S fill:#d1fae5,stroke:#10b981
    style A fill:#fce7f3,stroke:#ec4899
    style M fill:#e0e7ff,stroke:#6366f1
    style H fill:#fde68a,stroke:#f59e0b
    style AU fill:#fef3c7,stroke:#f59e0b
    style AM fill:#cffafe,stroke:#06b6d4
```

---

### The ten rules of thumb

1. The app is **mission control for a fleet of agents**, not an editor.
2. **Sessions** are isolated workspaces — run them in **parallel**, each on its
   own worktree/branch (or in the cloud).
3. **Plan → Interactive → Autopilot**: dial autonomy to the *stage* of work.
4. Set up **`AGENTS.md` first**; reserve the app's **global** instructions for
   personal preferences.
5. Make repeatable work a **skill** — and write its `description` as a *trigger*.
6. **Custom agents** are personas you `/agent`-select; **sub-agents** are
   runtime, isolated workers — not files.
7. **MCP** and **BYOK** are per-session: least-privilege tools, fit-for-task
   model.
8. **Hooks** enforce what instructions can only suggest — wire them before
   Autopilot.
9. **Automations** run unattended: narrow prompt, scoped **Tools**, cloud for
   offline.
10. **Canvases** to steer, **Agent Merge** to land behind required checks.

---

### Where this fits

> The **"When to Use What"** deck teaches the *concepts*. This deck is the
> *hands-on, opinionated, correct* way to apply them inside the **GitHub Copilot
> app** — generally available **June 17, 2026**.

Everything here is grounded in the public **[github/app](https://github.com/github/app)**
repo and the official GitHub Copilot documentation. Full list on the next slide.

> **Final rule of thumb:** Customize the repo once, and *every* agent — local,
> cloud, app, CLI — inherits it. Set the guardrails, then let the fleet run.
