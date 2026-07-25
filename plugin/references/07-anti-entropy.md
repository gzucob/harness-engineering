---
description: Anti-entropy — continuous garbage collection instead of a Friday cleanup
axis: entropy
---

# Axis 7 — Anti-entropy

OpenAI's team spent **20% of the week — every Friday — cleaning up "AI slop"**
(residue from generated code: duplicated helpers, unnecessary abstractions, tests
that test nothing). It did not scale. The fix was to **encode the cleanup and run
it continuously**.

## Why entropy is different with agents

The agent **replicates the pattern it finds** — including the bad one. A copied
helper you let through in March becomes the model for six more helpers in April.
Without a brake, the codebase drifts toward your worst code, not your best.

It is compound interest in reverse: technical debt with agents does not grow
linearly, it grows by replication.

## The trade: cleanup day → continuous collection

**Friday cleanup** (does not scale): accumulates a week of residue, requires a
human, competes with features, and is the first thing cut when things get tight.

**Continuous collection** (scales):

1. **Golden principles encoded in the repo** — few, opinionated, mechanical. For
   example: prefer a shared utility over a copied helper; do not "guess" a data
   format, validate at the edge; file naming convention is X.
2. **A periodic task** (daily) an agent runs: it sweeps the code, measures drift
   against the principles, **regenerates the quality score** (axis 2) and opens a
   refactoring PR when something got worse.
3. **Small PRs** — reviewable in under a minute, auto-merged if CI passes. If the
   cleanup PR is large, nobody reviews it and the mechanism dies.

## The part people get wrong

The temptation is to let the periodic task **rewrite** whatever it finds ugly.
That produces a giant PR, nobody reviews it, and trust in the mechanism
evaporates.

The right shape is the opposite: the task **measures first**. It only opens a PR
for what **a mechanical invariant** (axis 4) can point at precisely — literal
duplication, a forbidden import, a file over the limit. "Ugly" with no linter to
prove it does not become a PR; at most it becomes an issue.

That is what ties the axes together: without invariants (axis 4), anti-entropy has
nothing to measure. Without a generated quality score (axis 2), it cannot tell
whether things got worse.

## Mindset

Technical debt is a **high-interest loan**: pay it in small instalments every day,
not in painful explosions once a quarter. The daily instalment is automatable; the
quarterly explosion needs a human you do not have.
