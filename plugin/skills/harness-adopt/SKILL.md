---
name: harness-adopt
description: >
  Executes an accepted proposal for real — applies the recipe it names against
  the project, verifies the recipe's own Done criterion, and commits exactly
  what the proposal declared it would touch. This is the plugin's only mode
  allowed to change an existing project outside a proposal; every other skill
  in this plugin writes only under harness-engineering/ (or, for
  harness-cookme's real-write path, into a pre-code project's empty docs/).
  Use once a proposal under harness-engineering/proposals/ has status:
  accepted and you want it actually built, not just proposed.
---

# harness-adopt

Builds. `harness-doctor` measures, `harness-advise` opines — neither changes
the project. `harness-adopt` is the one skill in this plugin authorized to
write outside `harness-engineering/`, and only because a human already said
yes to a specific, already-written proposal.

## Write boundary — narrower than it looks

Applying an accepted proposal touches only what that proposal's own
`touches:` field declared (`create`/`modify`), rooted at `package.path` when
the proposal is `scope: package`, plus the proposal file itself (its
`status:` flips to `applied` in the same commit). Nothing else — there is
nothing else for `adopt` to reach for even by mistake, since the proposal is
the only input it walks from.

This skill does not read or write `harness.yaml`'s `mode` field. Nothing in
the plugin does today; that's out of scope here, not an oversight.

## Step 1 — Pick the proposal(s)

Accept either:
- **One `NNNN`**, named directly.
- **"All accepted"** — every proposal under `harness-engineering/proposals/`
  currently `status: accepted`, each carried through every step below as its
  own pass, never batched into one commit.

For each one, **refuse anything that isn't `status: accepted`.**
`proposed`, `rejected`, `obsolete` — stop, report why, do nothing.
`applied` — already done; skip and say so, never re-run. This isn't a
courtesy check: `accepted` is the only status a human actually chose
(`schemas/proposal.md`'s States table), and building from anything else is
building on a decision nobody made.

## Step 2 — Load the recipe

Read the proposal's `recipe:` field, then `plugin/recipes/<recipe>.md`
(shape: `schemas/recipe.md`). **If it doesn't exist, stop and report** — the
same honesty rule `harness-advise` already follows for a missing recipe;
never improvise the fix inline. This is also where `package:` (if present)
gets bound: every path the recipe's Inventory/Build sections name resolves
relative to that package's path, not the repo root.

## Step 3 — Inventory first, pick a runtime, build

Follow the recipe's own three sections, in order, exactly as written — the
recipe is the technique; `adopt` is not a second opinion on it:

- **Inventory first.** Read what the recipe says to read before writing
  anything. If the tool it describes already exists, extend it — never
  replace what you didn't write. One of the two rules every recipe
  inherits (`schemas/recipe.md`), and a HIGH defect to skip.
- **Runtime.** Pick from what the project already has. If nothing fits,
  **stop and ask** — never add a dependency to make the build easier. The
  other inherited rule.
- **Build.** Follow the recipe's technique. **Every file you touch must
  already be named in `touches.create` or `touches.modify`.** If the
  technique, followed honestly, would need to touch something outside that
  list, the proposal under-declared its own contract — stop and report
  this rather than silently widening scope. A `touches` list is a promise
  made before acceptance; `adopt` enforcing it is what makes that promise
  mean something.

## Step 4 — Verify the Done criterion

Run the exact command(s) in the recipe's `## Done criterion` section, for
real. **A pass is required, not optional** — it's the recipe's own quality
control (`schemas/recipe.md`), and `adopt` is the one place it actually gets
exercised end to end.

- **Passes:** continue to Step 5.
- **Fails:** stop. Do not commit, do not touch `status`. Report exactly
  which part of the criterion failed and what you built, so the proposal
  stays `accepted` (never silently `applied` on a false claim) and a human
  can decide whether to fix the recipe or fix what got built.

## Step 5 — One commit, then mark applied

Stage exactly the files in `touches` plus the proposal file. Commit — **one
proposal, one commit**, message naming the check id and the proposal
number, nothing else bundled in. In that same commit, flip the proposal's
own `status:` to `applied`. A commit built this way is revertible on its
own: reverting it undoes exactly one proposal, never a mix.

## Step 6 — Report

For each proposal processed: outcome (`applied`, or stopped and why —
missing recipe, under-declared `touches`, failed Done criterion, wrong
starting status), the commit sha when one was made, and the Done-criterion
command's real output. Then confirm the boundary held for real:

```bash
git status --short
git show --stat <sha>
```

Every file `git show --stat` lists must already be in that proposal's
`touches` (plus the proposal file). If `git status --short` shows anything
beyond what the accepted proposals declared, stop and say so — that's a HIGH
defect against the plugin (`harness-contribution`), the same severity as any
other write outside what a mode allows.

## What this skill must never do

- **Act on a proposal that isn't `accepted`.** Not `proposed`, not
  `rejected`, not `obsolete` — `accepted` is the only status a human
  actually chose.
- **Touch anything outside `touches`** (plus the one proposal file being
  marked `applied`). Under-declared scope is the proposal's bug to fix on
  its next round, not something `adopt` papers over by writing more.
- **Invent a recipe that doesn't exist.** Stop and say so.
- **Install a runtime or dependency.** Detect what the project already
  guarantees; if nothing fits, ask.
- **Bundle more than one proposal into a commit**, even when several are
  accepted at once. Each stands on its own — that's what "revertible on its
  own" means.
- **Mark `applied` without the Done criterion actually passing.** A recipe
  that silently fails and still gets marked done is worse than one that
  never ran — the report says it worked, and the check that would have
  caught it now can't tell the difference.
