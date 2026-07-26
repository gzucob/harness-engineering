---
id: git-hook-tier
axis: feedback
answers_check: [ git-hooks-versioned ]
requires: [ sot ]
fixtures: [ docauto ]   # 5-package polyglot monorepo, real project, external fixture
---

## Obligation

Guarantees that must hold for every clone and every human live at the git
level (`core.hooksPath` pointing at a versioned directory), not only inside
one harness's own hook mechanism — a hook only one harness runs is absent
the moment anyone works from another.

## Inventory first

- Check `git config --get core.hooksPath` — if it's already set and points
  at a versioned (tracked) directory, this recipe has nothing to do; don't
  re-point it.
- Look for hook logic that already exists, wherever it currently lives
  (`.git/hooks/` — unversioned, per-machine only; or a harness-specific
  folder such as `.claude/hooks/*.sh`). **An existing script is something to
  relocate and call, never rewrite from scratch** — it already encodes real
  decisions (which files are forbidden, what "staged" means here).
- Check which runtime(s) the project already guarantees (`java`, `node`,
  `python`, plain shell) to decide how the relocated script should be
  invoked.

## Runtime

Whichever runtime the project already has, run as a single source file with
no compile/build step — `java Hook.java`, `node hook.mjs`, `python hook.py`.
Never introduce a runtime the project doesn't already use just to write the
hook.

## Build

1. **Create a versioned directory** (`scripts/git-hooks/`, or match an
   existing `scripts/` convention if one exists) and move the real hook
   logic there — if a script already existed elsewhere, relocate it here
   verbatim first, then adjust only what the new path requires.
2. **Point git at it**: `git config core.hooksPath scripts/git-hooks`. This
   is per-clone config, not a committed file — note in the rules doc that a
   fresh clone must run this once (or wire it into a documented setup step,
   e.g. a `make setup` line, if the project already has one).
3. **One script, N thin registrations.** If a harness-specific hook already
   exists (e.g. a Claude Code hook config), point it at calling the same
   relocated script instead of duplicating its logic — never let two copies
   of "what's forbidden" exist at once.
4. **Document the two-tier split** in `{{rules}}` or `{{sot}}`: the git tier
   is the guarantee (every clone, every human); the harness's own hook, if it
   has one, is fast feedback on top, calling the same script.

## Done criterion

```
1. `git config --get core.hooksPath` returns a non-empty, versioned
   (tracked-in-git) path
2. The script(s) under that path are tracked by git
   (`git ls-files <path>` is non-empty)
3. Any pre-existing hook logic still runs — moved, not deleted or silently
   replaced
```

## Common mistakes

- Writing a brand-new hook script instead of relocating the one that
  already exists — the old one usually encodes project-specific knowledge
  (which files are actually sensitive here) a fresh rewrite won't have.
- Forgetting that `core.hooksPath` is per-clone config, not something a
  committed file achieves by itself — a project with no documented setup
  step silently loses the guarantee on every fresh clone.
- Writing a `.sh` script assuming a POSIX shell on a project that also has
  contributors on Windows with no Git Bash/WSL guaranteed.
