# Schema — check

A check is one entry in the registry under `checks/*.yaml`. It is **data**; the
agent executes it and decides nothing.

## Shape

```yaml
- id: sot-size                    # stable, kebab-case, never reused once retired
  axis: structure                 # structure | legibility | truth | invariants
                                  # | feedback | plans | entropy | workflow
  title: Index stays short enough to read every session
  detect:
    type: file_line_count
    path: "{{sot}}"
    pass_if: "<= 120"
  why: >                          # why this threshold — a number with no reason
    An index the agent reads every session competes with the code for
    context. Past ~120 lines it stops being a map.
  severity: MEDIUM                # HIGH | MEDIUM | LOW — derived, not chosen
  message: >                      # written TO the agent; teaches the fix
    {{path}} is {{actual}} lines; an index routes, it does not teach.
    Fix: move durable rules into docs/rules/*.md and leave a Rules Index
    table pointing at them.
  recipe: lean-index              # required — always resolves to a file: this name
                                   # if it exists in recipes/, else recipes/bespoke-fix.md
                                   # (the generic fallback, schemas/recipe.md)
```

## Detector types

Typed detectors are OS-independent by construction. Prefer them always.

| `type` | Inputs | Returns |
|---|---|---|
| `file_exists` | `path` | pass if the file exists |
| `file_line_count` | `path`, `pass_if` | line count compared to the threshold |
| `file_contains` | `path`, `pattern`, `pass_if` | match count compared to the threshold |
| `glob_count` | `pattern`, `pass_if` | number of matching files |
| `frontmatter_has` | `pattern` (glob), `keys` | pass if every matched file declares every key; `unknown` on zero matches |
| `command` | `run`, `pass_if` | **escape hatch — see below** |

### `pass_if`

A comparison against the detector's numeric or boolean result:
`"<= 120"`, `"> 0"`, `"== 0"`, `"true"`.

### `path` may be a list

`path` accepts a single path, a brace-set (`{a,b,c}`), or a YAML list of
paths/globs. The detector counts matches across every file the combined set
resolves to. Use a list to measure one property across the index and the rule
files it routes to in a single check:

```yaml
  detect:
    type: file_contains
    path:
      - "{{sot}}"
      - "{{rules}}"
    pattern: "..."
    pass_if: "> 0"
```

### `command` is a last resort

It assumes a shell, and `test`, `wc` and `grep` do not exist natively on Windows.
Use it only when no typed detector expresses the check, and keep it to `git`
subcommands — git exists wherever the project already lives.

```yaml
  detect:
    type: command
    run: git config --get core.hooksPath
    pass_if: "!= ''"
```

If you find yourself reaching for `command` twice for the same shape, that is the
signal to add a typed detector to the vocabulary instead.

## Scope — repo or package

```yaml
  scope: package        # repo (default) | package
```

Most checks measure the repository once — `structure`, `truth`, `feedback`, and
the shared parts of `invariants` (the index, the ADR log, CI, `.gitignore`, the
documented traps). A few measure something each **package** owns: its own boundary
tool, its own coverage gate. Those declare `scope: package`.

A `scope: package` check runs **once per package** declared in `harness.yaml`,
with its detector rooted at that package's `path` — globs and paths in `detect`
resolve relative to the package, and `{{package}}` is bound to it. A repo-scoped
check omits `scope` (or sets `repo`); `{{package}}` is not available to it.

This is what keeps a backend and a frontend in one tree from collapsing into one
number. See the doctor skill, Step 3, for how the two tiers score.

## Three results, not two

| Result | Meaning |
|---|---|
| `pass` | The check holds |
| `fail` | The check is violated — `advise` turns this into a proposal |
| `unknown` | The detector could not tell |

**`unknown` is never `fail`.** A missing runtime, an unreadable file, an ambiguous
layout — all `unknown`. A false accusation costs more trust than a miss, and trust
is what makes the tool get used twice.

`unknown` is excluded from the score's denominator and listed separately in the
report, so a repository is never punished for being unmeasurable.

### Zero matches

A glob that matches no files means opposite things to different detectors, and the
detector *type* — not the glob — decides:

- **`frontmatter_has`** (and any "quality of the matched files" detector): its
  result is "do the matched files satisfy the keys?" Over an empty set there is
  nothing to judge, so zero matches is **`unknown`**, never a vacuous `pass`. A
  glob pointed at a directory this repo does not use (`docs/rules/*.md` on a
  `.claude/rules/` project) must not silently pass the check it exists to enforce —
  that inflates the score with a check that measured nothing.
- **`glob_count`**: the count *is* the measurement, so zero is a real value
  compared against `pass_if`. An absence check (`== 0`) passes; a presence check
  (`> 0`) fails. That is the threshold doing its job, not an accident.
- **`file_contains`** over a single missing file is `unknown` (the executor rule:
  an unreadable or absent file is unmeasurable). Over a path that resolves to real
  files, the match count is a real value and `pass_if` decides.

## Variables

`{{sot}}` and `{{rules}}` resolve from the layout (see the doctor skill, Step 1),
never from a path hardcoded in the check:

- `{{sot}}` — the source-of-truth index (`CLAUDE.md`, `.claude/CLAUDE.md`,
  `AGENTS.md`, …).
- `{{rules}}` — the glob of the rule files the index routes to: `.claude/rules/*.md`
  in a Claude Code project, `docs/rules/*.md` in the docs-centric layout. A check
  that hardcodes one layout is blind on the other.
- `{{package}}` — a declared package's `path` from `harness.yaml`. Bound only for
  `scope: package` checks, which the doctor runs once per package.
- `{{other_agent_files}}` — the other known agent-index candidate files that
  exist in the repo (the same enumerated set `no-duplicated-config` matches),
  **excluding** whichever one was bound to `{{sot}}`. Empty when only one agent
  has ever touched the project — and empty resolves to a real `0`, not
  `unknown` (there is nothing that could have diverged).
- `{{adr}}` — the glob of this project's ADR log, if it has one: `docs/adr/*.md`
  (the plugin's own fixed ADR convention, `03-source-of-truth.md` — unlike
  `{{sot}}`/`{{rules}}` this path does not vary by agent). Empty when the project
  keeps no ADR log at all — and empty resolves to a real `0`, not `unknown`, the
  same convention `{{other_agent_files}}` already uses.

`{{path}}` and `{{actual}}` are bound by the detector and available in `message`.
