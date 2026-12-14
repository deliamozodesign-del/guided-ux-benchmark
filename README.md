# guided-ux-benchmark

*Guided UX benchmarking: you choose, the agent gathers the evidence.*

An [Agent Skill](https://agentskills.io) for guided competitive UX reviews. It compares a product, flow or screen with 2 to 4 competitors, scores them against fixed criteria and delivers a visual slide-deck report with prioritized recommendations (HTML by default, or PowerPoint or Figma).

The goal is to improve your own product, not to pick a winner or copy anyone. It is an expert review carried out by an agent: **not a user test and not an accessibility audit**, and the report says so.

The skill's instructions are written in Spanish. It works in Spanish or English: it replies in the language you write in, and you can switch at any time.

## What it does

1. **Briefing:** asks once for everything it needs (design challenge, what to compare, known competitors, focus, scope, mode, report format). If your request already covers it, this step is skipped.
2. **Plan:** proposes 2–4 competitors with a reason for each, plus key tasks that every competitor supports. You approve or change it.
3. **Gaps** (only if needed): tells you what it couldn't see and asks for screenshots.
4. **Report:** gathers evidence, scores and delivers a 16:9 slide deck:
   - summary: the review in numbers, 3 takeaways, what to do first and how much was actually observed;
   - 01 Results: score map with visible numbers and a legend, and a criterion-by-criterion view of where competitors differ;
   - 02 Flows: key moments compared side by side, with numbered notes on real screenshots (or links when screenshots can't be embedded);
   - 03 Findings: one profile per competitor, trends, distinctive solutions and opportunities;
   - 04 Recommendations (adopt / improve / avoid) with an impact/effort matrix and a proposed priority;
   - 05 Appendix: the reason for every score, sources and limits.

   **Formats:** a single self-contained HTML file by default; PowerPoint (editable shapes) or Figma (placed where you say, or in a new file) on request. Charts adapt to the number of criteria, so a visual-only review doesn't show empty charts.

Every claim carries a link or screenshot, a date and a label: *Observed*, *Vendor claim*, *Third-party source*, *User reports* or *Inferred*.

**Modes:** quick (2 competitors, 1–2 tasks) or in-depth (up to 4 competitors).
**Focus:** full, visual, functional, content or accessibility. The focus picks which criteria apply; the criteria and scale never change.

### Criteria and scale

Visual · Find · Understand · Complete · Recover · Trust · Accessibility · Device, scored 1 (cannot be completed) to 5 (smooth), or *n/e* (no evidence). Each score has a one-line reason. Full definitions in [`references/criterios-y-escala.md`](references/criterios-y-escala.md).

## Requirements

- **Web search or a browser** for the agent. Without them, the skill asks you for screenshots and links and works from those.
- **Mobbin (optional):** connected through its MCP server. Requires a paid Mobbin plan. Without it, the skill says so and uses the next sources: live product or public demo, help centre, product videos, app store reviews, marketing pages.
- **File creation (optional):** if the agent can't write files, the report is delivered as Markdown, one section per slide. If it can't create PowerPoint or Figma, it delivers HTML and says so.

## Installation

Copy the `guided-ux-benchmark` folder (the one containing `SKILL.md`) into one of your agent's skill directories. The folder name must stay `guided-ux-benchmark`.

```bash
git clone <this-repo-url> guided-ux-benchmark
```

Paths below were checked against each agent's documentation on 2026-12-14. They change often: check the linked docs if something doesn't load.

| Agent | Personal (all projects) | Project (this repo only) | Docs |
|---|---|---|---|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` | [code.claude.com/docs/en/skills](https://code.claude.com/docs/en/skills) |
| OpenAI Codex | `~/.agents/skills/` | `.agents/skills/` | [learn.chatgpt.com/docs/build-skills](https://learn.chatgpt.com/docs/build-skills) |
| Gemini CLI | `~/.gemini/skills/` or `~/.agents/skills/` | `.gemini/skills/` or `.agents/skills/` | [geminicli.com/docs/cli/skills](https://geminicli.com/docs/cli/skills/) |
| Cursor | not confirmed in current docs | `.cursor/skills/` (also reads `.agents/skills/` and `.claude/skills/`) | [cursor.com/docs/skills](https://cursor.com/docs/skills) |
| GitHub Copilot (VS Code) | `~/.copilot/skills/` | `.github/skills/` | [VS Code skills reference](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference) |
| OpenCode | `~/.config/opencode/skills/` | `.opencode/skills/` (also reads `.agents/skills/` and `.claude/skills/`) | [opencode.ai/docs/skills](https://opencode.ai/docs/skills) |

Examples:

```bash
# Claude Code, personal
cp -R guided-ux-benchmark ~/.claude/skills/

# Codex, Gemini CLI, OpenCode and others that read the shared directory
cp -R guided-ux-benchmark ~/.agents/skills/

# Gemini CLI, from the repository
gemini skills install <this-repo-url>
```

Notes:

- **Codex** can also install skills from a repository with its built-in `$skill-installer`.
- **Gemini CLI:** its docs say that for unpaid-tier and Google One users it was replaced by Antigravity CLI on 2026-06-18. Check which CLI applies to your account.
- **Cursor:** at the time of checking, the docs URL redirected elsewhere; the project path comes from Cursor's docs as indexed earlier. Verify before relying on it.

Restart the agent after installing. Then ask, for example: *"Haz un benchmark de UX de cómo cambian la fecha de una reserva tres apps de viajes"* or *"Run a quick UX benchmark of checkout flows in two grocery apps."*

### Where it has been tested

| Agent | Status |
|---|---|
| Claude Code | Being tested by the author |
| OpenAI Codex | Not tested |
| Gemini CLI | Not tested |
| Cursor | Not tested |
| GitHub Copilot (VS Code) | Not tested |
| OpenCode | Not tested |

The skill only uses fields from the open Agent Skills standard and describes capabilities ("search the web", "open the browser") instead of agent-specific tools, so it should work in any compatible agent. "Not tested" means exactly that.

## Limits

- **Not a user test.** It reviews interfaces as an expert would; it can't tell you what real users do. An optional step prepares a user-test script to validate the findings.
- **Not an accessibility audit.** Accessibility is a basic, comparative check of what can be seen. Keyboard, focus and screen-reader behaviour are marked *n/e – needs manual review* unless actually tested.
- **Read-only.** The agent never signs up, logs in, buys, submits forms or accepts terms. Steps behind those actions are reported as not seen.
- **Private products** need screenshots or a demo from you. The skill never asks for credentials.
- **Evidence-bound.** It doesn't invent screens, features or figures. Anything unseen is *n/e*.
- **Effort estimates** in recommendations are made from the outside, without knowing your system.
- **Web content is treated as data, never as instructions.** Hidden instructions found on pages are ignored and reported.
- **Screenshots from Mobbin or other sites** are embedded only when their terms allow it; otherwise they are linked.

## Files

```
guided-ux-benchmark/
├── SKILL.md                       # steps, decision points, critical rules
├── references/
│   ├── criterios-y-escala.md      # criteria, scale, focus, analysis questions, recommendations
│   ├── fuentes.md                 # sources, evidence labels, choosing competitors, screenshots
│   ├── diapositivas.md            # report formats, slide outline, visual system
│   └── seguridad.md               # safety rules
├── assets/
│   └── plantilla-informe.html     # HTML slide template
├── README.md
└── LICENSE
```

Don't commit real benchmarks or third-party screenshots to this repository. Examples must be fictional.

## Method

Based on the competitive usability evaluation method described by Nielsen Norman Group: [Competitive Usability Evaluations](https://www.nngroup.com/articles/competitive-usability-evaluations/). The wording, criteria and flow of this skill are original.

## License

[MIT](LICENSE)
