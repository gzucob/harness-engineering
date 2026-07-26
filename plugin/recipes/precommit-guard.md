---
id: precommit-guard
axis: feedback
answers_check: [ secrets-not-committable ]
requires: []
fixtures: []          # never run against a real project yet — see "Status"
---

## Status

**Hypothesis.** This recipe has not been executed against a real repository.
Until `fixtures` names one, treat its output as unverified.

## Obligation

A file this project must never publish (a `.env`, a local credential, an
ephemeral artifact) cannot be staged for commit without the guard actively
blocking it — an agent merely told not to commit something will eventually
commit it anyway under enough pressure.

## Inventory first

- Read `.gitignore` for what's already excluded — if `.env`/similar are
  already ignored, that half of the job is done; don't re-add duplicates.
- **Inventory the project's own actual sensitive files** — don't copy a
  generic list from another project. Look for real candidates: `.env*`,
  credential files, anything an `*.example.*` sibling implies has a real,
  non-example counterpart, private keys.
- Check whether a guard script already exists (e.g. under a harness-specific
  hooks folder) — if one does, it already encodes the project's real
  forbidden-file list; extend it, never replace it with a generic one.
- Check whether `git-hook-tier` has already run here (`core.hooksPath` set
  to a versioned directory) — this recipe's guard should be **called by**
  that git-level hook, not stand up a second, separate mechanism.

## Runtime

Whatever runtime `git-hook-tier` already established for this project (or,
if that recipe hasn't run here yet, whichever runtime the project already
guarantees) — plain shell/Python/Node matching what's already in use; never
introduce a new one.

## Build

1. **Ignore first.** Make sure `.gitignore` actually excludes the real
   sensitive files found in Inventory — not just `.env`, whatever this
   project's own inventory turned up.
2. **A guard script that blocks staging them anyway** — `.gitignore` only
   stops *new* untracked files; it does nothing once a file is already
   tracked or force-added. The guard reads the real staged-file list
   (`git diff --cached --name-only`) and fails loudly, naming the offending
   file, if any inventoried pattern matches.
3. **Call it from the git tier**, not a second standalone mechanism — wire
   it into the `core.hooksPath` script from `git-hook-tier` (build that
   recipe first if this project hasn't run it yet; otherwise fall back to
   `.git/hooks/pre-commit` directly, noting it's unversioned until
   `git-hook-tier` runs).
4. **Never reimplement the list per harness.** If a harness-specific hook
   already exists, it should call this same script, not carry its own copy
   of the forbidden-file patterns.

## Done criterion

```
1. .gitignore excludes every real sensitive-file pattern found in Inventory
2. Staging one of those files and running the guard script exits non-zero
   and names the file
3. Staging an unrelated, allowed file and running the guard script exits 0
```

## Common mistakes

- Copying a generic secrets-pattern list instead of the project's own actual
  sensitive files.
- Relying on `.gitignore` alone — it does not stop a file that's already
  tracked or `git add -f`'d.
- Writing the guard as a second, harness-specific script instead of the one
  the git tier calls, so the two silently diverge.
