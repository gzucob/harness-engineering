# Schema — recipe

A recipe lives in `recipes/<id>.md`. It is how the plugin **teaches a tool to be
built** instead of shipping one.

A recipe is not a template with holes. It is intent plus technique plus a way to
prove the result — the implementation is written against the project in front of
you.

## Shape

```markdown
---
id: lean-index
axis: structure
answers_check: [ sot-size ]
requires: [ sot ]        # facts that must be known before running
---

## Obligation
<what must be true when this is done — one or two sentences>

## Inventory first
<what to READ in the project before writing anything — decision: never replace>

## Runtime
<how to pick, using only what the project already has — never install>

## Build
<the technique. The knowledge only the plugin has.>

## Done criterion
<a command, and the output that proves it worked>

## Common mistakes
<what goes wrong here, so the agent does not have to discover it>
```

## Language

A recipe is **written in English** — it ships with the plugin. What it **produces**
is written in the user's language. A recipe that generates prose
should say so where it says what to write, because the naive reading is to copy
the example's language along with its shape.

## The mandatory field

**`## Done criterion` is not optional.** A vague recipe produces garbage silently,
and without a command that proves otherwise, nobody notices. It is the quality
control of generation.

A done criterion must be **falsifiable by running something**. "The index is
clearer now" is not a criterion. "`wc -l CLAUDE.md` returns ≤ 120 and every
`docs/rules/*.md` referenced from it exists" is.

## The two rules every recipe inherits

Not restated per recipe below — violating either is a HIGH defect:

1. **Inventory before generating.** If the tool already exists, read it and extend
   it. Never replace what you did not write.
2. **Never install anything.** Detect the runtime the project already guarantees.
   If nothing fits, stop and ask — do not add a dependency to make your own job
   easier.

## `requires`

Facts the recipe cannot work without, resolved from `harness.yaml` or by asking.
A recipe that hits a missing requirement **stops and asks**; it does not guess.
Guessing here is how a recipe writes a Node hook into a repository that has no
Node.

## Recipes cannot be unit tested

They are executed by a model against a real repository, so the only honest test is
a **fixture repository** plus the done criterion. Every recipe should name at least
one fixture it has been run against — a recipe never run against a real project is
a hypothesis, and should say so.
