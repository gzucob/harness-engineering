---
name: harness-engineering
description: >
  The single front door to the harness-engineering plugin. Detects whether a
  repository is pre-code or existing and runs the right path — harness-cookme for a
  brand-new project, or the autonomous harness-doctor + harness-advise pipeline for
  an existing one — then reads the doctor's weak axes back to the user as a
  prioritised, verifiable action plan grounded in the eight axes of harness
  engineering. Writes only inside harness-engineering/, with one exception the
  harness-cookme path may take: a genuinely pre-code project, with the user's
  explicit authorization, may get its docs and top-level file written for
  real. Model- and harness-agnostic (opencode, Claude Code, Cursor, Copilot).
---

# Harness Engineering

A well-designed environment **multiplies the value of any model**. This skill is
the front door: it measures the repository, proposes everything a better harness
would need, and turns the score into a plan you can act on — as proposals under
`harness-engineering/`, adopted by hand, in every case except one.

Two things it never does on an existing project: touch the project's real files
(everything is a proposal you adopt by hand), and interrogate you about facts
already on disk. The one exception is `harness-cookme` on a genuinely pre-code
project (Phase 2a) — it may write the real docs and top-level file directly, but
only with the user's explicit authorization, asked fresh every run; absent that,
it stays a proposal like everything else here. It distils two
sources — OpenAI's "Harness engineering" article (Ryan Lopopolo, 2026-02-11) and
the author's daily practice; say which is which when recommending.

The heavy repository reading runs in subagents, so the session context stays clean.

## Phase 0 — Resolve the model preference

The harness subagents (`harness-orchestrator`, `harness-scanner`, `harness-herald`)
need a model to run on. Read `harness-engineering/harness.yaml` for a
`model_preference` key.

- **Found:** use it. Don't ask.
- **Absent** (no file yet, or the key isn't there): ask the user once — "Which
  model should the harness subagents run on for this project?" — and disclose, in
  the same question, that the answer becomes a persistent `model_preference` in
  `harness-engineering/harness.yaml`, not a one-off. Suggest `inherit` (follows the
  current session, no upkeep). Accept whatever they answer verbatim — a specific
  model name is as valid as `inherit`. Then write it into `harness.yaml` (create
  the file with a `plugin_version` line if it doesn't exist yet; `harness-doctor`
  fills in the topology later).

Call the resolved value `resolved_model_preference`; you pass it to
`harness-orchestrator` in Phase 2b.

## Phase 1 — Detect the project's state

List the repo's files/folders (names only — cheap, no full reads). Decide:

- **Pre-code** — little more than a manifest, or empty. Go to Phase 2a.
- **Existing** — real code to read. Go to Phase 2b.

Borderline is fine: Phase 2b's scanner double-checks and reports back if there
turns out to be nothing to infer, and you fall through to the pre-code path then.

## Phase 2a — Pre-code: bootstrap

Invoke `Skill(harness-cookme)`. It asks its two seed questions plus whatever
follow-ups the description leaves open, proposes an architecture
block, and — with the user's explicit authorization, since a pre-code project has
nothing yet to protect — may write the real `docs/` and top-level file directly
instead of a proposal; absent that authorization, both go under
`harness-engineering/` as usual. Either way it also writes
`harness-engineering/action-plan.md`. Phase 3 does not apply — there is no code to
score yet — so go straight to Phase 4 when it returns.

## Phase 2b — Existing: measure and propose

Dispatch `harness-orchestrator` via `Agent`, passing `resolved_model_preference`.
It runs the fully autonomous middle with no user interaction: `harness-scanner`
writes the proposed docs, `harness-doctor` does its own read and scores, and
`harness-advise` writes the proposals and the proposed top-level file (via
`harness-herald`). Wait for its report; it ends in one of four outcomes:

- **`success`** — the pipeline completed. Keep the doctor-report it produced and go
  to Phase 3.
- **`needs_cookme`** — the scanner found too little signal to infer anything; this
  is really a pre-code project. Invoke `Skill(harness-cookme)` yourself now (it
  asks its own questions), then go to Phase 4 — Phase 3 doesn't apply.
- **`needs_topology_confirmation`** — this was the first run for this
  repository's topology (`harness-engineering/harness.yaml` had no `packages` key
  yet), and `harness-doctor`'s own Step 1 needs a live "confirm or correct" answer
  before it can score — `harness-orchestrator` can't ask that itself. Put the
  question to the user yourself, in the same "I found these units — confirm or
  correct" shape `harness-doctor`'s Step 1 uses, with the topology guess from the
  report. Write the confirmed `packages` list into `harness-engineering/harness.yaml`
  yourself. Then resume: `Skill(harness-doctor)` (it now finds `packages` cached
  and skips Step 1 straight to scoring), then `Skill(harness-advise)` with a
  `PRECOMPUTED_DOCTOR_REPORT:` first line — the same resume shape
  `needs_live_dispatch` below uses. Then go to Phase 3.
- **`needs_clarification`** — `harness-herald` hit an ambiguity (unrecognised agent
  identity, or Cursor without a confirmed Project Rules format). Ask the user for
  exactly what the report says is missing, then dispatch `harness-herald` yourself
  with the five doc-area statuses from the report plus the answer. The proposals
  are already written; only the proposed top-level file was pending. Then go to
  Phase 3.
