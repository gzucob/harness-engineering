# harness-engineering

Measures a repository's development environment and teaches an AI agent to build
what is missing — using only what the project already has.

It ships **recipes, not finished tools**. A hook with a hardcoded list of
forbidden files is a guess about a project nobody has seen; a recipe inventories
the project first and builds against what is actually there.

## How to use it (for now)

There is no packaged installer yet — no `.claude-plugin/plugin.json`, that is
still unbuilt work (see Status). The simplest way to use it today:

1. Give your AI agent this repo's URL: `https://github.com/gzucob/harness-engineering`
2. Tell it to use the **`harness-engineering`** skill first — it is the front
   door: it detects whether your project is pre-code or already has content,
   and routes to the right path from there.

## What it does

| Skill | What it does | What it writes |
|---|---|---|
| `harness-engineering` | The front door — detects project state and routes to the skill below that fits | Nothing directly — it dispatches |
| `harness-doctor` | Scores the environment across 8 axes | `harness-engineering/doctor-report.md` |
| `harness-advise` | Turns failing checks into written proposals | `harness-engineering/proposals/*.md` — **nothing else** |
| `harness-cookme` | Pre-code project → short intent interview → docs + a build plan | `harness-engineering/proposed-docs/` (or the real `docs/`, only with authorization asked fresh every run) + `action-plan.md` + a real proposal per confirmed principle in `harness-engineering/proposals/` — and, under a second, separate authorization, can dispatch `harness-adopt` to build a chosen subset for real |
| `harness-adopt` | Builds one `accepted` proposal for real: applies its recipe, verifies the done criterion, one commit | Whatever that proposal's `touches:` declared — the only skill (besides `harness-cookme`'s own authorized paths) allowed to write outside `harness-engineering/` |
| `harness-contribution` | The plugin misbehaved on a real project → opens an issue against this repo | Nothing in your project — a GitHub issue here |

**On an existing project, nothing is changed** unless `harness-cookme`'s
authorization gate is explicitly cleared. Every other skill writes only inside
`harness-engineering/`, and proves it with `git status` when it finishes. That is
what makes it safe to point at client work.

Each proposal carries its evidence (`file:line`), the commit it was generated
against, and a status. Reject one with a reason and it is never proposed again;
fix the underlying problem and it closes itself on the next run.

## Status

Early. Per `docs/plans/001-plano-de-implementacao.md`: Phases 0–2 are closed —
`doctor` and `advise` work end to end. Phase 3 (safe to run twice) has its
schema and skill written but has not yet passed its exit criterion (three runs
against a real external repository). Phase 4 (`adopt`) is designed and
validated once, against a real external fixture — one accepted proposal built
and committed for real, done criterion checked, nothing written outside what
it declared. It needs a second fixture on a very different stack to close for
good. Phase 5 (the recipe library) changed shape: instead of a fixed list of
named recipes, every check without one now resolves through `bespoke-fix`, a
generic recipe that researches the right technique for the project in front of
it instead of following a guess written in advance. A named recipe is only
written once the same concrete fix has worked, for real, on 2+ different real
projects — evidence first, never speculatively. 5 recipes are written this
way so far, 2 of them proven against a real fixture. Phase 6 has a partial
answer already — `harness-cookme` — built out of order when the entry points
were merged into one front door. It now also writes a real proposal per
confirmed principle and, under its own explicit per-run authorization, can
dispatch `harness-adopt` to build a chosen subset for real — none of that has
run against a real pre-code project yet.

The checks have been run against exactly one repository — this one. Expect false
positives. Reporting them is the point: see `harness-contribution`.

## What's coming

Also from `docs/plans/001-plano-de-implementacao.md`, roughly in order:

- **Validate Phase 3 for real** — three runs against an external repository,
  confirming no duplicate proposals, no resurrected rejections, and that a
  hand-fixed problem closes itself.
- **Close `adopt`** (Phase 4) — prove it against a second, very different
  fixture (Java, or a messy legacy repo). Its `scope: package` path (checks
  that measure per package in a monorepo) has never been exercised yet.
- **Prove `bespoke-fix` for real** (Phase 5) — run it against a real check
  with no dedicated recipe on 2+ different fixtures, and watch the first
  promotion to a named recipe actually happen.
- **Run `harness-cookme`'s loop end to end** (Phase 6) — it can already write
  real proposals and dispatch `adopt` under authorization; nobody has run
  that against a real pre-code project yet.
- **Sustained operation** (Phase 7) — version migration, clean uninstall,
  anti-entropy fed by `doctor`, permissions, token budget.

## Layout

```
plugin/            the product — agnostic to AI agent
  schemas/         the four formats: check, proposal, recipe, harness.yaml
  checks/          the check registry — data, not code
  recipes/         how to build a tool, per obligation
  skills/          the runnable workflows
  agents/          the subagents: scanner (read), herald (top-file), orchestrator (sequencer)
  references/      the eight axes, loaded on demand
```

## Credits

Distils OpenAI's "Harness engineering" (Ryan Lopopolo, 2026-02-11) together with
the author's daily practice, and states which is which when it recommends.
