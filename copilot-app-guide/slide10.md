# Anti-Patterns

## Common mistakes — and the correct alternative

---

### Setup & customization

| ❌ Anti-pattern | ✅ Do this instead |
|----------------|-------------------|
| Treating the app like an IDE you babysit | Direct *parallel sessions*; let agents do the work |
| No `AGENTS.md`, then surprised by Autopilot drift | Write `AGENTS.md` with build/test/PR rules **first** |
| Putting team rules in **global** (Settings) instructions | Commit them to `AGENTS.md` / `.github` so everyone inherits them |
| One giant "do everything" skill | One skill per repeatable job; a sharp `description` |
| Vague skill descriptions ("helps with X") | Write the description as a **trigger** — that's what selects it |

---

### Agents, tools & autonomy

| ❌ Anti-pattern | ✅ Do this instead |
|----------------|-------------------|
| Confusing sub-agents with parallel sessions | Sub-agents = isolated context *within* a session; sessions = independent work on separate branches |
| Looking for an `.agent.md` "sub-agent file" | Sub-agents are a **runtime process**, not a file you author |
| Connecting every MCP server "just in case" | Least-privilege: enable only what the task needs; scope sensitive tools to one agent |
| Max-reasoning model for mechanical edits | Match model + reasoning effort to task; use `Auto` when unsure |
| "Please remember to run the formatter" | Make it a **`postToolUse` hook** — deterministic, unskippable |
| Hand-waving safety in Autopilot | `preToolUse` hook to **deny** dangerous tools before they run |

---

### Automations, review & merge

| ❌ Anti-pattern | ✅ Do this instead |
|----------------|-------------------|
| Scheduling an automation hourly before seeing it run once | **Manual** trigger first; watch a run; *then* schedule |
| Granting a triage bot push + PR tools | Scope the **Tools** dropdown to label/comment only |
| Local automation for "runs even when I'm offline" | Use a **cloud** automation (machine-independent) |
| Re-prompting blindly to fix a diff | Inspect and **steer on the canvas**; let the agent continue from your edits |
| Merging on green checkmarks alone | Use **Agent Merge** so required checks + branch protection gate the merge |
| Turning on Agent Merge as a sticky default | It's **opt-in per PR** — decide each time |

> **Rule of thumb:** Every shortcut above trades a few seconds now for an
> unsupervised agent's mistake later. The app rewards **deliberate setup**.
