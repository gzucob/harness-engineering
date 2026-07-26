---
name: harness-cookme
description: Seeds a docs knowledge base (architecture, design, quality, plans, principles), a top-level agent-instructions file, a real proposal per mechanical/enforceable principle, and an implementation plan for a brand-new or near-empty project, from two seed questions — the stack and a short description of what the project is — followed by a small, bounded set of adaptive follow-ups that close whatever gap the description left open. Proposes a default architecture template (TDD, automated tests, CI/CD, DDD Lite + Bounded Context, event-only module communication, rich entities, mandatory migrations, and more) gated per-project instead of reasoning from scratch. Use when the user wants to set up a harness before real code exists, or when the scan finds there isn't enough code yet to infer anything. Writes into harness-engineering/ by default (a proposal); two exceptions in this plugin, both because a pre-code project has no existing content to protect, both requiring the user's explicit authorization asked fresh every run: it may write the real docs/ and top-level file directly, and — separately — it may dispatch harness-adopt to build a named subset of the proposals it wrote, for real.
---

# Harness Cookme

Seed docs, a top-level agent-instructions file, and an implementation plan for
a project that doesn't have enough code yet to scan — the pre-code
counterpart to the `harness-doctor` + `harness-advise` path.

Two things follow from "pre-code": there is nothing here yet to protect, so —
unlike every other skill in this plugin — you may (1) write the real `docs/`
tree and the real top-level file directly instead of a proposal, and (2)
dispatch `harness-adopt` to build a named subset of what Section 6 proposed,
for real, instead of leaving every item for the user to accept by hand later.
Neither is ever the default: each happens **only** with its own explicit
authorization, asked plainly every run (Sections 4 and 7 respectively) — a
yes to one is never read as a yes to the other. Absent a clear yes to either,
everything you write stays a proposal under `harness-engineering/` the user
adopts by hand, same as the rest of the plugin.

Only `harness-herald` and, when authorized, `harness-adopt` run as
dispatches to another skill; the interview and the writing run in the main
conversation.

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
  `docs/`; Section 8 dispatches `harness-herald` with `write_mode: real`.
- **No, unclear, or not asked** → proposal path (the default, unchanged from
  before): Section 5 writes into `harness-engineering/proposed-docs/`;
  Section 8 dispatches `harness-herald` with `write_mode: proposed`.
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

## 6. Write the implementation plan — and a real proposal per item

Revisit what Section 5 routed into `golden-principles.md`. Those rules are
mechanical/enforceable by definition — that's exactly why something needs to
build or check them, and why they landed there instead of in
`core-beliefs.md`. Write them as a plan, the same shape `harness-engineering`
writes for an existing project's weak axes:
`harness-engineering/action-plan.md`, one item per principle, each naming
the `plugin/recipes/` entry that would build or enforce it (e.g.
`quality-gate` for the CI/CD-and-automated-tests principle,
`coverage-ratchet` for the minimum-coverage principle) and a verifiable done
criterion. A principle whose recipe isn't written yet — `boundary-test` for
events-only inter-module communication is the current example — still gets
an item: name it, and say it resolves via the generic `bespoke-fix` path
(`schemas/recipe.md`) rather than a pattern proven elsewhere. If a future
template rule ever has no check behind it at all, say so plainly instead of
inventing a fix inline — the same honesty rule `harness-advise` follows —
but as of this template, every `golden-principles.md` rule maps to a real
check (`plugin/checks/invariants.yaml` covers the two that used to be gaps:
`getters-setters-forbidden-documented`, `mandatory-migrations-documented`).

**Also write a real proposal for each item**, in
`harness-engineering/proposals/NNNN-<check-id>.md`, exactly the shape
`schemas/proposal.md` describes — this is what lets `harness-adopt` build
one later without a special case for where it came from
(`schemas/proposal.md`, "`origin`"):

- `origin: cookme`, `status: proposed`, `check`/`axis`/`severity`/`recipe`
  from the check the principle maps to.
- `evidence` cites the interview decision instead of a code location — e.g.
  `"Section 3: persistence gate fired — stack names Prisma"` — concrete
  enough to check against the conversation, the same way `file:line` is
  concrete enough to check against code.
