# Agents, Skills, Prompts, Instructions, MCP & Hooks

Presentation materials for a talk on customizing GitHub Copilot — the
**GitHub Copilot App** (now GA), **Agent Mode in VS Code**, the **Copilot CLI**,
and the **Copilot SDK** — with cross-references to Claude Code for conceptual
continuity. Every claim is anchored to GitHub's official
[customization cheat sheet](https://docs.github.com/en/copilot/reference/customization-cheat-sheet).

## Slide outline

| Slide | Topic |
|-------|-------|
| 0 | Title — the seven-primitive customization stack |
| 1 | The Problem — why these terms confuse people |
| 2 | The Mental Model — trigger × payload |
| 3 | Instructions — now personal → repo → org → enterprise |
| 4 | Prompt Files |
| 5 | Skills — the 2026 centerpiece |
| 6 | The Skills-First Shift — practitioner consensus |
| 7 | Agents — custom personas, org/enterprise scoped |
| 8 | Sub-Agents — runtime delegation with isolation |
| 9 | MCP Servers — external tools & live data |
| 10 | Hooks — deterministic lifecycle automation |
| 11 | The Spectrum — full comparison & decision flow |
| 12 | IDE & Surface Support — the official matrix |
| 13 | The Copilot App Era — the new orchestration hub |
| 14 | Scaling to Org & Enterprise — governance & cost |
| 15 | Practical Operating Model — skills-first plan |
| 16 | Handoffs |
| 17 | Key Takeaways |
| sources | Sources & Further Reading |

## Key concepts covered

- **Instructions** — `copilot-instructions.md`, `*.instructions.md` (`applyTo` globs), `AGENTS.md`; personal/org/enterprise scopes
- **Prompt Files** — `.prompt.md` with input variables (IDE-only)
- **Skills** — `SKILL.md` bundles (GA, open standard, auto-discovered, the 2026 default)
- **Agents** — custom personas with tools/model; repo → org → enterprise distribution
- **Sub-Agents** — isolated, runtime delegation (not a file format)
- **MCP Servers** — external tools and real-time data over an open protocol
- **Hooks** — deterministic shell commands at agent lifecycle points (GitHub.com + CLI)
- **The Copilot App** — the GA desktop home for agent-driven development

## What changed in this revision

This deck was substantially refreshed (June 2026) to reflect current industry
guidance and GitHub's frontier work:

- Reframed around the **official customization cheat sheet** and added the
  **IDE & surface support matrix**.
- Added **MCP servers** and **the GitHub Copilot App (GA)** as first-class topics.
- Added the **skills-first shift** — skills increasingly absorbing prompt files —
  and the DRY "tiny prompt file calls a skill" pattern.
- Corrected **sub-agents** to GitHub's framing: a runtime process, not a file.
- Updated **hooks** to GitHub's JSON format and lifecycle events (`preToolUse`,
  `postToolUse`, `sessionStart`, …) and their GA on GitHub.com + CLI.
- Added **org/enterprise scaling** (org custom instructions GA; org/enterprise
  custom agents; the shared-skills workaround) and **token/cost optimization**
  for the usage-based-billing era.

## Rendering

The slides use standard Markdown with Mermaid diagrams. They render well in:

- GitHub's markdown viewer (Mermaid supported natively)
- VS Code with a Markdown preview extension
- Any static site generator that supports Mermaid (Docusaurus, MkDocs, etc.)

### Single-file slideshow (`viewer.html`)

`viewer.html` is a self-contained slideshow generated from `presentation/*.md`
via the [`presentation-viewer`](.github/skills/presentation-viewer/SKILL.md)
skill. Open it in any browser — dark theme, Mermaid support, keyboard navigation
(← / →), and a slide picker. Regenerate it after editing slides by re-running the
skill.

## Accuracy

All citations were verified against live documentation as of **June 24, 2026**.
AI work moves FAST — if you see something that looks incorrect, it may not be
June 24, 2026 anymore :) Source links are collected in
[`presentation/sources.md`](presentation/sources.md).

## License

[MIT](LICENSE)
