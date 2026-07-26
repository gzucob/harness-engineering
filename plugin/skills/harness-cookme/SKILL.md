---
name: harness-cookme
description: Seeds a docs knowledge base (architecture, design, quality, plans, principles), a top-level agent-instructions file, and an implementation plan for a brand-new or near-empty project, from two seed questions — the stack and a short description of what the project is — followed by a small, bounded set of adaptive follow-ups that close whatever gap the description left open. Proposes a default architecture template (TDD, automated tests, CI/CD, DDD Lite + Bounded Context, event-only module communication, rich entities, mandatory migrations, and more) gated per-project instead of reasoning from scratch. Use when the user wants to set up a harness before real code exists, or when the scan finds there isn't enough code yet to infer anything. Writes into harness-engineering/ by default (a proposal); the one exception in this plugin — because a pre-code project has no existing content to protect — is that it may write the real docs/ and top-level file directly, but only with the user's explicit authorization, asked fresh every run.
---

# Harness Cookme

Seed docs, a top-level agent-instructions file, and an implementation plan for
a project that doesn't have enough code yet to scan — the pre-code
counterpart to the `harness-doctor` + `harness-advise` path.

Two things follow from "pre-code": there is nothing here yet to protect, so —
unlike every other skill in this plugin — you may write the real `docs/` tree
and the real top-level file directly instead of a proposal. But that is never
the default: it happens **only** with the user's explicit authorization,
asked plainly every run (Section 4). Absent a clear yes, everything you write
stays a proposal under `harness-engineering/` the user adopts by hand, same
as the rest of the plugin.

Only `harness-herald` runs as a subagent (to produce the top-level file); the
interview and the writing run in the main conversation.

## 1. Check this is really a pre-code project

Do a cheap sanity check — list the repo's files/folders (names only, same
spirit as `harness-scanner`'s Phase A, no need to read anything). Three
outcomes, and Section 4 depends on which one you got:

- **Looks like a real, existing codebase** (not just a manifest or a couple
  of config files) — stop here entirely and say so: this skill is for before
  real code exists. The existing-project path — `harness-doctor` scoring the
  repo and `harness-advise` proposing from it, both reached through the
  `harness-engineering` skill — is the better fit now.
- **Clean pre-code read** (empty, or little more than a manifest) — proceed;
  Section 4's real-write question is on the table later.
- **Something in between** (a stray file, a partial scaffold, signal too
  thin to call confidently either way) — proceed as pre-code, but Section 4's
  real-write question is off the table for this run regardless of what the
  user would answer.

This read never carries over between runs — check again every time. Also note,
here, whether a git repository exists yet (`git rev-parse --is-inside-work-tree`).
**No git repo is a normal reading for this skill, not an edge case** — a
genuinely pre-code project commonly has no `git init` yet. Carry the answer
forward — it's what `harness-engineering`'s own Phase 4 boundary confirmation,
which runs after this skill returns, needs to know before it tries a git
command.

## 2. Ask the two seed questions, then close whatever gap is left

Ask these one at a time, waiting for each answer — these two are the only
fixed questions about the project itself (Section 4 asks a third, separate
question about where to write). Ask both **open-ended** — free text, never
as multiple-choice options. A project's stack or description rarely fits 4-5
predefined answers, and a generic pick reads as an answer already given
rather than a prompt to correct — nobody volunteers a fix to a choice that
was already made for them, so a bad guess here silently propagates into
Section 3's proposal instead of getting caught immediately.

1. **Stack** — language/framework/runtime. Skip asking if a manifest
   already answers it unambiguously.
2. **What the project is** — a short, plain description of what it does
   and who it's for. This is the one thing you genuinely can't look up
   anywhere, so don't try to guess it.

**Then iterate on the answer to question 2** — a fixed number of follow-ups
is not the goal; closing what it actually left open is. Check it against
what Section 3 needs to decide without guessing or flagging something
"ambiguous" (`references/default-architecture-template.md`'s gates, and the
domain list Section 3 drafts from all of this):

- **Who uses it / who it's for**, if question 2's answer didn't already say.
- **The main capabilities or user-facing flows**, if the answer was too
  high-level to name candidate domains from (this is what the
  domain-complexity gate counts).
- **Known external integrations or dependencies** (a payment processor, an
  auth provider, a third-party API) — these often surface as their own
  domain, or bear on the persistence gate.
- **Any hard constraint** (a deadline, a compliance requirement, an expected
  scale) — these change which parts of the template are worth proposing
  as-is versus reworded.

