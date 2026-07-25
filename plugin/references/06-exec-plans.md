---
description: Exec plans — the plan as a versioned artifact, with a progress log and decisions
axis: plans
---

# Axis 6 — Exec plans

In OpenAI's article, plans are *first-class artifacts*: versioned in the
repository, with a progress log and a record of decisions, so the agent can resume
**with no external context**.

This is the axis that pays off most for someone working alone and delegating large
tasks to an agent — and the one most often skipped.

## The problem it solves

The agent takes on a four-hour task. Halfway through, context overflows, the
session drops, or you close the terminal. Everything it decided — why it discarded
approach A, what it already validated, what is left — **lived only in the
conversation**. Starting over costs as much as the first attempt.

An exec plan is the **construction site**: whoever arrives tomorrow sees where the
work stopped, what has already been poured, and why the blueprint changed —
without talking to whoever was there yesterday.

## The artifact

A file in `docs/plans/NNN-title.md`, **committed with the code**:

```markdown
# Plan 004 — Migrate session auth to JWT

## Goal
Replace the session mechanism with JWTs without breaking existing routes.

## Done criterion (verifiable)
- [ ] `make all` green
- [ ] Login and refresh issue/validate JWTs; protected routes reject bad tokens
- [ ] ADR recording the format and expiry choice

## Steps
- [x] Map where the session is read today (middleware, guards, tests)
- [x] Issue and sign the token at login
- [ ] Validate the token on protected routes
- [ ] Remove the old session path (keep behind a flag for one release)

## Progress log
- 2026-07-10 — Issuance done. Contract tests passing.
- 2026-07-11 — **Blocked**: refresh needs revocation and there is no store for it.
  Using a short denylist in cache; a persistent store is out of scope (issue #57).

## Decisions made along the way
- Asymmetric signing instead of a shared secret — lets services validate without
  centralising the secret. → became ADR 0009.
- Keep the old session behind a flag instead of removing it outright: the cost is
  one flag and rollback becomes trivial. → ADR 0013.
```

## The four rules

1. **The plan is committed.** A plan in the chat dies with the chat.
2. **The done criterion is verifiable by command.** "Finish the migration" is not
   a criterion; `make all` green plus a working command is.
3. **The log records blockers, not just wins.** That is the part that saves the
   resume — and the part the agent most tends to omit. Ask for it explicitly.
4. **A decision that outlives the plan becomes an ADR** (axis 3). The exec plan is
   **temporary** — it describes *one job*. The decision is permanent and migrates
   to `docs/adr/`. When the job ends, the plan moves to `docs/plans/done/`; what it
   decided lives on as an ADR and as issues.

## Day to day

- Any task over roughly an hour of agent work: **ask for the exec plan before the
  code.** Reviewing a 30-line plan costs two minutes; reviewing the wrong PR costs
  the afternoon.
- At the start of each new session, the agent reads the active plan instead of you
  re-explaining the context.
- The plan is where **you steer** and the agent executes: you edit the done
  criterion and the steps; it edits the log and the code.
