# Hooks

## Deterministic automation at agent lifecycle points

---

### What they are

Hooks are **shell commands** that run at key points in an agent's workflow.
Unlike instructions (which *guide* the AI), hooks run **your code** with
guaranteed outcomes — no matter how the agent is prompted.

> **Trigger:** Automatic, at configured lifecycle events · **Best for:** tasks
> that must run at a specific point, with **guaranteed execution** — format after
> every edit, approve/deny tools, block credential leaks.

> **Status & reach:** Available for the **Copilot cloud agent on GitHub** and the
> **Copilot CLI** (preview in VS Code). Instructions *suggest*; hooks *enforce*.

---

### Why hooks matter

```
Without hooks:
  "Hey Copilot, please run prettier after editing files"
  → Sometimes it does. Sometimes it forgets. Non-deterministic.

With hooks:
  postToolUse hook → prettier runs EVERY time a file is edited.
  → Deterministic. Guaranteed. No prompt required.
```

---

### The lifecycle events (GitHub naming)

| Event                 | Fires when…                          | Use case                       |
|-----------------------|--------------------------------------|--------------------------------|
| `sessionStart`        | A session begins or resumes          | Init env, audit, validate state|
| `userPromptSubmitted` | The user submits a prompt            | Log requests for analysis      |
| `preToolUse`          | **Before** any tool runs             | **Approve/deny**, block danger |
| `postToolUse`         | After a tool completes               | Auto-format, lint, audit log   |
| `agentStop`           | The main agent finishes responding   | Summaries, reports             |
| `subagentStop`        | A subagent completes                 | Aggregate delegated results    |
| `sessionEnd`          | The session ends/terminates          | Cleanup, archive logs          |
| `errorOccurred`       | An error occurs during execution     | Alerting, error analytics      |

> `preToolUse` is the powerful one: it can **block a tool call outright** —
> the foundation for security policy and guardrails.

---

### Where hooks live & the config format

```
Repository (cloud agent + CLI in this repo):  .github/hooks/*.json
Personal (Copilot CLI, every session):        ~/.copilot/hooks/*.json
```

```json
{
  "version": 1,
  "hooks": {
    "postToolUse": [
      {
        "type": "command",
        "bash": "npx prettier --write \"$TOOL_INPUT_FILE_PATH\"",
        "powershell": "npx prettier --write \"$env:TOOL_INPUT_FILE_PATH\"",
        "timeoutSec": 15
      }
    ],
    "preToolUse": [
      { "type": "command", "bash": "./scripts/security-check.sh", "timeoutSec": 15 }
    ]
  }
}
```

Each entry uses `type: "command"` with `bash` (Unix) and/or `powershell`
(Windows), plus optional `cwd`, `env`, and `timeoutSec` (default 30).

---

### Hooks vs. Instructions — complementary, not competing

```
┌────────────────────────────────┬──────────────────────────────────┐
│         Instructions           │            Hooks                 │
├────────────────────────────────┼──────────────────────────────────┤
│ Non-deterministic (guidance)   │ Deterministic (guaranteed)       │
│ Influence AI decisions         │ Execute your code                │
│ "Please run tests"             │ Tests run. Period.               │
│ Can be overridden by prompts   │ Cannot be bypassed by prompts    │
└────────────────────────────────┴──────────────────────────────────┘
```

> **Rule of thumb:** Instructions tell the agent what to *think*.
> Hooks control what *actually happens*.