Ask only the gaps question 2 didn't already close — never re-ask something
already answered — one at a time, same open format as the two seed
questions. **Stop the moment you can name candidate domains and apply every
gate in Section 3 without flagging it as a guess** — never one question
past that. If the user answers "I don't know" or "not relevant" to a
follow-up, accept it and move on rather than pressing — Section 3 already
has a pattern for surfacing a genuine ambiguity instead of silently
guessing, and a follow-up is not owed a decisive answer. This stays lighter
than the existing-project path's interview: a small, bounded set of
targeted follow-ups closing concrete gaps, never an open-ended requirements
questionnaire.

Everything past this point is your job to propose, not the user's job to
answer question-by-question.

## 3. Propose a full block, then confirm once

From the stack and everything gathered in Section 2 — the initial
description plus every follow-up answer — propose in one shot:

- **Candidate domains/modules** — the main business areas or components
  this project will likely have. Tag each one as a **business domain** (a
  real business capability, e.g. billing, catalog, scheduling) or a
  **technical layer/cross-cutting concern** (auth infra, API layer, generic
  single-entity CRUD) — this tagging feeds the gating check below.
- **Which parts of the default architecture template apply** — read
  `references/default-architecture-template.md` for the full rule set and
  gating conditions, and apply them against the stack, the description, and
  the domain list above. Every rule ends up in one of three states:
  included as-is, included reworded, or explicitly marked not applicable —
  never silently dropped.
- **Candidate architecture note** — if the domain-complexity bundle
  applies, this is the Modular Monolith / DDD Lite layering applied to the
  actual candidate domains as bounded contexts. Otherwise, fall back to a
  plausible layering approach for this stack from general knowledge,
  offered as a starting point, not a mandate.
- **Candidate principles** — the gated/reworded subset of the default
  template's rules from the check above.

Show the whole proposal at once — including which template rules were
included, reworded, or marked not applicable, and why — and ask for a
single round of feedback — this is a block review, not a `grilling`-style
one-question-at-a-time interview (that belongs to the existing-project path;
this skill is deliberately lighter-weight). Adjust based
on what the user says, then move on — don't loop through more confirmation
rounds than necessary.

## 4. Ask whether to write for real

This is the one place in the whole plugin where writing outside
`harness-engineering/` is even on the table — and it is on the table only
because Section 1 already confirmed there is no existing project to protect.

Ask directly, once the block is confirmed: **is it OK to write this directly
into the project's real `docs/` and create the real top-level file, instead
of leaving it as a proposal under `harness-engineering/`?** Ask it as its own
question, in the language of this conversation — never infer a yes from an
enthusiastic "looks good" to the Section 3 review. Wait for an explicit
answer.

- **Yes** → real-write path: Section 5 writes into the project's actual
  `docs/`; Section 7 dispatches `harness-herald` with `write_mode: real`.
- **No, unclear, or not asked** → proposal path (the default, unchanged from
  before): Section 5 writes into `harness-engineering/proposed-docs/`;
  Section 7 dispatches `harness-herald` with `write_mode: proposed`.
- **Section 1's read was anything but the clean case** — skip this question
  entirely and go straight to the proposal path. A later yes cannot undo an
  ambiguous read this skill already had once.

Re-ask every run — an authorization from a previous run does not carry over.

## 5. Write the docs

Where you write depends on Section 4's answer:

- **Real-write path:** write directly into the project's real `docs/` tree.
  No sandbox banner — this is the real file now, not something to copy later.
- **Proposal path (default):** write into `harness-engineering/proposed-docs/`,
  a tree that mirrors a real `docs/`, so the user adopts it by copying it
  out. Open each file with a one-line banner: `proposed by harness-cookme
  from an intent interview — copy into your real docs/ to adopt, do not
  hand-edit here`.

Either way, create the folders as needed and regenerate freely; the file list
is the same in both cases:

- `.../architecture/ARCHITECTURE.md` — the confirmed domains and
  architecture note.
- `.../design/core-beliefs.md` — the confirmed principles, framed as
  beliefs.
- `.../design/README.md` — index table (`Doc | Status | Last verified`)
  listing `core-beliefs.md` with status `intent, unverified`.
- `.../quality/QUALITY.md` — don't leave this file literally empty. Write one
  line naming the gap explicitly, the same honesty pattern `action-plan.md`
  already uses for a missing recipe: "Not graded yet — no code exists to grade
  against. Run the existing-project path (`harness-doctor` + `harness-advise`)
  once real code exists to get an evidence-based grade." An empty file reads
  as "nothing to report"; this line reads as "not yet applicable", which is
  the true state — don't invent a grade either way.
- `.../plans/active/README.md`, `.../plans/completed/README.md`,
  `.../plans/tech-debt/README.md` — standing process text (not
  project-specific): active = plans currently being executed; completed =
  finished plans kept as history; tech-debt = known debt written down as
  soon as it's identified.
