# IDE & Surface Support

## The same primitive behaves differently per surface

---

### Support matrix (GitHub's official feature comparison)

`✓` supported · `✗` not supported · `P` preview

| Feature             | VS Code | Visual Studio | JetBrains | Eclipse | Xcode | GitHub.com | Copilot CLI |
|---------------------|:-------:|:-------------:|:---------:|:-------:|:-----:|:----------:|:-----------:|
| Custom instructions |    ✓    |       ✓       |     P     |    P    |   P   |     ✓      |      ✓      |
| Prompt files        |    ✓    |       ✓       |     P     |    ✗    |   P   |     ✗      |      ✗      |
| Custom agents       |    ✓    |       ✓       |     P     |    P    |   P   |     ✓      |      ✓      |
| Subagents           |    ✓    |       ✗       |     P     |    P    |   P   |     ✗      |      ✓      |
| Agent skills        |    ✓    |       ✓       |     P     |    ✗    |   ✗   |     ✓      |      ✓      |
| Hooks               |    P    |       ✗       |     ✗     |    ✗    |   ✗   |     ✓      |      ✓      |
| MCP servers         |    ✓    |       ✓       |     ✓     |    ✓    |   ✓   |     ✓      |      ✓      |

---

### What the matrix is telling you

```
• MCP servers are the ONLY thing supported everywhere — the universal layer.
• Prompt files are IDE-only — absent on GitHub.com and the CLI.
  → For anything that must work on GitHub.com or the CLI, use a SKILL.
• Hooks are GA where automation runs unattended (GitHub.com + CLI),
  still preview in the editor (VS Code).
• Custom instructions, custom agents & skills are the broad, portable core.
```

---

### Designing for portability

```
Want it to work EVERYWHERE (IDE + GitHub.com + CLI + Copilot App)?
   → Custom instructions  +  Skills  +  Custom agents  +  MCP

Editor-only conveniences?
   → Prompt files (VS Code / Visual Studio)

Unattended / CI-like enforcement?
   → Hooks (GitHub.com cloud agent + CLI)
```

> **Rule of thumb:** Pick the primitive by *where the work runs*, not just by
> what it does. A beautiful prompt-file workflow is useless to your cloud agent
> or CLI — there, it has to be a skill.

> **Practice:** GitHub recommends running the **latest stable** IDE, Copilot CLI,
> and extension versions — preview cells (`P`) graduate fast.
