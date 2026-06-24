# Skills in the App

## The default tool for repeatable, multi-step work

---

### What a skill is (and why it's the right default)

A skill is a **folder of instructions, scripts, and resources** that Copilot
**loads automatically when it's relevant** to your prompt. Skills follow the
[Agent Skills open standard](https://github.com/agentskills/agentskills) — the
same `SKILL.md` format used across the ecosystem.

> **Status:** GA. Skills work with Copilot cloud agent, Copilot code review,
> Copilot CLI, the **Copilot app**, and agent mode in VS Code & JetBrains.

```
.github/skills/
└── release-notes/
    ├── SKILL.md          ← required entry point (name + description)
    ├── template.md       ← bundled asset
    └── collect.sh        ← supporting script
```

```markdown
---
name: 'release-notes'
description: >
  Draft release notes for a milestone from merged PRs.
  Use when the user asks to prepare a release or changelog entry.
---
# Release Notes
## Steps
1. List merged PRs since the last tag.
2. Group by Conventional Commit type.
3. Fill template.md and open it as a canvas for review.
```

---

### How the app discovers and loads skills

This is the part people get wrong — **you usually don't install anything**:

- **Auto-inherited:** any skill configured for your **repository** or **Copilot
  CLI** is automatically available in the app. No re-registration.
- **Auto-selected:** Copilot loads a skill **when its `description` matches your
  task** — so the description is the single most important line you write.
- **Manage in-app:** app **Settings → Skills** to view, enable, or add skills.
- **Invoke explicitly:** type `/skill-name` in the prompt box (skills also show
  up in the slash-command picker, even before a session starts).
- **Reload mid-session:** `/skills reload` picks up newly added skills without
  restarting (the transcript shows the updated count).

| Location | Scope |
|----------|-------|
| `.github/skills/<name>/SKILL.md` (also `.claude/skills`, `.agents/skills`) | Project — committed, shared with the team |
| `~/.copilot/skills/<name>/SKILL.md` (or `~/.agents/skills`) | Personal — follows you across repos |

---

### Doing it right

```
✅ Description names the trigger:  "Use when drafting release notes from PRs"
❌ Description too vague:          "Helps with releases"

✅ One skill = one repeatable job (deploy preview, debug CI failure)
❌ One mega-skill that "does all the DevOps"

✅ Bundle the template + script the steps reference
❌ Prose-only steps that assume tools the agent can't find
```

> **Rule of thumb:** If you'd write a runbook for it, make it a **skill**. The
> `description` is what gets it picked — write it like a trigger, not a title.
