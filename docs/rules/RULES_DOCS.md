---
description: Where each kind of knowledge lives — rules, plans, and what has no home
applies_to: "{docs,plugin/references}/**/*.md"
---

# Documentation rules

## The two artifacts

| Artifact | Answers | Life cycle |
|---|---|---|
| `docs/rules/*.md` | *How we work* | Durable; changes by decision |
| `docs/plans/NNN-*.md` | *What we are building next* | Temporary; retires when the work lands |

Plus the product itself — `plugin/` (`skills/`, `references/`, `schemas/`,
`checks/`, `recipes/`) — which is durable and is what ships.

## There is no scratch directory

Open thinking lives in the conversation. It **graduates** into one of the two
artifacts above, or it dies there.

This is deliberate. A folder of drafts sitting next to the decisions competes with
them: someone reads a rejected opinion as current, and there is nothing in the
file to say otherwise. If an idea is worth keeping, it is worth landing as a rule
or a step in a plan.

## Language

English for anything that ships. The author's language for this repository's own
working documents — `docs/plans/`. The dividing line is whether someone outside
the project reads it.

What the plugin *generates* in a user's project is a separate question: it
follows the language of their conversation.

## One rule per area, with declared scope

Every `RULES_*.md` opens with frontmatter declaring `description` and
`applies_to`. Without `applies_to`, the agent cannot tell which rule to load for
which change, and the index becomes guesswork.

## The quick test

Take any paragraph and ask: *is this a pending item or a rule?* If the answer is
"a bit of each", it will rot, and nobody will know which part is still true.
