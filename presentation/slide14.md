# Scaling to Org & Enterprise

## Distribution, governance, and the cost of customization

---

### What scales today vs. what you work around

| Primitive          | Personal | Repo | Org | Enterprise |
|--------------------|:--------:|:----:|:---:|:----------:|
| Custom instructions|    ✓     |  ✓   |  ✓ (GA) |     ✓      |
| Custom agents      |    ✓     |  ✓   |  ✓  |     ✓      |
| Agent skills       |    ✓     |  ✓   |  soon | soon      |
| Hooks              |  ✓ (CLI) |  ✓   |  via repo | via repo |
| MCP servers        |    ✓     |  ✓   |  via repo settings | via policy |

> **The asymmetry to remember:** **custom agents already distribute org &
> enterprise-wide; skills don't yet.** So "one persona for every developer" →
> custom agent today. "One capability everywhere" → vendor a shared skills repo
> until org skills land.

---

### The shared-skills workaround (field pattern)

```
1. Put skills in a dedicated repo:        acme/copilot-skills
2. Vendor them into each project:
     - a checked-in skills.sh + lockfile  (npm-package style), or
     - a Copilot plugin that bundles them
3. Pin versions so every dev gets the SAME, latest, vetted skills.
4. Don't let devs pull random skills from the internet → review & vet first.
```

This answers the #1 enterprise question: *"How do I deploy this to all my devs
easily?"* — with versioning, consistency, and supply-chain safety.

> **Where this is heading:** internal signals point to **plugins and a Copilot
> plugin marketplace** (with **enterprise-managed plugins**) becoming the
> sanctioned path for org-wide skill/agent distribution. The trajectory is
> **skills → plugins → centrally governed standardization** — so design your
> shared-skills repo today in a way you can later publish as a plugin.

---

### Governance checklist

```
✓ Org custom instructions   → baseline standards, set once (GA)
✓ Custom agents at org/ent   → standard personas (reviewer, auditor)
✓ preToolUse hooks           → block dangerous commands, scan for secrets
✓ Vetted MCP servers         → approved tools only; no rogue integrations
✓ A skills review process    → treat skills like dependencies (PRs, owners)
```

---

### The cost dimension — new in the usage-based era

With **usage-based billing**, customization isn't just about quality — it's about
**tokens**. Every always-on byte is paid for on every request.

```
Always-on (instructions)  → costs tokens on EVERY request → keep it lean
Loaded-on-demand (skills) → costs tokens only when relevant → cheaper at scale
Model choice per session  → match model to task; don't pay frontier prices
                            for boilerplate
```

| Symptom                          | Fix                                            |
|----------------------------------|------------------------------------------------|
| Giant `copilot-instructions.md`  | Split into `*.instructions.md`; move how-to into skills |
| Everything in always-on context  | Convert procedures to **skills** (loaded only when needed) |
| One expensive model for all work | Pick the model per **session/agent** by task   |
| Re-explaining the same task      | Encode it once as a skill; stop paying to re-prompt |

> **Rule of thumb:** Put *rules* in always-on instructions (small), put
> *procedures* in on-demand skills (loaded only when relevant). That's better
> answers **and** a smaller bill.
