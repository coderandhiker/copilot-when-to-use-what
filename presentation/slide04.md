# Prompt Files

## Reusable macros you invoke on demand

---

### What they are

Prompt files are `.prompt.md` files — **saved recipes** you invoke explicitly via
the chat prompt picker or by referencing them. They take input variables, so you
run the same task with different inputs each time.

> **Trigger:** Manual (reference in chat / prompt picker) ·
> **Best for:** focused, single tasks you run once with different inputs.

> **Status & reach:** Supported in VS Code & Visual Studio (GA), preview in
> JetBrains and Xcode. **Not** on GitHub.com or the CLI — there, the same job is
> done by **skills**. (See the IDE & surface matrix later.)

---

### Anatomy of a prompt file

```markdown
---
description: 'Scaffold a complete REST endpoint with validation, handler, and test'
tools: ['runInTerminal', 'search', 'edit']
---

# New API Endpoint

## Inputs
- **Resource name:** ${input:resource}   (e.g., "users", "orders")
- **HTTP method:**   ${input:method}     (e.g., GET, POST, PUT, DELETE)

## Steps
1. Create `src/routes/${resource}.ts` with a Zod schema, an Express handler
   that validates input and calls the service layer, and RFC 9457 errors.
2. Create `src/routes/${resource}.test.ts` (happy-path, 400, 404).
3. Register the route in `src/routes/index.ts`.
4. Run `npm run lint` and `npm test` to verify.

## Template
Use the pattern in `src/routes/health.ts` as a reference.
```

---

### Invoking a prompt file

In chat, open the prompt picker and choose it (or reference it directly):

```
/new-api-endpoint   resource: products   method: POST
```

Copilot fills in the variables and executes the multi-step plan — creating files,
running tests, and fixing lint errors.

---

### Context variables

| Category    | Variables                                                              |
|-------------|------------------------------------------------------------------------|
| Workspace   | `${workspaceFolder}`, `${workspaceFolderBasename}`                     |
| Selection   | `${selection}`, `${selectedText}`                                      |
| File        | `${file}`, `${fileBasename}`, `${fileDirname}`                         |
| User input  | `${input:varName}`, `${input:varName:placeholder}`                     |

> `${input:x}` prompts the user when the file runs; the rest are filled from
> editor state.

---

### The honest 2026 take

Inside GitHub, many practitioners have started **collapsing prompt files into
skills** — because a skill does everything a prompt file does *and* is
auto-discovered, portable across repos, and works on GitHub.com and the CLI.

A popular pattern (next slide): keep prompt files **tiny** — one line that
"calls" a skill — so you stay DRY and don't retype "run the X skill."

> **Rule of thumb:** Reach for a prompt file when you want an **explicit,
> IDE-local, parameterized recipe** *you* trigger. If you find yourself wanting
> it auto-discovered or shared everywhere, it wants to be a **skill**.
