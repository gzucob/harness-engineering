# Recipe registry

A recipe teaches a tool to be built against the project in front of you, instead
of shipping a guess. Format: `schemas/recipe.md`.

## Status

Recipes are **Phase 5** of the plan. Phases 1–3 ship `doctor` and `advise`, which
identify problems and cite the recipe that would fix them. Where the recipe does
not exist yet, `advise` says so in the proposal rather than pretending.

| Recipe | Answers check | Status |
|---|---|---|
| `lean-index` | `sot-exists`, `sot-size` | written, **no fixture yet** |
| `rules-index` | `rules-have-scope` | pending |
| `config-pointers` | `no-duplicated-config` | pending |
| `adr-bootstrap` | `adr-directory-exists`, `adr-numbering` | pending |
| `retire-state-file` | `no-handwritten-state` | pending |
| `quality-gate` | `quality-gate-exists`, `ci-exists` | written, **no fixture yet** — both checks already pass on the fixture used for the others below (`docauto`), so there is nothing there to adopt |
| `git-hook-tier` | `git-hooks-versioned` | written, **validated** against `docauto` (real, external monorepo) — done criterion passed for real |
| `precommit-guard` | `secrets-not-committable` | written, **no fixture yet** — the check already passes on `docauto`, so there is nothing there to adopt |
| `boundary-test` | `boundary-test-exists` | pending |
| `traps-section` | `traps-documented` | pending |
| `coverage-ratchet` | `coverage-gate-reachable` | pending |
| `core-beliefs` | `core-beliefs-exists` | pending |
| `bring-knowledge-inside` | `no-external-knowledge-links` | pending |
| `exec-plan-template` | `plans-directory-exists`, `plans-have-progress-log` | pending |
| `golden-principles` | `golden-principles-documented` | pending |
| `anti-entropy-task` | `cleanup-task-scheduled` | pending |
| `safety-nets-table` | `safety-nets-documented` | pending |
| `permission-allowlist` | `harness-permission-allowlist` | pending |
| `commit-convention` | `commit-convention-documented` | written, **validated** against `docauto` (real, external monorepo) — done criterion passed for real |

## Before writing the pending ones

The plan's biggest risk is writing recipes before there are fixtures to run them
against. A recipe is executed by a model against a real repository — the only
honest test is running it and checking the done criterion.

Write one, run it against a real project, fix what broke, then write the next. Six
untested recipes are six hypotheses, and they fail in the same way for the same
unnoticed reason.
