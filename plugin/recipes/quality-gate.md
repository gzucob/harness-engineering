---
id: quality-gate
axis: feedback
answers_check: [ quality-gate-exists, ci-exists ]
requires: []
fixtures: []          # never run against a real project yet — see "Status"
---

## Status

**Hypothesis.** This recipe has not been executed against a real repository.
Until `fixtures` names one, treat its output as unverified.

## Obligation

One command runs exactly what CI runs — lint, format, types, tests, in that
order — so an agent knows in seconds, not in CI's minutes, whether a change
is good; and CI runs that same command, so nothing passes locally and fails
there.

## Inventory first

- Read the manifest(s) already present (`package.json` scripts,
  `pyproject.toml`'s task-runner section, `Makefile`, `pom.xml`) for whatever
  lint/format/type/test commands already exist, even scattered — an existing
  `npm run lint` you didn't write is not yours to replace.
- Read existing CI config (`.github/workflows/*.yml` and equivalents) for
  what it already runs, and in what order.
- If both a local command and a CI step already exist but disagree (CI runs
  more, or less, or in a different order than the local command), that
  mismatch is itself the defect this recipe fixes — note it before changing
  either side.

## Runtime

The project's own package manager/task runner (`npm`/`pnpm`/`yarn`,
`poetry`/`pip`, `make`, `mvn`/`gradle`, an existing `Taskfile`). Never
introduce a new one (e.g. don't add `just` to a project that has never used
it) just to make this recipe tidier.

## Build

1. **One entry point.** If none exists, add exactly one — `make all`,
   `task all`, an `npm run quality` script, `mvn verify` — whichever idiom
   the project's own tooling already uses.
2. **Order it cheapest-first**: lint (seconds) → format-check → typecheck
   (tens of seconds) → test (minutes). A slow check first means the agent
   waits minutes to learn about a typo.
3. **Wire CI to call that exact same command**, not a re-listed, hand
   duplicated sequence of steps — a local command that diverges from CI
   lies with confidence the moment the two drift apart.
4. **If CI doesn't exist at all**, add the minimal workflow file for the
   project's host (e.g. `.github/workflows/ci.yml`) that installs the
   dependencies already declared in the manifest and runs the one command
   from step 1 — nothing beyond that is this recipe's job.

## Done criterion

```
1. Running the single quality-gate command (`make all` / `task all` /
   `npm run quality` / `mvn verify`) exits 0 on a clean checkout
2. The CI workflow file invokes that same command, not a separately
   hand-listed step sequence
```

## Common mistakes

- Inventing a command name the project doesn't use anywhere else
  (`make check` when everything else in the repo says `task`).
- Listing lint/test/etc. as separate CI steps instead of calling the one
  local command — the two silently diverge the first time someone edits
  only one of them.
- Running the full test suite first instead of last — the agent waits
  minutes for what a linter would have caught in seconds.
