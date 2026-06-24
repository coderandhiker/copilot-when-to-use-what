# Cloud Automations

## Schedule recurring agent work — correctly

---

### What automations are

Automations let you **save a recurring agent task and run it on a schedule or on
demand**. Triage new issues every morning, sweep stale PRs nightly, draft a
weekly changelog — without you kicking it off each time.

Create and manage them from:

- The **Automations** tab in the Copilot app, **or**
- The **Agents → Automations** pane on a repository on GitHub.

```
Two flavors
───────────
Local automation   →  runs from your local environment (machine must be on)
Cloud automation   →  runs in a GitHub-hosted environment (runs even when your
                      computer is off)   ← the "set it and forget it" option
```

---

### Triggers & the cloud checklist

When you create an automation you pick one or more **triggers**:

| Trigger | Behavior |
|---------|----------|
| **Manual** | Run on demand via the ▶ button on its card |
| **On a schedule** | Recurring — hourly, daily, or weekly |
| **When an issue is created** | Runs on each new issue (optional search-query filter) |

For **cloud** automations, prerequisites must be met:

- Copilot **cloud agent** must be enabled for the repo (Business/Enterprise: an
  admin enables the cloud agent policy).
- The org must allow cloud agent + automations in the repo (default on).
- To react to events from users without write access, disable *"Only allow
  automations to be triggered by users with write access."*

---

### Doing automations right

The critical control is the **Tools** dropdown (cloud automations): it sets
exactly what Copilot may do when the task runs — push changes, update labels,
open a PR. **Grant only what the task needs.**

```mermaid
graph LR
    T["Trigger<br/>schedule / issue / manual"] --> R["Cloud run<br/>(isolated env)"]
    R --> TOOLS["Scoped tools only<br/>e.g. label + comment"]
    TOOLS --> OUT["Outcome<br/>triaged issue / draft PR"]
    style T fill:#fef3c7,stroke:#f59e0b
    style R fill:#d1fae5,stroke:#10b981
    style TOOLS fill:#fce7f3,stroke:#ec4899
    style OUT fill:#dbeafe,stroke:#3b82f6
```

```
✅ Narrow prompt, one job      ❌ "Maintain the whole repo every hour"
✅ Least-privilege tools       ❌ Grant "create PR + push" to a triage bot
✅ Start manual, then schedule ❌ Schedule hourly before you've seen one run
✅ Pick a fit-for-task model   ❌ Max reasoning on a label-sorting task
```

> **Rule of thumb:** An automation is an **agent you won't be watching**. Scope
> its prompt and its tools as if it will run unattended — because it will.
