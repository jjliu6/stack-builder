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

- **Claude (claude.ai / Cowork)**: zip the `stack-builder/` folder as `stack-builder.skill` and send it to a chat to save it — or grab the release file.
- **Claude Code**: copy the folder to `~/.claude/skills/stack-builder/`.
- **OpenClaw**: `clawhub install <owner>/stack-builder` (once published on [ClawHub](https://clawhub.ai)).

Then just say: `build my stack` / `帮我建我自己的 stack`.

## Origin

Born from building [E-Stack](https://github.com/jjliu6/E-Stack) — a personal stack for a product-minded solo founder — then extracting the *method* instead of shipping the *result*. v2.0 incorporates feedback from a full cross-model test run (the skill was executed by a different AI on a different platform, and its critique was adversarially reviewed and selectively merged).

The interaction language follows the user: interview, blueprint, and generated skills all come out in whatever language you speak to it.

## About the author

Built by **Eric (Junjie Liu)** — founder of **[Philosophie AI](https://philosophie.ai)**, providing AI training, consulting, and custom development for Fortune 500 companies and top universities, and building AI-native products ([PhilosophieBook](https://book.philosophie.ai), Estha for Mac).

stack-builder is the extracted method behind how we design AI workflows — for ourselves and for clients. If you want a stack designed hands-on for your team, AI upskilling, or a custom AI solution built for your organization:

📮 junjie@philosophie.ai · [LinkedIn](https://linkedin.com/in/junjieliu/) · [philosophie.ai](https://philosophie.ai)

## License

MIT
