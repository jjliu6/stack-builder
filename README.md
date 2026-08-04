# stack-builder

**Don't install someone else's AI stack. Generate your own.**

`stack-builder` is a meta-skill for Claude, OpenClaw, and any SKILL.md-compatible agent. Instead of handing you a prompt pack built around someone else's workflow (the [gstack](https://github.com/garrytan/gstack) coupling problem), it studies *you* — your context, your projects, your existing skills — and designs a personal AI stack that does three things:

**Mirror** your signature strengths × **Compensate** your real breakdowns × **Amplify** your finished work

## How it works

Say **"build my stack"** to an agent with this skill installed. It will:

1. **Observe before asking** — harvest your conversation history, project docs, installed skills, and connected tools (read-only, scoped to this task), then show you a profile draft: *"here's what I can already see — what did I get wrong?"*
2. **Interview for gaps only** — including strength-mining: what do people repeatedly come to *you* for?
3. **Inventory what you already have** — most people have unconsciously built half their stack; existing skills get recruited, never duplicated.
4. **Map your actual loop** — your value-creation loop and your delivery loop, not a template sprint.
5. **Compose a role portfolio** — up to 5 skills across five role types: Mirror / Operator / Counterweight / Gatekeeper / Amplifier.
6. **Generate installable SKILL.md files** + a blueprint doc, with three explicit exits (generate only / install / install + version in a git repo).
7. **Iterate** — come back after 1-2 weeks of real use and report what felt wrong; fixes follow a strict repair order.

## Design principles

- **Pattern, not pack** — never a template stack; every stack is derived from observation + interview
- **Pure prompts** — no binaries, no telemetry, no dependencies; everything is auditable in full
- **No vanity metrics** — measures outcomes ("insights that became shipped actions"), never lines of code
- **Budget rule** — every generated skill stays under ~150 lines; an instruction the model can't hold is a boundary that doesn't exist
- **Honest limits** — structural validation ≠ behavioral validation; same-model review blind spots are disclosed, not hidden

## Install

`stack-builder` is one plain `SKILL.md` — YAML frontmatter plus markdown, no code, no dependencies. Since [Agent Skills](https://agentskills.io) became an open standard, dozens of agents read the same folder, so this is not a Claude-only skill.

**If your agent supports skills**, drop the `stack-builder/` folder into its skills directory:

| Agent | Where it goes |
|---|---|
| **Claude Code** | `~/.claude/skills/stack-builder/` |
| **Claude** (claude.ai / desktop / Cowork) | zip the folder, rename it `stack-builder.skill`, send it to a chat to save it — or grab the release file |
| **Codex CLI** | `~/.codex/skills/stack-builder/` — or `.agents/skills/` for one project |
| **Cursor** | `~/.cursor/skills/stack-builder/` — or `.cursor/skills/` to share it via git |
| **Manus** | Skills → **+ Add** → upload the zipped folder, or import this repo from GitHub |
| **ChatGPT** | Plugins → Skills → **+** → upload (personal skills are Business/Enterprise/Edu only for now) |
| **OpenClaw** | `clawhub install <owner>/stack-builder` (once published on [ClawHub](https://clawhub.ai)) |
| **Gemini CLI, Goose, VS Code / Copilot, Windsurf, Junie, Kiro…** | same pattern, their own skills directory |

Then just say: `build my stack` / `帮我建我自己的 stack`. On agents that list skills by slash command (Manus, Codex), `/stack-builder` works too.

**If your agent has no skills support** — a custom GPT, a Gemini Gem, a bare chat window — paste everything below the frontmatter into whatever that platform calls its instructions field, then say `build my stack`. Two caveats:

- The body runs ~11k characters, over a custom GPT's 8k instructions cap. Upload `SKILL.md` as a Knowledge file instead and point the Instructions box at it.
- Phase 0 harvests whatever context the host exposes — installed skills, project docs, connected tools. In a bare chat window there is none, so the skill leans harder on the interview. It still works; it just asks more.

## Origin

Born from building [E-Stack](https://github.com/jjliu6/E-Stack) — a personal stack for a product-minded solo founder — then extracting the *method* instead of shipping the *result*. v2.0 incorporates feedback from a full cross-model test run (the skill was executed by a different AI on a different platform, and its critique was adversarially reviewed and selectively merged).

The interaction language follows the user: interview, blueprint, and generated skills all come out in whatever language you speak to it.

## About the author

Built by **Eric (Junjie Liu)** — founder of **[Philosophie AI](https://philosophie.ai)**, providing AI training, consulting, and custom development for Fortune 500 companies and top universities, and building AI-native products ([PhilosophieBook](https://book.philosophie.ai), Estha for Mac).

stack-builder is the extracted method behind how we design AI workflows — for ourselves and for clients. If you want a stack designed hands-on for your team, AI upskilling, or a custom AI solution built for your organization:

📮 junjie@philosophie.ai · [LinkedIn](https://linkedin.com/in/junjieliu/) · [philosophie.ai](https://philosophie.ai)

## License

MIT
