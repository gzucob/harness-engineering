---
description: Architectural invariants — layers, custom linters, structural tests, traps
axis: invariants
---

# Axis 4 — Architectural invariants

> "With coding agents, it's an early prerequisite: the constraints are what
> allows speed without decay or architectural drift."
> — Lopopolo, "Harness engineering" (OpenAI, 2026-02-11)

Instead of micromanaging the agent one prompt at a time, **encode the limits**. A
rule that exists only in prose is a suggestion. A rule that breaks the build is an
invariant.

## 1. Declare the layers and the dependency direction

Inside each domain, one direction, no way back:

```
domain → application → infrastructure → entrypoints
```

And between domains: communication **by event only** (or through an explicit
port), never a direct import from one context into another. That is what stops a
modular monolith from turning into a graph where everything pulls everything.

Declare it in `RULES_LAYERS.md`, with `applies_to` in the frontmatter.

## 2. Make the rule mechanical

Prose holds nobody. Two machines:

**A custom linter** — validates the rule no generic linter knows about. Ask the
agent to write it: it knows the rule, and writing a linter is mechanical work.
Examples that pay for themselves:

- forbid cross-imports between bounded contexts
- forbid database queries outside `repositories/`
- forbid public getters on a rich entity
- require structured logging
- cap file size

**A structural test** — a test that reads the import tree and fails when someone
violated a layer. It runs in CI with everything else, no new infrastructure.

The generic name for this is an **architecture fitness function**. The tool
depends on the stack: ArchUnit or Spring Modulith for Java, import-linter for
Python, dependency-cruiser for JS/TS, Deptrac for PHP, Packwerk for Ruby,
NetArchTest for .NET.

## 3. Write the error message **for the agent**

This is the detail that multiplies. Your linter's error message lands directly in
the agent's context — so it should not *accuse*, it should **teach the fix**:

```
BAD:   "ddd-no-getters: violation at Product.ts:14"

GOOD:  "Product.ts:14 — public getter `get name()` on an entity.
        Rich entities expose behaviour, not state.
        Fix: add a domain method with a business name
        (e.g. `renameTo(newName)`), or expose it via a DTO at the edge.
        Rule: docs/rules/RULES_ENTITIES.md"
```

Once encoded, the rule applies **everywhere, forever, for free**. It is the
opposite of repeating the same correction in code review every week.

## 4. Traps — the non-obvious surprises

Layers can be deduced by reading the code. **Traps cannot.** They are constraints
a newcomer — human or agent — breaks at the first opportunity, because nothing in
the code gives them away:

```markdown
## Where the traps are

- **Multi-tenancy** — every query is scoped by `company_id`, enforced at the
  repository layer (`scripts/check_tenant_scoping.py` verifies it). Never return
  cross-tenant data.
- **Queues** — RQ only, never Celery. The workers have non-obvious idempotency
  constraints.
- **Auth** — the local `users` table is a *cache* of the identity Keycloak owns.
  Never write to it directly.
- **Deploy** — production is `linux/arm64` and there is no staging: merging to
  `main` goes straight to production.
- **Immutability** — entities are `frozen`. Use `replace()`, never mutation.
```

Note the shape: each trap **points at the rule** and, where one exists, **at the
script that verifies it**. A trap without verification is just a warning; with
verification it is an invariant.

## A handful of "golden rules"

Few, opinionated, mechanical. For example: "parse, don't validate" (validate at
the edge, type the core), "structured logging is mandatory", "prefer a shared
utility over a copied helper". They are the criteria the agent falls back on when
a situation is not covered by any specific rule — and that is exactly where
entropy gets in (axis 7).
