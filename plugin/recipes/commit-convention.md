---
id: commit-convention
axis: workflow
answers_check: [ commit-convention-documented ]
requires: [ sot ]
fixtures: [ docauto ]   # 5-package polyglot monorepo, real project, external fixture
---

## Obligation

The commit-message convention this project already follows in practice is
written down where an agent can read it — never a convention invented from
scratch, always the one the git log already shows.

## Inventory first

- Read at least the last 20-30 commits: `git log --oneline -30` (add
  `--no-merges` if merge commits would blur the pattern). Look for a
  recurring shape: a type prefix (`feat`, `fix`, `chore`, `docs`...), a scope
  in parentheses, an imperative subject, a trailing issue/PR reference.
- Check for an enforcement config that already exists (`.commitlintrc*`,
  `.czrc`, `commitlint.config.*`, a `commit-msg` git hook) — if one does, its
  rule **is** the convention; don't infer a second one from the log that
  might contradict it.
- Check whether `{{sot}}` or `{{rules}}` already mentions commits somewhere
  (a partial note, the wrong heading) that this recipe should extend rather
  than duplicate.

## Runtime

None required to document the convention in prose. If the project already
runs a task runner or a hook mechanism that could enforce it mechanically,
that's a bonus Inventory may surface — never a reason to install a new
dependency just for this recipe.

## Build

1. **Name the actual pattern, not a textbook one.** From the log, write the
   literal shape observed (e.g. `<type>(<scope>): <imperative subject>`,
   closing with a PR reference), listing only the types actually seen — not
   the full Conventional Commits spec if this project only uses four of its
   ten types.
2. **Add a "Commit message convention" section.** Extend the closest
   existing section if one already exists; otherwise write a new
   `docs/rules/RULES_COMMITS.md` with `description`/`applies_to` frontmatter
   (`applies_to: "**"` — it governs commits, not a file tree), and point to
   it from `{{sot}}`'s Rules Index if the index has one.
3. **If an enforcement config already existed**, point the new section at it
   as the source of truth, and describe the convention in words on top.
   Never write a second, competing enforcement mechanism.
4. **Never impose a foreign convention.** If the log shows no consistent
   pattern at all, say so plainly in the doc instead of inventing one nobody
   follows — "no consistent convention observed yet; the team should pick
   one" is honest, a fabricated pattern is not.

## Done criterion

```
1. {{rules}} (or {{sot}}) contains a heading matching
   "commit (message|convention|style|format)"
2. The convention described matches at least 8 of the last 10 real commit
   subjects (`git log --oneline -10`) — if it doesn't, the recipe wrote down
   the wrong pattern
```

## Common mistakes

- Writing the full Conventional Commits spec from memory instead of the
  subset this project actually uses.
- Missing an already-configured commitlint/husky setup and writing a second,
  contradicting description.
- Treating one outlier commit as evidence there's no convention, when 90% of
  the log agrees on one.
