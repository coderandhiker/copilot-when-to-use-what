# Hooks & Guardrails

## Deterministic enforcement that prompts can't bypass

---

### What hooks are

Hooks are **custom shell commands that run at specific points in an agent's
workflow** — session start/end, prompt submitted, before/after a tool runs.
Unlike instructions (which *guide* the model), hooks run **your code** with
guaranteed execution.

> **Where they apply:** hooks work with **Copilot cloud agent** and **Copilot
> CLI** — and because the **Copilot app is built on Copilot CLI**, they govern
> your app sessions too.

```
Instructions  →  influence what the agent THINKS   (non-deterministic)
Hooks         →  control what ACTUALLY happens      (deterministic)
```

```
Repository hooks (shared with the team):
  .github/hooks/*.json

Personal hooks (your machine, all CLI/app sessions):
  ~/.copilot/hooks/*.json
```

---

### The lifecycle events (use the correct names)

| Event | Fires when… | Use it to… |
|-------|-------------|------------|
| `sessionStart` | A session begins or resumes | Init env, validate state, audit |
| `userPromptSubmitted` | You submit a prompt | Log/triage requests |
| `preToolUse` | **Before** any tool runs | **Approve or deny** — block dangerous commands |
| `postToolUse` | After a tool completes | Auto-format, lint, collect metrics |
| `agentStop` | The main agent finishes responding | Report, notify |
| `subagentStop` | A sub-agent finishes | Aggregate nested results |
| `sessionEnd` | The session completes/terminates | Clean up, archive logs |
| `errorOccurred` | An error happens | Alert, capture diagnostics |

> `preToolUse` is the powerful one: it can **deny** a tool call — the basis for
> secret-scanning and "never touch production" guardrails.

---

### The correct config format

```json
{
  "version": 1,
  "hooks": {
    "preToolUse": [
      {
        "type": "command",
        "bash": ".github/hooks/guard.sh",
        "powershell": ".github/hooks/guard.ps1",
        "timeoutSec": 15
      }
    ],
    "postToolUse": [
      {
        "type": "command",
        "bash": ".github/hooks/format.sh"
      }
    ]
  }
}
```

| Key | Required | Notes |
|-----|----------|-------|
| `version` | Yes | Must be `1` |
| `type` | Yes | Always `"command"` |
| `bash` | Yes on Unix | Script to run |
| `powershell` | Yes on Windows | Cross-platform parity |
| `cwd`, `env`, `timeoutSec` | No | Working dir, extra env, timeout (default 30s) |

> **Rule of thumb:** If "please remember to…" would ever be skipped by an
> autonomous agent, it should be a **hook**, not an instruction. In Autopilot,
> hooks are your seatbelt.
