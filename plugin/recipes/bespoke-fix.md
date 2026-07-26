---
id: bespoke-fix
axis: any
answers_check: []      # any check whose named recipe does not yet exist in
                        # recipes/ — harness-advise and harness-adopt both
                        # fall back here the same way (schemas/recipe.md)
requires: []           # nothing fixed; Inventory below works out what this
                        # specific check needs from this specific project
fixtures: []            # not applicable — see "Status"
---

## Status

**Permanently generic.** This is not a recipe waiting on its first fixture —
it is the fallback every check without a dedicated recipe uses by default,
and it never "graduates" itself. What graduates is a *named* recipe, written
separately, once the same concrete technique has resolved the same check on
2 or more different real fixture projects (`schemas/recipe.md`, "The generic
fallback"). Until then, treat every run of this recipe as its own one-off —
never assume the last project's answer is this project's answer.

## Obligation

Whatever the triggering check's `why` and `message` describe stops being
true, verified the same way the check itself measures it: its own `detect:`
block, re-run, returns `pass`.

## Inventory first

The only context this recipe starts with is the check that invoked it —
read its `why` and `message` in `plugin/checks/*.yaml` before anything else,
they describe what "good" looks like here. Then, same as every recipe:

- Read what the project already has that's adjacent to this concern, even
  partially or under an unfamiliar name. Never replace what you did not
  write — extend it.
- Read `{{sot}}` and `{{rules}}` for anything already decided here that
  should shape the fix instead of being overridden by it.
- Note the project's actual stack and tooling — this is what the research
  step below is grounded in, not a generic best practice.

## Runtime

Only what the project already guarantees. If the convention this check
points at needs a tool the project doesn't have, **stop and ask** — do not
add a dependency to make this run easier. The same rule every recipe
inherits, with nothing extra for being generic.

## Build

There is no fixed technique to follow — that is the point of this recipe.
Instead:

1. **Research how this is conventionally solved for this project's actual
   stack**, not for stacks in general. Prefer, in order: the project's own
   established tooling (Inventory above), that ecosystem's official
   documentation, the README of the tool the ecosystem has converged on.
   Use web search or a fetch tool if the agent executing this recipe has
   one available; if it does not, say so plainly and ask the human for a
   pointer instead of guessing from memory.
2. **Build the smallest version of that convention that makes the check's
   own `detect:` pass** — not the most complete implementation possible.
   A narrow, correct fix beats a sweeping one that drifts from what the
   project actually needs.
3. **Record what was researched and why this shape was chosen** — in the
   commit or the proposal this recipe is executed from. That record is the
   only thing that lets a human, or a later `harness-contribution` report,
   judge whether this same shape is worth promoting into a named recipe.

## Done criterion

```
The `detect:` block of the check that invoked this recipe (plugin/checks/*.yaml),
re-run, returns `pass`.
```

This is deliberately the same criterion regardless of which check triggered
it — it is what makes a check-agnostic recipe still falsifiable.

## Common mistakes

- **Skipping the research step** and transplanting a pattern from an
  unrelated ecosystem because it's the one the agent remembers best.
- **Treating this run's output as a reusable recipe.** It is one project's
  bespoke answer, not a validated technique — the next project this recipe
  runs against gets its own research pass, not a copy of this one's Build.
- **Over-building.** This recipe's job is to make the check pass honestly,
  not to install the most sophisticated version of the concept.