- `generated_at_commit`: a real `git rev-parse HEAD` if Section 1 found a
  git repository, otherwise the literal value `none`.
- `touches`: declare your best-effort estimate of what building this would
  create or modify, the same judgment call `harness-advise` already makes
  for every proposal it writes. This is a real limitation worth naming, not
  papering over: a principle resolving via `bespoke-fix` (most of them,
  today) picks its exact technique at build time, so a `touches` declared
  now can undershoot. `harness-adopt` fails closed on that — it stops and
  reports rather than writing outside what was declared — so undershooting
  costs a re-proposal, never an unbounded write.
- Number `NNNN` monotonically against whatever already exists under
  `harness-engineering/proposals/` (same rule `harness-advise` follows) —
  read the directory first, don't assume it's empty.

Each `action-plan.md` row also cites its proposal's `NNNN`, so a human
reading the plan can jump straight to the file that would need `status:
accepted` to build it.

This file, and every proposal written alongside it, always live under
`harness-engineering/`, regardless of which path Section 4 took — they are
the plugin's own advisory artifacts, not part of the user's real project,
the same way `doctor-report.md` is.

## 7. Offer to build now

With the proposals written, ask **once**, only if Section 1's read was the
clean pre-code case (the same gate Section 4 already uses — a borderline
read skips this question entirely, no exception): **do you want any of
these built for real right now, via `harness-adopt`?** List the items by
name. Never infer this from an earlier answer — a yes to Section 3's block
review or Section 4's real-write question is not a yes here; ask it as its
own question and wait for an explicit answer. Re-ask every run, same as
Section 4 — an authorization from a previous run does not carry over.

For each item the user names, and only those: flip that proposal's own
`status:` to `accepted`, then **dispatch `harness-adopt`** for exactly that
`NNNN` — the real skill, following its own Steps 1 through 6 in full, never
hand-rolled or shortcut here. Report what it reports: `applied` with a
commit sha, or stopped and why. Items the user didn't name stay `status:
proposed` — a human can accept and adopt them later by hand, same as any
other proposal.

If Section 1's read was anything but the clean case, skip this section
silently and note in the final report (Section 9) that build-now wasn't
offered this run, the same reasoning as Section 4.

## 8. Dispatch harness-herald for the top-level file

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

## 9. Report to the user

Summarize what was written and where — the project's real files or
`harness-engineering/proposed-docs/`, matching Section 4's decision — plus
the top-level file `harness-herald` produced and the plan at
`harness-engineering/action-plan.md`. Say plainly that all of it is based on
stated intent, not on real code.

For the proposals Section 6 wrote: list each `NNNN`, and its outcome —
`applied` (with the commit sha `harness-adopt` reported) if Section 7 built
it for real, `proposed` (waiting on a human to accept it) otherwise, or
"not offered this run" if Section 1's read skipped Section 7 entirely.

If the proposal path was taken for the docs (Section 4), remind the user
that nothing in the project's real `docs/`/top-level file was changed —
those stay proposals to adopt by hand, independently of whatever Section 7
built. Recommend running the existing-project path (`harness-doctor` +
`harness-advise`) once there's enough code to verify and refine what's
here.

## What this skill must never do

- **Assume authorization.** Section 4's real-write question and Section 7's
  build-now question are each asked every run, plainly, and answered
  explicitly — never inferred from an eager "looks good" to the Section 3
  block review, and never from each other: a yes to one is not a yes to the
  other.
- **Take the real-write path, or offer Section 7 at all, when Section 1's
  read was anything but the clean case.** A borderline read always falls
  back to the proposal path for docs and skips build-now entirely, no
  exception.
- **Build the confirmed `golden-principles.md` rules itself, bypassing
  `harness-adopt`.** Quality gate, boundary tests, coverage gate and the
  rest go into `action-plan.md` as a plan and into `harness-engineering/
  proposals/` as real proposals — but this skill only ever gets them built
  by dispatching `harness-adopt` in full (Section 7), and only for the
  items a human named. Never hand-construct what a recipe or `bespoke-fix`
  would build, even for an item the user authorized.
- **Flip a proposal to `accepted` that the user didn't name.** Section 7's
  authorization is per item — naming three of five items accepts exactly
  those three.
