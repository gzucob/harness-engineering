---
name: harness-advise
description: >
  Turn failing harness checks into written proposals, and generate a full set of
  proposed docs plus a proposed top-level agent file, all under
  harness-engineering/ — without changing a single line of the project. Use on an
  existing or ongoing project to get opinions on architecture, testing, quality
  gates and tooling that the user can accept or refuse. Safe on client work — it
  only ever writes inside harness-engineering/.
---

# harness-advise

Opines. Never changes the project. Applying an accepted proposal is `adopt`, and
it does not exist yet.

## Write boundary — the promise, and its proof

This skill writes **only inside `harness-engineering/`**. Not `src/`, not the root,
not CI config, not the index it is complaining about, not the project's real
`docs/`. Everything it produces — proposals, proposed docs, a proposed top-level
file — is a proposal the user adopts by hand.

The promise is not "trust the plugin". It is verified at the end with
`git status`, and a violation is a HIGH defect (`harness-contribution`).

## Language of what you write

**Write proposals in the language of this conversation**, not in English.
The templates below are English because the plugin ships in
English — copying their shape is correct, copying their language is not. The
people who read a proposal are the user's teammates.

Identifiers stay as they are: `check`, `status`, `severity`, axis names and check
ids are keys, not words. A translated identifier breaks the registry.

## Step 1 — Get the score and the proposed docs

`advise` needs the doctor's score and the proposed docs
(`harness-engineering/proposed-docs/`) before it writes anything. Two paths get
there:

- **Pre-computed (dispatched by `harness-orchestrator`).** If `args` starts with a
  first line reading exactly `PRECOMPUTED_DOCTOR_REPORT:`, the orchestrator already
  ran `harness-scanner` (which wrote `proposed-docs/`) and `harness-doctor` (whose
  report follows the marker). Use that report as-is. Do **not** re-dispatch the
  scanner or re-run the doctor.

- **Standalone (`/harness-advise`).** Produce them yourself: dispatch
  `harness-scanner` (it writes `proposed-docs/`), and run `Skill(harness-doctor)`,
  which does its own read and writes the report. Use that report.

Either way, `advise` never re-implements detection: it consumes the same registry
as the doctor, so advice and score cannot disagree.

## Step 2 — Reconcile with what is already there

Before writing anything, read every existing `harness-engineering/proposals/*.md`.
This step is what makes running twice safe, and running twice safely is what
decides whether the tool gets used again.

For each existing proposal:

| Its status | The check now | Do |
|---|---|---|
| `rejected` | fails | **Nothing. Never re-propose.** The user already decided |
| `applied` | fails | Regression — note it, do not open a duplicate |
| `proposed` | fails | Leave it. Refresh `evidence` only if it moved |
| `proposed` | passes | Set `status: obsolete`, add why |
| any | `unknown` | Leave untouched. Ambiguity is not resolution |

A rejected proposal is a decision, not a gap. Re-proposing it is the single
fastest way to make someone stop running the tool.

## Step 3 — Write proposals for what is left

One failing check with no existing proposal becomes one file:
`harness-engineering/proposals/NNNN-<check-id>.md`, in the shape of
`schemas/proposal.md`.

`NNNN` is monotonic across the whole directory, including rejected and obsolete
ones. Never reuse a number — it is the link between an issue about the plugin and
the artifact that caused it.

Fill from the check, not from imagination:

- `evidence` — concrete `file:line` from the detector. **No evidence, no
  proposal.** An opinion without it is a hunch, and it is unverifiable in ten
  seconds.
- `generated_at_commit` — `git rev-parse HEAD`. This is what lets a later run
  re-check and retire it.
- `touches` — what a future `adopt` would create or modify, declared **now**. It
  becomes the contract that bounds `adopt`.
- `recipe` — from the check. Check whether `plugin/recipes/<recipe>.md` actually
  exists. If it does, cite it as the fix. **If it doesn't yet, say so plainly in
  the body**: "no dedicated recipe yet — `harness-adopt` builds this via the
  generic `bespoke-fix` path (`schemas/recipe.md`), researching the right
  technique for this project instead of following a pattern already proven
  elsewhere." Either way `recipe:` in the proposal keeps the check's named
  value — `harness-adopt` is the one that resolves the fallback, not `advise`.
- `package` — set only when the failing check is `scope: package`
  (`schemas/check.md`). Name the unit it failed on, and root `evidence` and
  `touches` there. The same check failing on two packages is **two** proposals,
  each with its own `NNNN` and its own `package` — never one merged file, so each
  unit can be accepted or rejected on its own.

## Step 4 — Propose the top-level file

Dispatch `harness-herald`. It writes a **proposed** top-level agent file into
`harness-engineering/` that points at the `proposed-docs/` — never touching the
real `CLAUDE.md`/`AGENTS.md`/Cursor rules. Pass it the five doc areas
(architecture, design/core beliefs, quality, active plans, golden principles), each
with its `proposed-docs/` path and the one-line status `harness-scanner` reported
for it.

If `harness-herald` reports it can't safely proceed — an identity it didn't
recognize, or Cursor without a confirmed Project Rules format — ask the user
directly, then re-dispatch it (or write the proposed file yourself as a fallback).
When it is `harness-orchestrator` carrying out this step, it can't ask the user; it
stops and hands the ambiguity back to `harness-engineering` instead — that is its
rule, not yours to work around.

## Step 5 — Report to the user

Short. Bullets, severity first, no prose walls:

```
3 proposals written to harness-engineering/proposals/

  HIGH    0004  boundary-test-exists   nothing blocks cross-context imports
  MEDIUM  0005  sot-size               CLAUDE.md is 210 lines
  LOW     0006  adr-numbering          2 ADRs not in NNNN- form

  1 proposal marked obsolete (0002 — evidence no longer present)
  2 rejected proposals skipped
```

Then say explicitly: **nothing in the project was changed.** Accepting is a
separate, deliberate step.

## Step 6 — Prove the boundary held

```bash
git status --short
```

Every line must be inside `harness-engineering/`. If one is not, stop, tell the
user exactly which file, and treat it as a HIGH defect against the plugin — do not
clean it up silently.

## What this skill must never do

- **Fix anything.** Even something trivial, even when asked mid-run. Opinion and
  change are separate modes so the user can point this at a client repository
  without reading the source first.
- **Re-propose a rejected proposal.**
- **Write a proposal without evidence.**
- **Bundle several findings into one file.** One report holding thirty
  suggestions rots as a unit and nothing in it can be closed.
- **Invent a fix inline in the proposal's own prose.** `bespoke-fix` is the
  sanctioned path for a check with no dedicated recipe yet — `advise` still
  never writes the fix itself; it only says plainly which of the two paths
  applies.
