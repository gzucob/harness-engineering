---
id: lean-index
axis: structure
answers_check: [ sot-exists, sot-size ]
requires: [ sot ]
fixtures: []          # never run against a real project yet — see "Status"
---

## Status

**Hypothesis.** This recipe has not been executed against a real repository. Until
`fixtures` names one, treat its output as unverified.

## Obligation

The repository has one index that an agent can read at the start of every session
without it competing with the code for context: it **routes**, it does not teach.

## Inventory first

Never overwrite. Read before writing:

- Which agent config files already exist (`CLAUDE.md`, `AGENTS.md`, `.cursorrules`,
  `.github/copilot-instructions.md`). If more than one holds real rules, this
  recipe reduces the extras to pointers — it does not delete them.
- What the existing index already gets right. Purpose, commands and traps that are
  already written are **kept verbatim**; they encode knowledge you do not have.
- Whether `docs/rules/` exists and what is in it.
- The real commands: read `Makefile`, `package.json`, `pom.xml` — do not invent a
  `make test` that does not exist.

## Runtime

None. This recipe writes markdown only.

## Build

**1. Pick the source.** Whichever agent the user actually works in. If a project
already has one config file, that one is the source — do not migrate it.

**2. Move durable rules out, do not delete them.** Anything in the index that
teaches rather than routes moves to `docs/rules/RULES_<AREA>.md`, with frontmatter
declaring `description` and `applies_to`. The index keeps a Rules Index table
pointing at each.

**3. The index holds only these sections.** Anything else is a signal it is
growing back:

| Section | Content |
|---|---|
| STOP block | Read-before-answering obligation, with the "zero tool calls" hole closed |
| Purpose | One or two sentences |
| Start here | The 2–4 files to load first |
| Rules Index | Table: area → file |
| Source of truth | Table: kind of fact → where it lives |
| Commands | Table of real, verified commands |
| What NOT to do | Explicit anti-patterns |
| Traps | Non-obvious constraints |

**4. Reduce the other config files to pointers.** Four to six lines naming the
source and repeating no rule. A pointer never needs updating, which is why there
is no synchronizing hook.

**5. If the source uses harness-specific magic, disarm it for the others.** A
pointer should say so plainly: `@path` in `CLAUDE.md` means auto-loaded by Claude
Code; to any other agent it is a plain path to open.

## Done criterion

```
1. The index is <= 120 lines
2. Every file referenced from the Rules Index exists
3. Every command in the Commands table runs
4. No other config file at the root contains a rule that is not in the source
```

Criterion 3 is the one people skip, and it is the one that matters: an index
listing `make test` in a repository with no Makefile is worse than no index —
the agent trusts it and fails, then stops trusting the file at all.

## Common mistakes

- **Writing the index from scratch** because it is faster than reading the old
  one. The old one holds project knowledge nobody wrote down twice.
- **Moving rules into `.claude/RULES/`.** Rules belong in `docs/rules/` —
  a project born in another agent cannot keep its rules in a vendor directory.
- **Copying rules into every config file** instead of pointing. Copies rot, and
  the stale one is the one that gets read.
- **Padding the index to look complete.** Empty headings with no content cost
  context and teach the agent that the file is decorative.
