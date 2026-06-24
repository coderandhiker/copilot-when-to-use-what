# Agents, Sub-Agents, Prompts, Instructions & Skills

Presentation materials for a February 2026 talk on customizing GitHub Copilot
(Agent Mode in VS Code, CLI, and SDK) — with cross-references to Claude Code
for conceptual continuity.

## Slide outline

| Slide | Topic |
|-------|-------|
| 0 | Title |
| 1 | The Problem — why these terms confuse people |
| 2 | The Mental Model — persistence × scope |
| 3 | Instructions |
| 4 | Prompt Files |
| 5 | Skills |
| 6 | Agents |
| 7 | Sub-Agents |
| 8 | The Spectrum — full comparison & decision flow |
| 9 | The Multi-Agent Reality — VS Code as hub |
| 10 | Practical Operating Model — five-step plan |
| 11 | Handoffs |
| 12 | Key Takeaways |
| 13 | Bonus: Hooks — lifecycle automation |
| sources | Sources & Further Reading |

## Key concepts covered

- **Instructions** — `copilot-instructions.md`, `*.instructions.md`, `AGENTS.md`
- **Prompt Files** — `.prompt.md` with variables, tool/agent references
- **Skills** — `SKILL.md` bundles (GA as of VS Code 1.109)
- **Agents** — `.agent.md` personas with tools and model preferences
- **Sub-Agents** — isolated delegation between agents
- **Handoffs** — guided user-in-the-loop workflows
- **Hooks** — deterministic shell commands at agent lifecycle points

## Rendering

The slides use standard Markdown with Mermaid diagrams. They render well in:

- GitHub's markdown viewer (Mermaid supported natively)
- VS Code with a Markdown preview extension
- Any static site generator that supports Mermaid (Docusaurus, MkDocs, etc.)

## Accuracy

All citations were verified against live documentation as of **February 24, 2026**. AI work moves FAST - if you see something that looks incorrect, it may not be February 24, 2026 anymore :) Source links are collected in [`presentation/sources.md`](presentation/sources.md).

## Companion deck — Doing It Right in the GitHub Copilot App

A second, standalone guided deck lives in [`copilot-app-guide/`](copilot-app-guide/).
Where the deck above answers *which* customization to use, this one is a
hands-on, opinionated guide to using those customizations **correctly inside the
GitHub Copilot app** — the agent-native desktop experience that went generally
available on **June 17, 2026**.

| Slide | Topic |
|-------|-------|
| 0 | Title |
| 1 | What the Copilot app is |
| 2 | The core mental model — sessions, canvases, My Work, agent merge |
| 3 | Set up your repo first — `AGENTS.md` + custom instructions |
| 4 | Skills in the app |
| 5 | Custom agents & sub-agents |
| 6 | MCP servers & your own model (BYOK) |
| 7 | Hooks & guardrails |
| 8 | Cloud automations |
| 9 | A correct end-to-end run |
| 10 | Anti-patterns |
| 11 | Key takeaways |
| sources | Sources & Further Reading |

Every claim is grounded in the public [`github/app`](https://github.com/github/app)
repo (README + changelog) and the official GitHub Copilot documentation. Source
links are in [`copilot-app-guide/sources.md`](copilot-app-guide/sources.md).

### Rendering / regenerating

The rendered single-file viewer is committed at
[`copilot-app-guide.html`](copilot-app-guide.html) — open it in any browser
(dark theme, Mermaid diagrams, keyboard navigation, slide picker).

It is generated from the markdown slides with the
[`presentation-viewer`](.github/skills/presentation-viewer/) skill, which embeds
each slide into the skill's `template.html`. To regenerate after editing the
slides, re-run the `presentation-viewer` skill against `copilot-app-guide/` with
the output set to `copilot-app-guide.html`. The build embeds each slide's raw
markdown as a JS template literal (escaping backticks and `${`), so the
`slides` and `titles` arrays stay in sync.

> The original `presentation/` slides and `viewer.html` are unchanged by this
> deck.

## License

[MIT](LICENSE)
