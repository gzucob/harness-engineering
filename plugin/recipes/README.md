# Recipe registry

A recipe teaches a tool to be built against the project in front of you, instead
of shipping a guess. Format: `schemas/recipe.md`.

## Status

Recipes are **Phase 5** of the plan. Phases 1–3 ship `doctor` and `advise`, which
identify problems and cite the recipe that would fix them.

**The registry is no longer "write these 19 in order."** A fixed list can never
cover every real project's stack and situation — writing recipes speculatively,
ahead of any fixture, is exactly the risk this phase warned about from the start.
Instead: every check without a dedicated recipe resolves through
[`bespoke-fix`](bespoke-fix.md), the one generic recipe every check can fall back
to. It researches the right technique for *this* project instead of following a
pattern proven elsewhere, and its done criterion is always the triggering check's
own detector, re-run. `harness-advise` and `harness-adopt` both resolve the
fallback the same way (`schemas/recipe.md`, "The generic fallback").

A check earns a **dedicated, named** recipe only once `bespoke-fix` has resolved
it — with the same concrete technique — on **2 or more different real fixture
projects**. That's the promotion rule; see "Before writing the next one" below.
`harness-contribution`'s `recipe-ready-to-promote` category is the channel a
second real occurrence gets reported through.

| Recipe | Answers check | Status |
|---|---|---|
| [`bespoke-fix`](bespoke-fix.md) | any check with no dedicated recipe below | written — the generic fallback, permanently generic by design, never "validated" in the fixture sense because it has no fixed technique to validate |
| `lean-index` | `sot-exists`, `sot-size` | written, **no fixture yet** — predates the promotion rule below, grandfathered |
| `quality-gate` | `quality-gate-exists`, `ci-exists` | written, **no fixture yet** — predates the promotion rule, grandfathered; both checks already pass on the fixture used for the others (`docauto`), so there was nothing there to adopt |
| `git-hook-tier` | `git-hooks-versioned` | written, **validated** against `docauto` (real, external monorepo) — done criterion passed for real |
| `precommit-guard` | `secrets-not-committable` | written, **no fixture yet** — predates the promotion rule, grandfathered; the check already passes on `docauto`, so there was nothing there to adopt |
| `commit-convention` | `commit-convention-documented` | written, **validated** against `docauto` (real, external monorepo) — done criterion passed for real |

The five rows above were written before this session's pivot to
evidence-based promotion — they are not undone, but the discipline below is
what governs everything from here on.

## Names below are aspirational, not a to-do list

Every other check currently listed under `plugin/checks/*.yaml` still names a
recipe (`recipe: boundary-test`, `recipe: rules-index`, ...) — that name is where
a dedicated recipe *would* live once promoted, not a promise that it's next in
line to be written. Until promotion, all of them resolve through `bespoke-fix`:

`rules-index` · `config-pointers` · `adr-bootstrap` · `retire-state-file` ·
`boundary-test` · `traps-section` · `coverage-ratchet` · `core-beliefs` ·
`bring-knowledge-inside` · `exec-plan-template` · `golden-principles` ·
`anti-entropy-task` · `safety-nets-table` · `permission-allowlist`

**`boundary-test` specifically** was the planned next write for this phase
(Objetivo item 3, "fitness function — tabela por stack, Java primeiro",
`docs/plans/001-plano-de-implementacao.md`) before this pivot. It stays
unwritten deliberately: a per-stack table guessed today is exactly the kind of
unproven hypothesis the promotion rule exists to prevent. It graduates once
`bespoke-fix` has actually built a boundary tool for the same check on 2
different real stacks.

## Before writing the next one

Do not write a dedicated recipe from a hunch that a check is "common enough."
Write one only when:

1. `bespoke-fix` has resolved the same check, for real, on a real fixture
   project — done criterion passed, not just attempted.
2. It happens again, on a **different** real fixture project, with **the same
   concrete technique** (not just the same check — the actual fix has to
   recur, not merely the problem).
3. Only then, write `plugin/recipes/<name>.md`, citing both fixtures
   (`docs/rules/RULES_FIXTURE_TESTING.md`), and update this table.

Recipes are executed by a model against a real repository, so the only honest
test is a fixture repository plus the done criterion — that was already true
before this pivot. What changed is *when* a recipe gets written at all: after
evidence, never before it.