- `.../principles/golden-principles.md` — the confirmed principles that are
  mechanical/enforceable, if any of them qualify.

For rules that came from the default architecture template in Section 3,
route each confirmed one into `ARCHITECTURE.md`, `core-beliefs.md`, or
`golden-principles.md` per the "Routing once confirmed" section of
`references/default-architecture-template.md` — that's the single source
of truth for the mapping, not restated here.

Mark everything derived from this conversation as **captured from an
intent interview, not yet verified against real code** — the same
verification-status idea used throughout this harness, whether the file is
real or proposed. Once real code exists, running the existing-project path
(`harness-doctor` + `harness-advise`) produces evidence-based proposed docs
to compare against this intent.

## 6. Write the implementation plan

Revisit what Section 5 routed into `golden-principles.md`. Those rules are
mechanical/enforceable by definition — that's exactly why something needs to
build or check them, and why they landed there instead of in
`core-beliefs.md`. This skill does not build them — it does not invoke
`harness-adopt` itself, by design — so write them as a plan instead, the same
shape `harness-engineering` writes for an existing
project's weak axes: `harness-engineering/action-plan.md`, one item per
principle, each naming the `plugin/recipes/` entry that would build or
enforce it (e.g. `quality-gate` for the CI/CD-and-automated-tests principle,
`coverage-ratchet` for the minimum-coverage principle) and a verifiable done
criterion. A principle that maps to a check with no dedicated recipe yet —
`boundary-test` for events-only inter-module communication is the current
example — still gets an item: name it, and say it resolves via the generic
`bespoke-fix` path (`schemas/recipe.md`) rather than a pattern proven
elsewhere. The real gap is a principle with **no check at all** behind it
(there is, for instance, no check today for "getters/setters forbidden" or
"mandatory migrations" — `bespoke-fix` has nothing to re-run as a done
criterion without one). Only for that case, say so plainly — the same
honesty rule `harness-advise` follows; never invent the fix inline.

This file always lives under `harness-engineering/`, regardless of which path
Section 4 took — it is the plugin's own advisory artifact, not part of the
user's real project, the same way `doctor-report.md` is.

## 7. Dispatch harness-herald for the top-level file

Invoke the `harness-herald` subagent to identify which coding agent/harness
is running and write the top-level agent-instructions file that points into
the docs you wrote in Section 5. Pass `write_mode` matching Section 4's
decision (`real` or `proposed`) — herald needs this to know whether it is
writing the actual `CLAUDE.md`/`AGENTS.md` or a `proposed-` file under
`harness-engineering/`.

Pass it the five top-level areas (architecture, design/core beliefs,
quality, active plans, golden principles), each with the path you wrote it
to in Section 5 and a one-line status/summary — written (with a short gist
of the confirmed content), or, for `QUALITY.md`, the not-yet-applicable line
Section 5 had you write there instead of leaving it empty. Pass all five, not
just the ones you wrote, so `harness-herald` can produce a complete table of
contents.

If `harness-herald` reports back that it couldn't safely proceed — an
identity it didn't recognize, Cursor without a user-confirmed Project Rules
format, or (only under `write_mode: real`) a real top-level file already
existing where Section 1 expected none — ask the user directly (it won't ask
them itself), then either re-dispatch it with the answer or write the file
yourself as a fallback. Treat that last case as a signal to fall back to the
proposal path for the rest of this run, not just for the top-level file.

Wait for its summary: whether it wrote the real file, a full proposed file,
or a pointer-lines snippet, and at which path.

## 8. Report to the user

Summarize what was written and where — the project's real files or
`harness-engineering/proposed-docs/`, matching Section 4's decision — plus
the top-level file `harness-herald` produced and the plan at
`harness-engineering/action-plan.md`. Say plainly that all of it is based on
stated intent, not on real code. If the proposal path was taken, remind the
user that nothing in the project itself was changed — everything is a
proposal to adopt by hand. Recommend running the existing-project path
(`harness-doctor` + `harness-advise`) once there's enough code to verify and
refine what's here.

## What this skill must never do

- **Assume authorization.** Section 4's question is asked every run, plainly,
  and answered explicitly — never inferred from an eager "looks good" to the
  Section 3 block review.
- **Take the real-write path when Section 1's read was anything but the
  clean case.** A borderline read always falls back to the proposal path, no
  exception.
- **Build the confirmed `golden-principles.md` rules itself.** Quality gate,
  boundary tests, coverage gate and the rest go into `action-plan.md` as a
  plan, not as files this skill constructs directly — that is what
  `harness-adopt` is for, once a human accepts one of those plan items as a
  real proposal.
