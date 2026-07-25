---
description: The one sanctioned way to run the plugin against this repo — a disposable branch, a disposable sandbox, nothing survives except approved issues
applies_to: "**/*"
---

# Testing the plugin against this repo

One controlled exception to `docs/rules/RULES_BOUNDARY.md`'s "never run the
plugin on this repo": a disposable branch, installing the plugin for real,
writing into a sandbox that is never committed. Nothing survives a test run
except the issues you explicitly approved.

## The one test

Before running anything: is this on a branch that will be deleted, writing
into a folder that will never be committed? If either answer is no, stop —
you are back to the exact mistake `RULES_BOUNDARY.md` exists to prevent.

## Setup, per test run

1. **Branch.** `git checkout -b test/<short-description>` off `main`.
   Nothing from this branch ever merges back.
2. **Install for real.** Copy `plugin/skills/*` and `plugin/agents/*` into
   wherever the running agent auto-loads them (`.claude/skills/`,
   `.claude/agents/` for Claude Code). This is the one place in the repo
   where shipped content is allowed to load — the branch that holds it is
   never going to reach `main`.
3. **`test/` at the repo root.** Already gitignored permanently (see
   `.gitignore`), so nothing under it is ever staged or committed, on this
   branch or any other. The branch gives you a disposable place to install
   the plugin; `test/` gives the plugin a disposable place to write.

## Running it

Invoke the skill under test (`harness-engineering`, or `harness-doctor` /
`harness-advise` directly) exactly as a real user would — same interview,
same detection, same behavior — with one explicit instruction added at
dispatch: **the sandbox root for this run is `test/harness-engineering/`,
not `harness-engineering/`.** Every skill already writes relative to a
sandbox root it calls `harness-engineering/`; this is the operator
overriding where that root points for one run, not a change to any skill
file — nothing in `plugin/` gets edited to make a test happen.

## Collecting results

Read what landed in `test/harness-engineering/` — `doctor-report.md`,
`proposals/*.md`, `action-plan.md`, whatever the run produced. This is the
evidence, same shape it would be on a real project.

## Turning evidence into issues

Use `harness-contribution`, pointed at `test/harness-engineering/` instead
of its default `harness-engineering/` path. It already classifies, scores
severity, and checks for duplicates — nothing about the testing context
changes that contract.

**Every issue it drafts is shown to the user and waits for explicit
approval before `gh issue create` runs.** No exception, no batch-approve —
a single test run can surface several findings at once, and each is judged
on its own.

## Teardown

Once the issues you want are filed:

```bash
git checkout main
rm -rf test/
git branch -D test/<short-description>
git status --short   # must be clean
```

Nothing survives except the approved issues. If `git status` shows anything
else, teardown is not finished — do not consider the test run closed.

## What this is not

This is not the external-fixture-repository verification
`docs/rules/RULES_BOUNDARY.md` already points to for validating a recipe's
done criterion against an unfamiliar stack (Java, Node, a legacy mess —
`docs/plans/001-plano-de-implementacao.md`, Fase 5). Testing here dogfoods
the pipeline against a repo everyone already knows by heart, which is
exactly what makes a wrong score or a bad proposal easy to catch. The two
are complementary; neither replaces the other.
