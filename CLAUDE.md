# harness-engineering — the plugin

> ## STOP — read this before writing anything
>
> **Do not produce any answer to the user before reading the files under "Start
> here".** No greeting, no question, no plan. Reading comes first and costs a
> turn. Your first message must state which files you loaded.
>
> "Read before your first tool call" is not enough — you can answer with **zero
> tool calls**, and the instruction dies.

## Purpose

A plugin that **measures** a repository's development environment and **teaches
the agent to build** what is missing, using only what the project already has.

It ships recipes, not finished tools. A finished tool is a guess about a project
nobody has seen.

## Language

This section is about **this repository**, not about what the plugin produces in
someone else's project.

**English** for everything that ships: `plugin/` (`schemas/`, `checks/`,
`recipes/`, `skills/`, `references/`), plus this repo's own `docs/rules/`.

**The author's language** for this repo's own working documents — `docs/plans/`.
They are the production line, not the product.

## State

One front door (`harness-engineering`) routes to `cookme` (pre-code) or the
autonomous `doctor`+`advise` pipeline. Proposals under `harness-engineering/`
— never a change to the project — except `cookme`'s
real-write path, gated by explicit authorization (`docs/plans/001`, Fase 6),
and `adopt`, which turns one already-`accepted` proposal into exactly the
change it declared (`docs/plans/001`, Fase 4).

## Start here

1. `plugin/schemas/` — the four formats everything else is built on
2. `docs/plans/001-plano-de-implementacao.md` — the phases and where we are
3. `plugin/skills/harness-engineering/SKILL.md` + `plugin/references/` — the
   plugin's own content (the 8 axes)

## Layout

| Path | What lives there |
|---|---|
| `plugin/` | **The product** — agnostic to AI agent, ships to users |
| `plugin/schemas/` | The formats: check, proposal, recipe, harness.yaml |
| `plugin/checks/` | The check registry — **data, not code** |
| `plugin/recipes/` | How to build a tool, per obligation |
| `plugin/skills/` | The 6 runnable workflows (see Skills table) |
| `plugin/agents/` | The subagents: scanner (read), herald (top-file — proposed by default, real when `cookme` authorizes), orchestrator (sequencer) |
| `plugin/references/` | The 8 axes — loaded on demand by `harness-engineering` |
| `docs/rules/` | Durable rules for working in *this* repo |

## Rules Index

| Area | File |
|---|---|
| Docs conventions — rules vs. plans | `docs/rules/RULES_DOCS.md` |
| Product vs workshop; never run the plugin on this repo | `docs/rules/RULES_BOUNDARY.md` |
| The one sanctioned way to test the plugin for real | `docs/rules/RULES_TESTING.md` |
| Validating a recipe/`adopt` against a real external fixture | `docs/rules/RULES_FIXTURE_TESTING.md` |

## Skills

| Skill | When |
|---|---|
| `harness-engineering` | The front door — routes to the right path end-to-end |
| `harness-doctor` | Score a repository's environment |
| `harness-advise` | Failing checks + proposed docs → proposals under `harness-engineering/` |
| `harness-cookme` | Pre-code project → propose (or, if authorized, write for real) docs + a build plan from a short intent interview |
| `harness-adopt` | An `accepted` proposal → build exactly what it declared, for real, one commit |
| `harness-contribution` | The plugin misbehaved on a real project → open an issue here |

## Source of truth

| Kind of fact | Where it lives |
|---|---|
| *How we work here* | `docs/rules/*.md` |
| *What ships to users* | `plugin/` — agnostic to AI agent |
| *What comes next* | `docs/plans/001-plano-de-implementacao.md` |

There is no scratch directory. Open thinking lives in the conversation until it
graduates into one of the rows above — or it dies there, which is also fine.

## Commands

No build, no tests, no quality gate — nothing is compiled here. The plugin is
markdown and YAML run by an agent; when that changes, update this table first.

## What NOT to do

- **Do not run the plugin on this repo** outside the one sanctioned test flow
  (`docs/rules/RULES_TESTING.md`). Shipped content is inert here otherwise —
  never place it where the agent auto-loads it (`docs/rules/RULES_BOUNDARY.md`).
- **Do not ship a finished tool.** Writing a hook with a hardcoded list of
  forbidden files means you stopped following the recipe model. Write the recipe.
- **`plugin/` cites nothing outside itself.** This repo's own `docs/plans/`,
  `docs/rules/` are internal — never shipped, never cited.
- **Do not put logic in the doctor skill.** Checks are data in `checks/`. A skill that decides *what* to measure has broken that model.
- **Do not let `doctor` and `advise` drift apart.** They read the same registry.
- **Do not let this file pass 120 lines.** Past that it is an encyclopedia —
  durable rules live in `docs/rules/`.

## Traps

- **Checks reference recipes that do not exist yet.** That is expected, not a bug:
  recipes are Phase 5. `plugin/recipes/README.md` tracks which are written.
  `advise` says so plainly in the proposal instead of inventing a fix inline.
- **The plugin ships in English but generates in the user's language.** The naive
  reading of an English template is to copy its language along with its shape —
  identifiers stay English, prose does not.
- **`lean-index` has never been run against a real project.** It is a hypothesis
  until a fixture proves otherwise, and it says so at the top.
