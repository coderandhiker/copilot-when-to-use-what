# Skills

## The 2026 centerpiece — portable, auto-discovered capabilities

---

### What they are

A Skill is a **folder of instructions, scripts, and resources** that Copilot
**loads automatically when it's relevant to your task**. It teaches an agent how
to do one thing well, and travels across agents and repos.

> **Trigger:** Automatic — *Copilot chooses* the skill when your prompt matches
> its description · **Best for:** multi-step workflows with bundled assets that
> should be loaded only as needed.

> **Status:** GA. The Agent Skills spec is an **open standard**
> ([agentskills/agentskills](https://github.com/agentskills/agentskills)), shared
> across AI systems. Skills work with the **Copilot cloud agent, Copilot code
> review, the Copilot CLI, the GitHub Copilot App**, and **agent mode in VS Code
> & JetBrains**.

---

### Anatomy of a skill

```
.github/skills/
├── deploy-preview/
│   ├── SKILL.md                  ← required: entry point
│   ├── deploy.sh                 ← supporting script
│   └── examples/preview-config.yaml
└── create-migration/
    ├── SKILL.md
    ├── migrate.ts
    └── templates/{create-table.sql, alter-table.sql}
```

```markdown
---
name: deploy-preview
description: >
  Deploy a short-lived preview environment for the current branch
  so changes can be tested before merge. Use when a user wants a
  live preview of a pull request.
---

# Deploy Preview
## When to use
When a user wants to preview changes live before merging a PR.

## Steps
1. Read the branch: `git branch --show-current`
2. Build: `docker build -t preview-$BRANCH .`
3. Deploy: `bash deploy.sh $BRANCH`
4. Return the preview URL to the user.
```

> The `description` is load-bearing: it's how Copilot decides **when** to reach
> for the skill. Write it like a trigger, not a title.

---

### Where skills live (project → personal → soon org/enterprise)

```
Project (shared via the repo):
  .github/skills/<name>/SKILL.md
  .claude/skills/<name>/SKILL.md      ← cross-agent
  .agents/skills/<name>/SKILL.md      ← cross-agent

Personal (your machine, every repo):
  ~/.copilot/skills/<name>/SKILL.md
  ~/.agents/skills/<name>/SKILL.md
```

> **Org & enterprise skills are "coming soon."** Until then, the field workaround
> is a **shared skills repo** (vendored via a `skills.sh` + lockfile, or a
> Copilot plugin) — see the scaling slide.

---

### Discovering & sharing skills

```bash
gh skill            # discover & install skills from GitHub repos (GitHub CLI)
copilot             # in the Copilot CLI, skills load automatically when relevant
```

Curated collections to borrow from:
- **`github/awesome-copilot`** — GitHub's community skills, agents, and prompts
- **`anthropics/skills`** — Anthropic's open skill library (same `SKILL.md` format)

---

### Skills vs. Instructions — the crucial difference

```
Instructions:  "Always use Zod for validation"
               → passive, always-on, no action

Skills:        "Here's HOW to scaffold a validated endpoint — template,
                test, and registration — loaded when the task matches"
               → active, model-invoked, produces output + ships assets
```

> **Rule of thumb:** Instructions set the rules. **Skills teach the moves** —
> and in 2026 they're the first tool most teams reach for.
