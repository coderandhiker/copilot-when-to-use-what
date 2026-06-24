# The Skills-First Shift

## What changed in practitioner consensus this year

---

### The frontier conversation, in one line

> *"I've started ditching all prompts / instructions / agents.md files for just
> skills."* — and the more nuanced reply: *"Replacing prompt files and instructions
> with skills, yes. But I still want **personas / specialist agents**."*

That tension is the whole story of 2026 customization.

---

### Why skills are absorbing prompt files

```
A prompt file is:   a parameterized recipe you invoke by name
A skill is:         a recipe + assets + a description that lets Copilot
                    invoke it for you, across repos and surfaces

  Skill ⊇ Prompt file   →   so skills are quietly winning
```

| Capability                        | Prompt file | Skill |
|-----------------------------------|:-----------:|:-----:|
| Parameterized, multi-step recipe  |      ✓      |   ✓   |
| Auto-discovered (model-invoked)   |      ✗      |   ✓   |
| Bundles scripts & reference files |      ✗      |   ✓   |
| Portable across repos / agents    |   limited   |   ✓   |
| Works on GitHub.com & the CLI     |      ✗      |   ✓   |
| **Path/glob scoping** (`applyTo`) |      ✗      |   ✗ ← instructions only |

---

### The DRY pattern teams are adopting

Keep prompt files (where you still want an explicit trigger) **tiny** — a
one-liner that points at a skill — so there's a single source of truth:

```markdown
---
description: 'Ship a preview environment'
---
Run the **deploy-preview** skill for the current branch.
```

Same idea as an alias / shortcut. The logic and assets live in the skill;
the prompt file is just a memorable handle.

---

### What skills still can't do (so don't delete these yet)

```
✗ Glob-scoped, always-on rules       → keep *.instructions.md
✗ A named persona with a fixed
  toolset & model                    → keep custom agents
✗ Org / enterprise-wide distribution  → "coming soon"; vendor a shared
                                        skills repo for now
```

---

### The takeaway

```
        2025 mindset                    2026 mindset
  ┌────────────────────────┐     ┌────────────────────────────┐
  │ Pick the right FILE     │     │ Stock the workshop;         │
  │ type for each task      │ →   │ let Copilot pick the tool   │
  │ (instructions/prompt/…) │     │ (skills + agents + MCP)     │
  └────────────────────────┘     └────────────────────────────┘
```

> **Rule of thumb for 2026:** *Default to a skill.* Fall back to instructions
> for glob-scoped rules, and to a custom agent when you need a persona. Everything
> else is increasingly a skill.
