---
description: The one sanctioned way to validate a recipe or harness-adopt against a real, external fixture repository — a disposable branch there, never pushed, reviewed by the fixture's owner before anything is discarded
applies_to: "**/*"
---

# Testing against an external fixture repository

`docs/rules/RULES_TESTING.md` dogfoods `doctor`+`advise` against **this**
repository. It cannot validate a recipe's `## Done criterion` or
`harness-adopt`'s real writes — those need a project this repo doesn't
already know by heart, on a stack unfamiliar to it
(`docs/plans/001-plano-de-implementacao.md`, Fase 5). This rule is that
other half.

## The one test

Before running anything: is this a repository you do **not** own, on a
branch that will never be pushed or merged? If either answer is no, stop —
a fixture run that touches a real branch, or that gets pushed, is not a
fixture run anymore.

## Setup, per fixture run

1. **Confirm the fixture is clean.** `git status --short` on its current
   branch, before touching anything — a fixture with in-progress work is
   not disposable, it's someone's real change.
2. **Branch, inside the fixture.** `git checkout -b test/<short-description>`
   off its main branch. Nothing from this branch is ever pushed or merged —
   it is local to whichever machine is running the test.
3. **Sandbox root, same convention as `RULES_TESTING.md`.** Write into
   `test/harness-engineering/` inside the fixture, never the fixture's real
   `harness-engineering/` if it happens to already have one — the sandbox
   folder is disposable, the real one (if any) is not yours to touch.

## Running it

Carry out `harness-doctor` → `harness-advise` → (for whichever checks
actually fail there) `harness-adopt`, exactly as their own `SKILL.md` files
describe, with every path resolved against the fixture's directory
explicitly. Do not rely on a bare `Skill(...)` dispatch to "know" which
repository is the target when operating from a different repository's
conversation — read the instructions and carry them out yourself, the same
way any `Skill(...)` invocation already works once loaded into context.

Only accept a proposal (moving it to `status: accepted`) that this fixture
run itself produced, and only to exercise `harness-adopt` for real — that
acceptance is the test's own stand-in for a human decision, not a real one,
and the report to the fixture's owner (below) must say so plainly.

## Never commit without asking first

`harness-adopt`'s own contract commits automatically once a Done criterion
passes — that's fine on a real project, where `status: accepted` was already
a deliberate human decision. On a fixture run, that acceptance is only the
test's own stand-in (see above), so the commit it triggers isn't a real
decision either. **Ask before each commit this procedure is about to make** —
not once at the start of the run, and never assumed from the instruction to
run the fixture test at all. A fixture repository is still someone's real
repository; the owner deciding what happens to the test branch afterward
(below) does not retroactively authorize what already landed on it.

## Before any teardown: the fixture's owner reviews first

This is the one difference from `RULES_TESTING.md`'s own teardown step, and
it is not optional: **you do not own this repository.** Report exactly what
was written and which commits were made on the test branch, then wait. Only
the person who owns the fixture decides what happens to that branch next —
keep it for their own review, delete it, or merge nothing from it, ever.

## Teardown

Once the owner has reviewed and said what to do:

```bash
git checkout main            # or whichever branch the owner was on before
git branch -D test/<short-description>   # only if the owner asked for this
git status --short            # must show nothing left over
```

Never run this before the owner has actually looked — a test run's evidence
lives on the branch itself, and deleting it early destroys the only copy.

## What this is not

This is not `docs/rules/RULES_TESTING.md`'s dogfood loop — that one
validates `doctor`/`advise`/`herald` against this repository itself, and
never touches a project this repo doesn't own. This rule is specifically for
a recipe's `## Done criterion` or `harness-adopt`'s real writes, which can
only be proven against a project genuinely unfamiliar to this repo — a
different stack, real history, real edge cases nobody here anticipated.
