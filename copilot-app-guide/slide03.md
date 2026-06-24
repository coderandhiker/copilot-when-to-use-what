# Set Up Your Repo First

## `AGENTS.md` + custom instructions are the foundation the app respects

---

### Do this before anything else

Skills, agents, and MCP all sit *on top of* a well-instructed repo. The app
reads the same custom-instruction files the rest of the Copilot platform does —
so a repo that is set up correctly works everywhere, including here.

```
your-repo/
├── AGENTS.md                              ← agent-facing project guide
├── .github/
│   ├── copilot-instructions.md            ← repo-wide, always-on
│   └── instructions/
│       ├── tests.instructions.md          ← path-scoped (applyTo globs)
│       └── api.instructions.md
└── ...
```

| File | Scope | Loaded |
|------|-------|--------|
| `.github/copilot-instructions.md` | Whole repo | Always, every session |
| `.github/instructions/*.instructions.md` | Path-specific (via `applyTo`) | When matching files are touched |
| `AGENTS.md` | Whole repo, agent-facing | Always (the cross-tool standard) |

---

### `AGENTS.md` — the agent-facing constitution

`AGENTS.md` is the open, tool-agnostic file for telling *any* coding agent how
your project works. Keep it concrete and operational:

```markdown
# AGENTS.md

## Project
Next.js 15 app router + TypeScript. pnpm only — never npm or yarn.

## Build & test (run these, in order)
- pnpm install
- pnpm lint && pnpm typecheck
- pnpm test   # Vitest; all tests must pass before a PR

## Conventions
- Validate all external input with Zod.
- Co-locate tests as *.test.ts next to the source file.
- Never edit files under src/generated/.

## Pull requests
- Conventional Commit titles. Link the issue with "Closes #<n>".
```

> **Why it matters in the app:** in Autopilot mode the agent acts on this file
> *without you in the loop*. Vague instructions → vague autonomous work.

---

### Setting instructions inside the app

The app gives you two UI levels in addition to the in-repo files:

- **Global instructions** — app **Settings → General**. Apply across every
  session you run, regardless of repo. Use for personal style ("explain your
  plan before editing," "prefer small PRs").
- **Repository instructions** — app **Settings → Projects**, under the
  repository name. Apply to every session for that repo.

```
Precedence (broad → specific):
  Global (Settings)  →  AGENTS.md / repo instructions  →  path .instructions.md
```

> **Rule of thumb:** Commit project rules to **`AGENTS.md` / `.github`** so the
> whole team and every agent inherit them. Reserve the app's **global**
> instructions for *your* personal preferences only.
