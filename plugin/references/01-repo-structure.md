---
description: Repository structure for agents — index, STOP block, rules, docs
axis: structure
---

# Axis 1 — Repository structure

> "Give Codex a map, not a 1,000-page instruction manual."
> — Lopopolo, "Harness engineering" (OpenAI, 2026-02-11)
>
> Context is a scarce resource. Too much guidance becomes no guidance.

## The index

A short file (**≤ 120 lines**) that **routes**, it does not teach. It holds:

- **Purpose** of the project, in one or two sentences
- **Stack** — and the instruction to restate it before proposing a dependency
- **Rules Index** — a table linking each area of the code to its rule file
- **Source of truth** — where each kind of fact lives (axis 3)
- **Commands** — dev, lint, types, test, quality gate
- **What NOT to Do** — explicit anti-patterns
- **Traps** — non-obvious constraints (axis 4)

Durable rules **do not live here**. They live in `docs/rules/*.md`. The index only
points.

## Which file is the index?

The one belonging to the agent that arrives first in the project. Born in Codex,
it is `AGENTS.md`; born in Claude Code, it is `CLAUDE.md`. There is no universal
answer, and forcing a neutral file into a project that only ever uses one agent
creates a file nobody reads.

## The STOP block

The hardest problem is not the agent that breaks a rule — it is the agent that
**never knew the rule existed**. An agent can answer without making a single tool
call, and then "read before acting" is a dead letter.

The fix is a reading obligation at the top of the index, with its cost declared:

```markdown
> ## STOP — read this before writing anything
>
> **Do not produce any answer to the user before reading the files in steps 1
> and 3.** No greeting, no question, no plan. Reading comes first, and it costs a
> turn. Your first message must state which files you loaded.
>
> "Read before your first tool call" is not enough — you can answer with **zero
> tool calls**, and the instruction dies. That is how an agent once shipped a fix
> in this repo with **no tests, committed straight to `main`**: it followed every
> rule it had loaded; it just never loaded any.
```

What makes this work: (a) it demands an **observable artifact** — declaring what
was read; (b) it closes the zero-tool-call hole; (c) it tells the **real story** of
the failure. A rule with no narrated consequence gets ignored.

## One source of truth; the others **point**

A modern repository accumulates a config file per tool: `CLAUDE.md`, `AGENTS.md`,
`.cursor/rules`, `.github/copilot-instructions.md`, `.codex/`, `opencode.json`,
`.windsurfrules`. Each tool looks for **its own**.

The common mistake is writing the rules inside **each** of them. Then you have N
copies of the same truth, and they diverge in the worst possible place: the
instructions that govern everything else. That is "one fact, one place" (axis 3)
broken at the foundation.

**The rule: one file is the source. Every other one becomes a thin pointer** — 3
to 6 lines naming the source, never a copy.

A pointer is short and deliberately dumb:

```markdown
> The rules for this repository live in `CLAUDE.md` and `docs/rules/*.md`.
> Read `CLAUDE.md` before answering anything. This file repeats no rule —
> it only points.
```

A pointer never needs updating, which is why no synchronizing hook is required:
the rule changes at the source, and the pointer stays identical forever.

And when the source uses one harness's magic, the pointer disarms the trap for the
others:

> `@path` in `CLAUDE.md` means "auto-loaded by Claude Code". It injects those
> files into context before the model runs. **You are not Claude Code** — to you,
> `@docs/rules/RULES_AUTH.md` is an ordinary path. Open it yourself.

Complete it with the **safety nets table** (axis 8).

## The shape

```
repo/
├── CLAUDE.md or AGENTS.md   ← SOURCE: purpose, Rules Index, What NOT to Do,
│                              and the safety nets table
├── .cursor/rules            ← pointer, once Cursor is actually used
├── docs/
│   ├── rules/               ← durable rules, one per area — truth lives here
│   ├── adr/                 ← why we decided X (immutable — axis 3)
│   └── plans/               ← active and finished plans (axis 6)
└── scripts/
    └── hooks/               ← in the runtime the project already guarantees
```

**Rules live in `docs/rules/`, not inside a harness directory.** A project born in
Codex cannot keep its rules inside an Anthropic folder — and the moment a second
agent shows up, a vendor path becomes a lie about who owns the content.

## The rules (`docs/rules/*.md`)

One rule per area. Each file opens with frontmatter declaring its scope:

```markdown
---
description: Layering rules, bounded contexts, inter-module communication
applies_to: src/**/*.py
---
```

`applies_to` is what lets an agent (or a hook) know **which rule to load for which
diff**. Without it, the index is guesswork.

Names that pay off in practice: `RULES_LAYERS`, `RULES_ENTITIES`,
`RULES_REPOSITORIES`, `RULES_TYPING`, `RULES_TESTING`, `RULES_BRANCHES`,
`RULES_DOCS`, `RULES_ISSUES`, `RULES_DEPLOY`.

## The docs (`docs/`)

Predictable subdirectories, because the agent has to **guess where to look**:

```
docs/
├── adr/             ← why we decided X (immutable — axis 3)
├── design-docs/     ← core beliefs, design principles
├── plans/           ← active and completed plans (axis 6)
├── product-specs/   ← product specifications
└── references/      ← external context in LLM-friendly form
```

Adopt the ones you will **actually use**. An empty directory is noise; the agent
reads the name, expects content and finds nothing.

## ARCHITECTURE.md — conditional, not mandatory

The article recommends it, but many mature repositories live well without one —
they describe the architecture in the index plus `RULES_LAYERS.md`, and that is
enough.

**Create it only if** the domain map does not fit in ~15 lines of the index. If it
fits, a separate `ARCHITECTURE.md` only duplicates `RULES_LAYERS.md` — and then
you have two files that will disagree in six months. That is debt, not
documentation.

## Why

Agents work better with **progressive disclosure**: they start from a small,
stable map and learn where to find the rest. A giant index is not "more
information" — it is less, because it competes with the code for context.
