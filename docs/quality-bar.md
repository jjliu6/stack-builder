# The Quality Bar

> **⚠️ This is a measuring stick, not a template.**
> The two benchmark stacks below define what "good" means — they do NOT define what your output should look like. Copying any role, name, or structure from them into a user's stack is a failure, not a shortcut. A generated stack must resemble its **owner**, not either benchmark.

## Why two benchmarks that look nothing alike

**[E-Stack](https://github.com/jjliu6/E-Stack)** (Eric — product-minded solo founder, coding newbie): 7 existing skills *recruited* + only 4 built new (insight officer, product partner with a devil's-advocate stage, patient-CTO build skill that teaches while doing, pre-ship gatekeeper). Chinese-first, teaching-mode everywhere, metrics = "insights that became shipped actions".

**[gstack](https://github.com/garrytan/gstack)** (Garry Tan — veteran engineer-CEO): 23 agents, compiled browser-QA tooling, sprint process, ship-velocity everything. Almost nothing teaches; everything executes.

They share **zero** roles. Both are excellent — *for their owners*. That is the entire lesson: **quality is fit, not form.** If stack-builder generates something for a designer that resembles either E-Stack or gstack, the run has failed. (gstack also teaches by negative example: installed unchanged by anyone else, it fails most checks below — that coupling problem is why stack-builder exists.)

## The six checks

**1. Recruitment ≥ creation.**
Count the roster. Existing assets recruited into the stack should be ≥ newly generated skills wherever the user has real assets (E-Stack: 7 recruited vs 4 new). An all-new roster means Phase 2 (inventory) failed — or you're building gstack-for-a-stranger: 23 imported roles, zero of your own, which is the original sin this method was built against.

**2. Every role maps to a confirmed loop stage.**
Trace each skill to a stage of the loop the user explicitly confirmed ("yes, that's my week"). A role that maps to no confirmed stage is design theater, however impressive it sounds.

**3. The personalization test.**
Each generated SKILL.md must contain the user's actual project names, constraints, stack, and skill level — and would visibly misfire if handed to a stranger. E-Stack's build skill assumes a coding newbie who wants to learn; gstack's assumes a senior engineer who doesn't. Both are correct *because* they'd be wrong for anyone else.

**4. Portfolio balance.**
Mirror × compensate × amplify, represented as applicable. All-Mirror = vanity; all-Operator = a disability-patch kit; any role whose main job is correcting this AI platform's own bad habits = a settings file wearing a job title (that content belongs in the house-rules block).

**5. Executable boundaries and handoffs.**
Every role: ≥3 concrete "must NOT"s, a stated autonomy level, and a handoff contract naming the actual artifacts passed downstream. A boundary the model can't act on doesn't exist; a handoff without a contract drops information.

**6. No theatre.**
Outcome-shaped metrics only — never lines of code, word counts, or number of skills (gstack's "600k lines in 60 days" is the cautionary tale). Pure auditable prompts, no hidden payloads. And honesty: structural validation stated as structural, never sold as behavioral.

## How to score

Pass/fail each check on the *design* (Phase 5 output), before any file is generated. Any fail → revise the design first. Never ship-then-patch: a stack that ships beats a stack that impresses, but a stack that fails the bar hasn't shipped — it has leaked.

## How NOT to use this document

Never show the benchmarks to a user as a menu. Never nudge a user toward E-Stack's or gstack's roles. Never treat resemblance to a benchmark as a quality signal — here, resemblance is the failure mode.
