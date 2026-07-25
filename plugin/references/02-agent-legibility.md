---
description: Agent legibility — versioned knowledge, observability, MCP, LLM references
axis: legibility
---

# Axis 2 — Agent legibility

> "Anything it can't access in-context while running effectively doesn't exist."
> — Lopopolo, "Harness engineering" (OpenAI, 2026-02-11)

This is the most important sentence in the article. Knowledge the agent cannot
reach **does not exist** — no matter how well written it is. A brilliant ADR in
Notion is worth zero to something running inside the repository.

## Bring the knowledge inside

Migrate decisions, specs and ADRs out of Google Docs, Slack and Notion into
versioned markdown in the repository. Simple test: **if it is not in the
`git clone`, it does not exist.**

That includes the knowledge that only lives in your head. Write the project's core
beliefs into `docs/design-docs/core-beliefs.md`: what good code means here, what
counts as a smell, why this project prefers X over Y. It is what stops the agent
from replicating a bad pattern simply because the pattern is already in the repo.

## Observability within the agent's reach

Agents that run for hours need to **close the loop themselves**: run the app, read
the log, check the metric, fix. Without that, every validation becomes a question
for the human — and the agent stops.

- Expose logs, metrics and traces **locally** (an ephemeral stack per worktree).
- For web work, integrate the **Chrome DevTools Protocol** — the agent captures
  the DOM, takes screenshots, navigates. It can *see* what broke.
- This unlocks prompts that were previously impossible: "make sure service
  startup finishes in under 800 ms".

## MCP: your own application's surface

An **MCP** server (a protocol exposing your app's functions as tools the agent
calls directly) is the most direct way to make an application legible: instead of
guessing behaviour by reading code, the agent **calls the app** — uploads, starts
a job, reads status, runs a `doctor`.

If the product already has an API, a thin MCP over it turns "the agent reads about
the system" into "the agent operates the system" — and, published from CI, it
stays current with the application.

## External references in LLM-friendly form

For a library or SDK the agent needs to know and that is not in the context's
`node_modules`: download a condensed reference into
`docs/references/<lib>-llms.txt`. Cheap to maintain, and it stops the agent from
inventing an API from a method name.

## Quality score per domain

A table grading each domain or layer — coverage, invariants, docs, legibility —
tracking the gap over time:

```markdown
| Context | Coverage | Invariants | Docs | Legibility |
|---|---|---|---|---|
| Catalog | 92% | OK | OK | OK |
| Orders | 78% | 3 violations | stale | OK |
| Billing | 45% | no linter | absent | partial |
```

**Watch the trap:** this table describes *the state right now*. By axis 3, current
state is **never hand-written** — it has to be **produced by a command**, or it is
stale the next day and becomes a lie wearing the appearance of truth. If you have
no way to generate it, do not create the file yet.

It is the input to the anti-entropy task (axis 7).
