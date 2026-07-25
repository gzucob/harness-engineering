---
description: One fact, one place — rules vs ADRs vs issues vs generated reports
axis: truth
---

# Axis 3 — Source of truth ("One fact, one place")

The most powerful pattern, and the most ignored: **each kind of knowledge lives in
its own artifact, with its own life cycle.** Mixing the four is what makes
documentation rot.

## The four artifacts

| Artifact | Answers | Life cycle |
|---|---|---|
| `docs/rules/*.md` | *How we work* | Durable; changes by decision |
| `docs/adr/NNNN-*.md` | *Why we chose X* | **Immutable** — superseded, never edited |
| Issue tracker | *What is left to do* | Closes when a verifiable criterion is met |
| Generated report | *What is true right now* | Never hand-written; produced by a command |

## The rules for each

**ADR (Architecture Decision Record)** — format `NNNN-kebab-title.md`, structure
`Context → Decision → Consequences`. It records **why**, never "what is true
now". It is **immutable**: if the decision changes, write a new ADR that
supersedes the old one with `Superseded by`. An edited ADR loses its credibility
as a historical record — and the record is the only reason it exists.

**Issues** — the one place pending work lives. A finding buried in prose **has no
state**: it cannot be assigned, closed or counted. "We still need to handle case
X" in the middle of a document is a task nobody will ever close.

**Generated reports** — anything describing the current state comes out of a
command. Hand-written prose about state is born stale; it is a **dangerous
attraction**, because whoever arrives first reads it as current.

**Rules** — describe what the code **actually does today**, not an aspiration.
When code and rule disagree, **the code is the source of truth** and the rule is
what gets corrected.

## The quick test

Take any document in the repository and ask: *is this paragraph a decision, a
state, a pending item, or a rule?* If the answer is "a bit of each", it will rot —
and nobody will know which part is still true.

The edge case that shows up constantly: a `PLAN.md` that opens with the
architectural decision, describes what is already done, and ends with a list of
TODOs. All three rot together. The surgery: decisions become ADRs, TODOs become
issues, state becomes a command, and the file is **retired** (git history keeps
the body).

## Sign of a mature repository

The project index has a "Source of truth" section saying, in five lines, where
each kind of fact lives. Without it, every new agent — and every new human —
invents their own place, and that is where entropy starts.
