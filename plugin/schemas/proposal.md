# Schema — proposal

One failing check becomes one file under
`harness-engineering/proposals/NNNN-<check-id>.md`.

One proposal, one file. A single report holding thirty suggestions rots as a unit
and nobody can accept, reject or close any part of it.

## Shape

```markdown
---
id: 0002
check: cross-context-import
axis: invariants
package: frontend             # only for scope:package checks; omit when repo-scoped
severity: HIGH
status: proposed
generated_at_commit: a3f9c21
plugin_version: 0.1.0
recipe: boundary-test
evidence:
  - src/orders/api/handler.ts:41 -> imports src/catalog/db/repo.ts
  - src/billing/service.ts:12    -> imports src/orders/entity.ts
touches:                      # what ADOPT is allowed to create or change
  create: [ tests/architecture/boundaries.test.ts ]
  modify: [ package.json ]
rejected_reason: null
---

## The problem
Two contexts import each other's internals. Nothing breaks today — which is
exactly why it will keep happening.

## Done criterion
`npm run test:arch` fails when a cross-context import is introduced, and passes
today once the two cases above are fixed.

## If you reject this
Set `status: rejected` and fill `rejected_reason`. It will not be proposed again.
```

## The four fields that make this work

**`status`** + **`rejected_reason`** — the memory of refusal. Without it the
plugin repeats the same advice every run, and running it twice stops being safe.
Safe to re-run is what decides whether a tool enters someone's routine.

**`evidence`** as `file:line` — an opinion without evidence is a hunch. With it,
the reader confirms in ten seconds.

**`generated_at_commit`** — on a later run the evidence is re-checked. If it no
longer holds, the proposal becomes `obsolete` on its own. This is what keeps the
directory from turning into a graveyard.

**`touches`** — declared *before* acceptance. It is the contract: ADOPT may not
write anything outside this list. That turns "trust me" into a mechanical limit.

**`package`** — present only when the failing check is `scope: package`
(`schemas/check.md`). It names the unit the finding belongs to, and `evidence` and
`touches` are rooted there. The same check failing on two packages is two
proposals with two `NNNN`, each naming its own unit — never one merged file.

## States

| Status | Meaning | Set by |
|---|---|---|
| `proposed` | Written, awaiting a decision | advise |
| `accepted` | The user wants it | user |
| `rejected` | The user refused; `rejected_reason` required | user |
| `applied` | ADOPT executed the recipe successfully | adopt |
| `obsolete` | Evidence no longer holds | advise, on a later run |

Only `proposed` and `obsolete` are ever written by the plugin without the user
asking. `accepted` and `rejected` are the user's; `applied` requires an explicit
ADOPT.

## Numbering

`NNNN` is monotonic per repository and never reused, including for rejected and
obsolete proposals. Reusing a number breaks the link between an issue filed
against the plugin and the artifact that caused it.
