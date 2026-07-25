# Default architecture template

The repo owner's default starting proposal for Section 3 of harness-cookme,
used instead of reasoning about architecture/principles from scratch. Apply
the gating rules below against the stack, the project description, and the
candidate domain list drafted earlier in Section 3. Every rule ends in one
of three states: **included as-is**, **included reworded**, or **explicitly
not applicable** (state the reason — never drop silently).

## Universal bundle — always included, no gating

- Test-Driven Development (TDD) is mandatory.
- Automated tests are mandatory: unit, integration, e2e, and linters.
- A CI/CD pipeline is mandatory.
- Minimum test coverage: 80%.

## Domain-complexity bundle — all four together, or none

- Modular Monolith.
- DDD Lite + Bounded Context.
- Inter-module communication only via events, including boundary/contract
  tests between modules.
- Zero coupling between modules/bounded contexts.

**Gate:** from the candidate domains/modules list drafted earlier in
Section 3, count the entries tagged as a genuine **business domain** (a
real business capability the project's users/stakeholders would recognize
— e.g. billing, catalog, scheduling, patient records) as opposed to a
**technical layer or cross-cutting concern** (auth infrastructure, the API
layer, generic CRUD around a single entity type, logging/telemetry).

- **2 or more business-domain entries → gate fires.** Include all four
  rules, applied to the actual candidate domains: each business domain
  becomes a bounded context; the architecture note describes a Modular
  Monolith with those bounded contexts; the enforcement rules (events-only,
  boundary/contract tests, zero coupling) apply between them.
- **0 or 1 business-domain entries → gate does not fire.** Mark all four
  explicitly not applicable ("fewer than 2 distinct business domains
  identified"). Fall back to a plausible layering approach for the stack
  from general knowledge for the architecture note (same as before this
  template existed).
- Don't force a project into 2+ domains just to satisfy the gate — a
  single-purpose CLI tool, script, or library described as doing one thing
  stays at 0–1 by design.

## OOP-paradigm bundle — always included, wording depends on the gate

- Getters and setters are forbidden.
- Rich entities — anti-anemic domain model.

**Gate:** does the stack's predominant paradigm for domain/business logic
use a class construct with encapsulated (private) fields, where
getter/setter methods are idiomatic vocabulary?

- **Class-based/encapsulated stacks (literal wording, as two separate
  rules):** Java, Kotlin, C#/.NET, PHP, Ruby, Python, Swift, C++, and
  TypeScript/JavaScript when the description indicates class-based domain
  modeling.
- **Non-OOP/data-oriented stacks (reworded, collapsed into one belief):**
  Go, Rust, Elixir, Erlang, Haskell, Clojure, plain functional-style
  JavaScript/TypeScript, SQL-only/dbt pipelines, shell/CLI scripts,
  infrastructure-as-code, static site generators.
- **Reworded form** (same intent, paradigm-neutral vocabulary): "Business
  logic and validation stay co-located with the data structure they
  operate on — not scattered into generic, passive-data/CRUD layers that
  treat data as a bag of fields with no behavior attached, and not exposed
  through indiscriminate accessor functions."
- **Stack not on either list, or genuinely ambiguous from the two answers:**
  don't silently guess — state which classification is being applied and
  why as a visible, flagged part of the proposal, so the single feedback
  round can correct it if wrong.

If the gate falls to the non-OOP branch, read
`references/non-oop-entity-examples.md` for 3 concrete per-language-family
examples (Go, Rust, functional) to ground the proposal — don't invent
others beyond those.

## Persistence-gated rule — included or explicitly not applicable

- Mandatory migrations for every schema change.

**Gate:** does the project own a persistent, schema'd datastore whose
schema evolves over the project's life?

- **Applies (include as-is)** if the stack or description names a database
  engine (Postgres, MySQL, MongoDB, SQLite, DynamoDB, etc.) or an
  ORM/query builder (Prisma, TypeORM, SQLAlchemy, ActiveRecord, Entity
  Framework, Diesel, GORM, etc.), or the description involves persisting
  structured business data across sessions/users (e.g. a SaaS app, an
  inventory system, a CRM).
- **Does not apply (mark explicitly not applicable, state why)** for a CLI
  tool or script with no persisted state beyond perhaps a local config
  file, a static site generator, a library/SDK with no backend, a data
  pipeline that only reads/writes files or calls external APIs it doesn't
  own the schema of, or a stateless service.
- **Ambiguous:** same as the OOP gate — surface the classification
  explicitly rather than silently picking.

## Routing once confirmed (for Section 5)

Paths below are relative to wherever Section 5 is writing this run — the
real `docs/` or `harness-engineering/proposed-docs/`; the mapping is the same
either way.

- **`.../architecture/ARCHITECTURE.md`:** Modular Monolith + DDD
  Lite/Bounded Context layering (domain-complexity bundle), if it fired.
- **`.../design/core-beliefs.md`:** TDD (universal); rich entities /
  anti-anemic domain model, in whichever wording the OOP gate selected
  (the reworded, non-OOP form always lands here, never in
  golden-principles.md, since it isn't reducible to a single mechanical
  check).
- **`.../principles/golden-principles.md`:** automated tests required,
  CI/CD pipeline, minimum coverage 80% (universal); events-only
  inter-module communication + boundary/contract tests, zero coupling
  (domain-complexity bundle, if it fired); getters/setters forbidden —
  literal wording only, if the OOP gate fired; mandatory migrations
  (persistence gate, if it fired).
