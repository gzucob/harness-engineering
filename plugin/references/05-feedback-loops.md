---
description: Feedback loops — single quality gate, pre-commit guard, battery selection, CI
axis: feedback
---

# Axis 5 — Feedback loops

The loop you want: **agent writes → validates locally → fixes → CI confirms →
merge.** If validation depends on CI, the loop carries minutes of latency and the
agent is blind in between.

> "Fixing is cheap. Waiting is expensive."

## The quality gate as a single command

**One** command that runs exactly what CI runs. If it passes locally, it passes in
CI — that equivalence is the product. The agent runs it before every commit.

```bash
make all          # lint → format-check → types → test-cov
task all          # same thing via a task runner
npm run quality   # frontend
mvn verify        # java
```

**Order matters** — fail fast, cheapest to most expensive:

```
lint (seconds) → format-check → typecheck (tens of seconds) → test (minutes)
```

Let the entry point delegate to the project's real task runner, so the local
command and CI can never diverge. A `make` that runs different commands than CI is
worse than no `make`: it lies with confidence.

## The pre-commit guard

Blocks commits of forbidden files (secrets, local config, ephemeral artifacts).

**Two tiers, and the distinction matters:**

| Tier | Where | Fires for |
|---|---|---|
| **Guarantee** | git, via `core.hooksPath` on a versioned directory | Every agent, every human, every clone |
| **Fast feedback** | the harness's own hook mechanism | Only that harness |

Git is the one trigger every agent shares. A hook registered in one harness does
not fire while the work is happening in another — so anything that must *always*
hold belongs at the git tier, and the harness hook is comfort on top, calling the
same script.

`.git/hooks/` is not versioned and would protect exactly one machine. Point
`core.hooksPath` at a directory that ships with the clone:

```bash
git config core.hooksPath scripts/git-hooks
```

## Choosing the runtime — never install one

The real invariant is not "use JavaScript". It is **"do not assume a POSIX
shell"**: Windows has no bash without Git Bash or WSL, and a `.sh` with
`#!/usr/bin/env bash` simply will not run on a clean Windows machine.

Use the runtime the project **already guarantees**:

| Project | Hook runtime |
|---|---|
| Java | `java Hook.java` — single-file source execution, no compile step |
| Node / TS | `node hook.mjs` — no build step, runs on any Node |
| Python | `python hook.py` |

Adding a runtime the project does not have — Node in a Java shop, for instance —
is a dependency imposed for the tool's convenience. Check first; if nothing fits,
ask.

Golden rule: **do not reimplement the list in each harness — call the script.** A
duplicated list diverges, and the stale copy is the one that lets the secret
through.

## Battery selection

Not every change needs the full battery. Running everything always is expensive,
and the agent learns to skip. Guide it to run the minimum, scaling with risk:

| Kind of change | Run first |
|---|---|
| Pure domain logic | The module's unit tests |
| API or repository | Unit + integration for the module |
| Frontend component | The single component's tests |
| Multi-module change | Full battery |
| Schema / migration | Integration + end-to-end |

Document it in `RULES_TESTING.md`. The full quality gate stays mandatory **before
commit** — this table is for the iteration loop, not an escape from the gate.

## Coverage gates that survive contact

A project-wide 90% gate on a codebase sitting at 30% is unreachable, and an
unreachable gate does not get ignored — it gets **switched off**, taking the
credibility of every other gate with it.

- **Gate the diff:** changed lines must be covered. A project at 30% can satisfy
  that on its very first PR; a project at 95% satisfies it too. Same rule, any
  starting point.
- **Ratchet the total:** it may not fall. It climbs on its own as covered code
  lands, with no task force.
- **Remember what coverage measures:** lines executed, not behaviour verified. A
  test that runs everything and asserts nothing scores 100%.

## CI

- **< 5 minutes** for a small change. Slow CI breaks the loop and the agent starts
  assuming it passed.
- CI is the **guarantee**, not the workspace. Everything it runs, the agent must
  be able to run locally.
- **Draft PR on the first push**: CI then runs on every commit, not just at the
  end. An error found at commit 2 costs a tenth of the same error at commit 20.
- **Secrets**: a scanner in CI.
- **Docs**: a check that breaks the build when documentation references a file
  that no longer exists. It is what stops the index from becoming fiction.
- **Parallel jobs per area** — each fails on its own and the agent knows where to
  look.
