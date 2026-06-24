# Practical Operating Model

## The plan you can use tomorrow — skills-first edition

---

### Step 1 — Write your repo's constitution

`.github/copilot-instructions.md` (and/or `AGENTS.md` for cross-agent reach):

```markdown
# Project: [Name]
## Stack          [language, framework, db]
## Build & test   [build] · [test] · [lint]
## Non-negotiables [top 5–10 standards, security, architecture]
```

**15 min. Every Copilot interaction improves immediately. Keep it lean — it's
billed on every request.**

---

### Step 2 — Add path-specific instructions

The one job only instructions can do (`applyTo` globs):

```
.github/instructions/
├── api-routes.instructions.md       → applyTo: 'src/routes/**'
├── react-components.instructions.md → applyTo: 'src/components/**'
└── tests.instructions.md            → applyTo: '**/*.test.ts'
```

**30 min. Context-aware guidance without noise.**

---

### Step 3 — Default to skills for repeatable work

Encode your team's common procedures as skills — they auto-load, ship assets,
and work in the IDE, on GitHub.com, in the CLI, and in the Copilot App:

```
.github/skills/
├── new-endpoint/SKILL.md        ← scaffold a validated REST endpoint
├── create-migration/SKILL.md    ← diff schema → SQL (+ templates/)
└── debug-ci/SKILL.md            ← triage a failing GitHub Action
```

**1–2 hrs. This is where most of your leverage now lives.**
*(Keep tiny prompt files only where you want an explicit, IDE-local trigger.)*

---

### Step 4 — Define specialist agents (and scale them)

```
.github/agents/            ← repo-level
├── implementer.md   ├── reviewer.md   ├── planner.md

org .github / .github-private → push standard personas org/enterprise-wide
```

**1–2 hrs. Personas + tool restrictions + per-agent model choice.**

---

### Step 5 — Add tools & enforcement

```
MCP servers   → external tools/data (GitHub, browser, DB)
Hooks         → guaranteed actions (format on edit, block secrets via preToolUse)
```

**Now Copilot can reach the outside world and you have deterministic guardrails.**

---

### The maturity curve

```
Day 1            Week 1            Month 1            Month 2+
  │                │                  │                  │
  ▼                ▼                  ▼                  ▼
┌────────┐   ┌──────────────┐   ┌──────────────┐   ┌────────────────┐
│ Instruc-│   │ + path rules │   │ + Skills     │   │ + Agents, MCP, │
│ tions   │ → │  (applyTo)   │ → │ (the core)   │ → │   Hooks; scale │
│         │   │              │   │              │   │   org/ent      │
└────────┘   └──────────────┘   └──────────────┘   └────────────────┘
"follows our  "context-aware"   "has our         "runs our workflow,
 standards"                      expertise"        governed at scale"
```

---

### Common pitfalls

| Pitfall                              | Fix                                          |
|--------------------------------------|----------------------------------------------|
| Giant always-on instructions         | Split by `applyTo`; move how-to into skills  |
| Building a prompt file for everything| Default to a **skill** (portable, auto-loaded)|
| Skill that does too many things      | One skill = one verb ("deploy", "migrate")   |
| Agent without tool restrictions      | Always set `tools:` in frontmatter           |
| Hand-rolling org rollout per repo    | Org instructions + org/ent agents + skills repo |

> **You don't need all seven on day one.** Start with instructions, make skills
> your default, and add agents, MCP, and hooks as your team's AI fluency grows.