- **`needs_live_dispatch`** — nested `Agent(...)` dispatch wasn't available inside
  the orchestrator's own context, so it stopped rather than self-emulating. Take
  over in this conversation (dispatch works here — you just used it to reach the
  orchestrator): resume where it stopped, per its report — dispatch
  `harness-scanner`, then `Skill(harness-doctor)` (it reads and scores itself),
  then `Skill(harness-advise)` with a `PRECOMPUTED_DOCTOR_REPORT:` first line —
  applying the orchestrator's sync-then-dispatch (edit each agent
  file's `model:` to `resolved_model_preference` before dispatching it). Then go to
  Phase 3, and note in Phase 4 that the fully-autonomous path wasn't available.

## Phase 3 — Read the score back as a plan (existing projects)

Now interpret `harness-engineering/doctor-report.md`. This is where the plugin
teaches, not just measures.

**Load only the references for axes that scored badly** — the same progressive
disclosure the harness prescribes:

| Weak axis | Load |
|---|---|
| structure | `references/01-repo-structure.md` |
| legibility | `references/02-agent-legibility.md` |
| truth | `references/03-source-of-truth.md` |
| invariants | `references/04-invariants.md` |
| feedback | `references/05-feedback-loops.md` |
| plans | `references/06-exec-plans.md` |
| entropy | `references/07-anti-entropy.md` |
| workflow | `references/08-human-agent-workflow.md` |

**Then ask the three things the repository cannot tell you** — and only these:

1. **What hurts most today?** (rework, agent breaks a rule, slow review, fear of
   granting autonomy)
2. **What level of autonomy do you want to reach?** (the three levels are in
   `08-human-agent-workflow.md`)
3. **What have you already tried that did not stick?** — avoids recommending
   something that already failed.

**Write the plan to `harness-engineering/action-plan.md`.** Priority rules:

- **Axis order matters.** Structure → source of truth → invariants → feedback →
  autonomy. Each assumes the previous one. Do not skip.
- **Prioritise by the stated pain**, not by checklist completeness.
- An axis already solved **is not recommended again** just because it is on the
  list.

Every item needs a "done" criterion a command can check:

```markdown
## Plan: [project]
generated by harness-engineering — a proposal; copy what you want into your own
tracking, nothing here changed the project

### Axis 1 — Structure (1-2 days)
- [ ] One source of truth chosen; other config files reduced to pointers
- [ ] Index <= 120 lines  -> `wc -l <index>`
- [ ] STOP block at the top (agent declares what it read before answering)

### Axis 3 — Source of truth (1-2 days)
- [ ] `docs/adr/0001-*.md` with the first decision recorded
- [ ] State prose replaced by a generated report

### Axis 5 — Feedback (ongoing)
- [ ] Quality gate in one command, ordered lint -> format -> types -> test
- [ ] Pre-commit guard, written in the runtime the project already has
```

The plan **points at** the proposals `harness-advise` already wrote — it is the
prioritised narrative over them, not a second copy. Where advise noted a missing
recipe, say so here too rather than inventing the fix.

## Phase 4 — Report

Relay, in the conversation: which path ran (cookme or doctor+advise) and why; what
got written under `harness-engineering/` (proposals, `proposed-docs/`, the proposed
top-level file, `action-plan.md`); and, for the doctor+advise path, **that nothing
in the project itself changed — everything is a proposal to adopt by hand.**
Confirm the boundary held — but first check a git repository actually exists:

```bash
git rev-parse --is-inside-work-tree
```

**This is expected to fail on the cookme path**: a genuinely pre-code project
commonly has no `git init` yet. If it fails, say so plainly instead of running
a command that will only error, and fall back to relaying the exact file list
already reported above as the boundary proof — suggest `git init` if the user
wants `git status` to verify this on future runs. Otherwise:

```bash
git status --short
```

**Doctor+advise path:** only `harness-engineering/` may appear. **Cookme path:**
`harness-engineering/` plus, only if the user authorized it in cookme's Section 4,
the real `docs/` tree and top-level file cookme reported writing — nothing else. If
either boundary was crossed beyond what's accounted for above, stop and say so —
that is a HIGH defect against the plugin (`harness-contribution`).

## What NOT to do

- **Do not interrogate the user** about what `harness-doctor` already answered.
- **Do not apply everything at once.** Prioritise by pain.
- **Do not recommend specific tools** unless the user already uses them.
- **Do not prescribe an architecture** (clean, hexagonal, DDD) onto work in
  progress. Help the user think about *their own project's* layers and dependency
  directions. Opinionated presets apply to new projects (`harness-cookme`), where
  someone is choosing — never retrofitted.
- **Do not build a giant index.** Past 120 lines it is an encyclopedia; durable
  rules live in `docs/rules/*.md`.
- **Do not duplicate rules across config files.** One is the source, the others
  **point** — 3 to 6 lines, never a copy. Copies rot (`01-repo-structure.md`).
- **Do not assume a POSIX shell.** Windows has no bash without Git Bash or WSL. Use
  the runtime the project **already guarantees** (`05-feedback-loops.md`).
- **Do not write outside `harness-engineering/`.** Everything is a proposal —
  except cookme's real-write path, and even that requires the user's explicit
  authorization every run, never assumed.
- **Do not jump from Level 1 to Level 3** of autonomy.
- **Do not ignore the human element.** The engineer's role changes — it does not
  disappear.
