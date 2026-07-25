---
description: What ships vs what is workshop — the plugin lives in plugin/, and this repo never runs it on itself
applies_to: "**/*"
---

# The product / workshop boundary

This repository **builds** the plugin. It does not install, load, or run it on
itself. Getting this wrong is the most expensive mistake here — the whole point
of this rule is to keep it impossible to make.

## The one test

Before creating any file, ask: **is this part of the product, or this repo's own
workshop?**

| | Lives in | Ships? |
|---|---|---|
| **Product** — schemas, checks, recipes, references, and the runnable skills / agents / hooks | `plugin/` | yes |
| **Workshop** — how we work, decisions, plans | `docs/` | no |

Nothing that ships lives outside `plugin/`; nothing that is workshop lives inside it.

## Never run the plugin on this repo — except one sanctioned way

The plugin's runnable parts — skills, agents, hooks, recipes — ship from
`plugin/` and are **inert here**: nothing in this repo loads or executes them.
They must never be placed where the running agent would auto-load them — a root
`.claude/skills/`, `.claude/agents/`, a registered git hook, or the equivalent
for any other harness. That would **install the plugin into this repo and run it
on itself**, which is the exact failure this rule prevents.

So a root `.claude/` is not forbidden by itself — it is fine as this repo's own
dev configuration (e.g. a versioned `settings.json` of shared permissions). What
is forbidden is the plugin's *shipped content* living there and being executed
here. The folder was never the problem; putting the product in it and running it
was.

**The one exception:** `docs/rules/RULES_TESTING.md` — a disposable branch,
never merged, installing the plugin for real, writing into a `test/` sandbox
that is never committed. Nothing outside that branch, and nothing but an
approved issue, survives. Everyday work still follows the rule above without
exception; the testing rule exists precisely because it is rare and
controlled, not because the boundary loosened.

## Verification is re-reading, unless you are testing

Day to day, the plugin is not installed here, so you cannot invoke a skill or
run a check from inside this repo. **Verifying your work means re-reading
what you wrote** — against its schema and against this boundary. A recipe or
skill's done criterion is still validated for real only against an external
fixture repository — a different stack, unfamiliar to this repo entirely
(`docs/plans/001-plano-de-implementacao.md`, Fase 5).

The one place real invocation happens at all is the controlled test-branch
flow in `docs/rules/RULES_TESTING.md`, and it dogfoods the pipeline against
this repo itself — a different purpose than fixture validation, not a
replacement for it.
