# Key Takeaways

## Seven primitives, one mental model

---

### The one-liner for each

```
┌───────────────────────────────────────────────────────────────────┐
│                                                                    │
│  Instructions   "Always do this"          → your repo's laws       │
│                                                                    │
│  Prompt Files   "When I ask, do this"     → IDE-local recipes      │
│                                                                    │
│  Skills         "Here's how to do this"   → teachable, auto-loaded │
│                                              (your 2026 default)   │
│                                                                    │
│  Agents         "You are this person"     → personas, org-scoped   │
│                                                                    │
│  Sub-Agents     "Delegate this part"      → isolated, at runtime   │
│                                                                    │
│  MCP Servers    "Use this tool / data"    → reach outside the repo │
│                                                                    │
│  Hooks          "This must always happen" → deterministic guardrails│
│                                                                    │
└───────────────────────────────────────────────────────────────────┘
```

---

### The three things to remember

**1. They're layers, not alternatives**

```
Instructions ⊂ Skills ⊂ Agents ⊂ Sub-Agents  +  MCP (tools)  +  Hooks (enforcement)
     ↑                                    ↑
  foundation                         orchestration
```

You use all seven — each at the right level.

---

**2. In 2026, default to a skill**

```
Glob-scoped, always-on rule?     → Instructions
A named persona, org-wide?       → Custom agent
External tool or live data?      → MCP server
Must always happen?              → Hook
Everything else repeatable?      → Skill   ← start here
```

Skills are absorbing prompt files because a skill does more *and* auto-loads,
ships assets, and works across every surface.

---

**3. The mental model is portable — and the surface is now the Copilot App**

```
Same concepts, open standards:
  AGENTS.md   → Copilot + Claude + third-party agents
  SKILL.md    → identical spec across ecosystems
  MCP         → one protocol, every agent

Same customizations run in: VS Code · GitHub.com · Copilot CLI · Copilot App
```

---

### Go build something

```
 ┌──────────────────────────────────────────────┐
 │   touch AGENTS.md                             │
 │   mkdir -p .github/skills/my-first-skill      │
 │   $EDITOR .github/skills/my-first-skill/SKILL.md │
 │                                               │
 │   # Constitution + first skill. You've started.│
 └──────────────────────────────────────────────┘
```

> **The best AI customization is the one your team actually commits to the repo.**

---

*Thank you* · Next in this series: **using these primitives correctly inside the
GitHub Copilot App.**
