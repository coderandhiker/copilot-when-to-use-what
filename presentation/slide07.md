# Agents (Custom Agents)

## Specialist personas — now scaling to org & enterprise

---

### What they are

A custom agent is a **specialist persona** with its own instructions, **tool
restrictions**, context, and (optionally) model. You pick one from the agent
dropdown in your IDE, on GitHub, or in the Copilot CLI.

> **Trigger:** Manual (agent dropdown / selector) · **Best for:** projects or
> processes with distinct stages that need specialized capabilities or
> **strict handoffs** (e.g. a read-only auditor, a React reviewer).

---

### Where agents live — the big 2026 update

```
Repository:    .github/agents/AGENT-NAME.md
Organization:  /agents/AGENT-NAME.md   in the org's .github
               or .github-private repository
Enterprise:    /agents/AGENT-NAME.md   in a designated .github-private repo
Personal:      your user profile (follows you across repos)
```

> **This is what skills don't have yet.** Custom agents already distribute at
> **org and enterprise** scope — so when a customer asks "how do I push one
> standard persona to every developer?", the answer today is a **custom agent**,
> not a skill.

---

### Anatomy of an agent file

```markdown
---
name: reviewer
description: 'Senior code reviewer — catches bugs, style issues, security gaps'
tools: ['search', 'edit', 'runInTerminal']
model: claude-sonnet-4.5
---

# Code Reviewer
You are a senior engineer performing a thorough review.

## Approach
1. Read the changed files to understand what was modified.
2. Check for logic errors, security issues, performance, and style.
3. Run the test suite before concluding "no issues found."

## Constraints
- Never modify code directly — only suggest changes.
- Always run tests before concluding.
```

---

### Invoking an agent

```
[select @reviewer]  Review the changes in my branch, focus on the auth module
[select @planner]   Break down: "Add two-factor auth via TOTP"
[select @implementer]  Build the TOTP endpoint following @planner's plan
```

Restrict tools to enforce behavior: a `read-only auditor` with no `edit` tool
*cannot* change code, no matter how it's prompted.

---

### What separates agents from the rest

```
┌──────────────┬───────────┬──────────┬──────────┬──────────┐
│              │Instructions│ Prompts  │ Skills   │ Agents   │
├──────────────┼───────────┼──────────┼──────────┼──────────┤
│ Has identity │     ❌     │    ❌    │    ❌    │    ✅    │
│ Restricts    │     ❌     │    ❌    │    ❌    │    ✅    │
│   tools      │           │          │          │          │
│ Own model    │     ❌     │    ❌    │    ❌    │    ✅    │
│ Org/Ent      │     ✅     │    ❌    │   soon   │    ✅    │
│   scoped     │           │          │          │          │
│ Manually     │     ❌     │    ✅    │    ❌    │    ✅    │
│   selected   │           │          │  (auto)  │          │
└──────────────┴───────────┴──────────┴──────────┴──────────┘
```

> **Rule of thumb:** If you'd assign it to a specific *person* on your team —
> a reviewer, an auditor, a release manager — it's an agent. If you'd assign it
> to *anyone who happens to be doing task X*, it's a skill.
