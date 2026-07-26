---
name: harness-doctor
description: >
  Score a repository's development environment against the harness-engineering
  check registry and write a generated report. Use when asked how good a repo is
  for AI-assisted work, to measure before and after changes, or as the first step
  of harness-advise. Read-only except for harness-engineering/doctor-report.md.
---

# harness-doctor

Measures. Does not advise, does not fix. Advice is `harness-advise`; both read the
same registry so they cannot disagree.

## Write boundary

This skill may write **exactly one file**: `harness-engineering/doctor-report.md`
(and `harness-engineering/harness.yaml` on first run, with the user's confirmation,
for the topology it discovers). Nothing else. Anything outside
`harness-engineering/` is a defect — see `harness-contribution`. The
`model_preference` key in `harness.yaml` is not yours — the `harness-engineering`
skill owns it; you never read or write it.

## Step 1 — Resolve config

Read `harness-engineering/harness.yaml`. If it does not exist, or has no `packages`
yet, this is the first run for topology:

- **The source of truth is the file of the agent you are.** You are running inside
  an agent and already know which one — do not probe the environment. Claude Code →
  `CLAUDE.md`. If that file does not exist yet, the `sot-exists` check fails, which
  is the correct outcome, not an error.
- If a config file for a *different* agent already exists, that project arrived
  before you. It is the source; you are the second agent.
- **Resolve `{{sot}}` and `{{rules}}` from the layout, not from a fixed path.**
  `{{rules}}` is the rule-file glob the index routes to — `<agent-dir>/rules/*.md`
  when the sot lives under an agent directory (`.claude/CLAUDE.md` →
  `.claude/rules/*.md`), otherwise `docs/rules/*.md`. Bind it to whichever
  directory actually holds `.md` files. A check that assumed `docs/rules/` is
  blind on a stock Claude Code project, and vice versa.
- **Resolve `{{other_agent_files}}` from the same candidate set, minus `{{sot}}`.**
  Check the known agent-index locations (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`,
  `.cursorrules`, `.windsurfrules`, `.claude/CLAUDE.md`, `.codex/AGENTS.md`,
  `.gemini/GEMINI.md`) for which ones exist, and bind the variable to whichever
  of those is **not** `{{sot}}`. This is what lets a divergence check measure
  the pointers without also measuring the source.
- **Resolve `{{adr}}` from `docs/adr/*.md`**, if that directory exists and holds
  any file — empty (a real `0`, not `unknown`) if the project keeps no ADR log
  at all.
- **Topology: packages are `n`, not 1.** Do not assume a single package, and do
  not walk the tree matching a hardcoded list of manifests — that is the allowlist
  anti-pattern this plugin exists to kill, and it drops a legacy
  or uncommon stack into a silent single-package fallback. Instead:
  - Build a **best guess** from cheap, generic signals — a top-level directory
    that looks like its own unit (any manifest, a lockfile, its own `src/` tree).
    A Python backend at `.` with a JS/TS app in `frontend/` is **two** packages.
  - Give each package a **scalar** `stack` (one package, one toolchain). If the
    signals cannot classify one, ask about that one package — never invent a
    compound value like `python + nextjs`.
- **Show the file and confirm before writing it, then persist it.** Make the
  topology guess *the* thing the confirmation asks about: "I found these units —
  confirm or correct." One question, once. It is the plugin's only persistent
  state; later runs read topology from it — no re-scan, no re-ask. A top-level
  directory no declared package covers is a **delta**: ask about that one unit and
  cache the answer, rather than silently misclassifying it.

## Step 2 — Run the registry

**Read once, then measure.** Build a single snapshot of the repository — the file
tree, plus the contents of the files the checks reference — and evaluate every
detector against that snapshot. `n` checks must not mean `n` disk scans, and a run
is only deterministic if every check sees the same repository state. You build this
snapshot yourself — `doctor` is self-contained and never depends on another agent's
read to score.

Load every `checks/*.yaml`. For each entry, execute `detect` by its `type`
(`schemas/check.md`) using whatever tool you have — Read, Glob, Grep. Do not
improvise a different measurement than the one declared: the threshold and the
detector are the contract, and a score is only comparable because they are fixed.

- A **repo-scoped** check (the default) runs once.
- A **`scope: package`** check runs **once per declared package**, with its
  detector rooted at that package's `path` and `{{package}}` bound to it. Record
  a result per package.

Record `pass`, `fail`, or `unknown`.

**`unknown` is never `fail`.** Unreadable file, missing runtime, ambiguous layout
— all `unknown`. A false accusation costs more trust than a miss.

**Zero matches is not a pass.** A glob-quality detector (`frontmatter_has`) that
matches no files measured nothing, so it returns `unknown` — a check may not pass
by measuring nothing. `glob_count` is the exception: zero is a real count decided
by its explicit threshold (`schemas/check.md`, *Zero matches*).

## Step 3 — Score, two tiers

Per axis: `passed / (passed + failed)`, as a percentage. `unknown` is excluded
from the denominator and reported separately — a repository is never punished for
being unmeasurable.

**Package-scoped checks score per package.** Each declared package gets its own
score over the `scope: package` checks; the axis score folds those in alongside
its repo-scoped checks. Without this, one healthy unit and one rotten unit average
into a number that hides both — the whole reason topology is `n`.

Overall score is the mean of the axes that have at least one measurable check.

## Step 4 — Report

Write `harness-engineering/doctor-report.md`. It is **generated**: never
hand-edited, and it opens saying so.

**Write it in the language of this conversation.** The template
is English because the plugin ships in English; the report belongs to the user's
repository. Check ids and axis names are identifiers and stay as they are.

```markdown
# Harness report
generated by harness-engineering 0.1.0 at commit a3f9c21 — do not edit by hand

**Score: 41/100**  (previous: 38)

| Axis | Score | Notes |
|---|---|---|
| structure | 50 | index is 210 lines (limit 120) |
| truth | 0 | no docs/adr/ |
| feedback | 66 | quality gate present; core.hooksPath unset |
| invariants | 25 | per package below |

## Packages
| Package | Stack | invariants | Notes |
|---|---|---|---|
| . | python | 50 | boundary test present; no coverage gate |
| frontend | node | 0 | no boundary test |

## Failing
- [HIGH] boundary-test-exists (frontend) — nothing fails the build on a cross-context import
- [MEDIUM] sot-size — CLAUDE.md is 210 lines

## Unknown (1)
- coverage-gate-reachable (.) — no test config found to read
```

Omit the Packages table when there is a single package at `.` — it says nothing
the axis row does not. Print it the moment there are two, and tag each per-package
finding with its package so a failure points at the unit that owns it.

Always print the plugin version: a score only means something against the registry
that produced it.

## Step 5 — Report honestly

Print the score and the failures. **Do not offer to fix anything** — that is
`harness-advise`, and the separation is what keeps a measuring tool trustworthy.

End by confirming the boundary held:

```bash
git status --short
```

Only `harness-engineering/` may appear. If anything else does, stop and say so —
that is a HIGH defect against the plugin.
