# Instructions

## Your repo's constitution — boring, stable, always-on

---

### What they are

Instructions are markdown that Copilot **automatically injects into every
interaction within their scope**. You never invoke them. They just apply.

> **Trigger:** Automatic · **Best for:** standards, guidelines, and
> expectations that apply broadly across a context.

---

### The flavors — now spanning personal → repo → org → enterprise

```
your-repo/
├── .github/
│   ├── copilot-instructions.md          ← repo-wide (always-on)
│   └── instructions/
│       ├── python-standards.instructions.md   ← path-specific (applyTo glob)
│       ├── react-components.instructions.md   ← path-specific
│       └── testing.instructions.md            ← path-specific
├── AGENTS.md                             ← the cross-agent open standard
└── src/ ...

Plus, configured in the GitHub / IDE UI (no file in the repo):
  • Personal custom instructions   → follow you across all repos
  • Organization custom instructions   → apply across the org   ✅ GA
  • Enterprise custom instructions      → apply across the enterprise
```

> **New since the last talk:** **organization-level custom instructions are GA**
> (including for the coding agent). You no longer need to copy the same rules into
> every repo — set them once for the whole org.

---

### 1. Repo-wide: `copilot-instructions.md`

Applied to **every** request in the workspace. No conditions.

```markdown
<!-- .github/copilot-instructions.md -->
# Project: Contoso API

## Tech stack
- Node.js 22 + TypeScript 5.7 (strict mode)
- Express 5 with Zod validation
- PostgreSQL 17 via Drizzle ORM · Vitest for testing

## Build & test
- `npm run build` · `npm test` · `npm run test:ci` (must pass before PR)

## Conventions
- All API handlers go in `src/routes/`
- Validate every request with Zod — never trust raw input
- Error responses follow RFC 9457 · No default exports
```

---

### 2. Path-specific: `*.instructions.md`

Applied **only** when Copilot touches files matching the `applyTo` glob. This
**glob-scoping is the one thing skills still can't do** — so path-specific
instructions remain irreplaceable.

```markdown
---
description: 'Standards for React component files'
applyTo: 'src/components/**/*.tsx'
---

# React Component Standards
- Function components with arrow syntax
- Props interface exported and named `{Component}Props`
- `clsx` for conditional classNames; co-locate tests
```

---

### 3. Cross-agent: `AGENTS.md`

`AGENTS.md` is the **open, vendor-neutral standard** — read by Copilot and a wide
range of third-party agents. One file, many ecosystems.

```markdown
<!-- AGENTS.md (root of workspace) -->
# Contoso API — Agent Instructions
1. Always run `npm run lint` after making changes
2. Never modify files in `src/generated/` — they are auto-generated
3. Database migrations go in `drizzle/migrations/`
4. Run `npm run test:ci` and ensure 0 failures before committing
```

---

### When to use instructions

✅ Team coding standards and naming conventions
✅ Build/test/lint commands ("always run X before Y")
✅ Architectural constraints and security guardrails
✅ Anything **path-specific** (only instructions do `applyTo` globs)

❌ NOT for one-off tasks → that's a prompt or a skill
❌ NOT for multi-step procedures with assets → that's a skill

> **Rule of thumb:** If violating it would cause a code-review rejection,
> it belongs in instructions.
