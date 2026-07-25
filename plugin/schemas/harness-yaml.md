# Schema — harness.yaml

The plugin's only config file in the user's project. Lives at
`harness-engineering/harness.yaml`.

Everything under `harness-engineering/` belongs to the plugin and can be deleted to
uninstall. Nothing the project needs lives here — rules, ADRs and hook scripts are
things the plugin *proposes*; the user adopts them into `docs/` and `scripts/`,
where they survive. The plugin itself never writes outside `harness-engineering/`.

## Shape

```yaml
plugin_version: 0.1.0        # which plugin version wrote this — required

sot: CLAUDE.md               # source of truth; whichever agent arrived first
agents: [ claude ]           # agents that have appeared; each has an envelope

mode: advise                 # advise | adopt | bootstrap

model_preference: inherit    # model the harness subagents run on; inherit = follow
                             # the current session. Read the "Why" note below.

packages:                    # 1..N — one entry per unit that owns a toolchain
  - path: .
    stack: python            # scalar: one package, one toolchain
  - path: frontend           # a second stack in the same tree is a second package
    stack: node

gates:
  diff_coverage: 80
  coverage_ratchet: true

preset: null                 # only set by BOOTSTRAP; null on existing projects
```

## Why `plugin_version` is required

Without it there is no migration path. When the registry changes in a later
version, a repository that adopted an earlier one has no way to know what it is
holding — and the only remedy left is asking the user to start over. It costs one
line on day one and a rewrite on day three hundred.

It also makes scores comparable: a number is only meaningful against the registry
version that produced it, so `doctor` prints it.

## Why `packages` is always a list of `n`

A single-package project writes one entry with `path: .`. The shape does not
change when a second unit shows up — and a config schema is the most expensive
thing to change, because every repository that already adopted it is stuck on the
old form.

Two stacks in one tree — a Python backend at `.` and a JS/TS app in `frontend/` —
is the common case, not the exotic one. So `packages` is **n**, and each entry
carries a **scalar** `stack`: one package, one toolchain. A unit with two
toolchains is two packages, never one package with a compound `stack` the schema
does not sanction (`python-fastapi + nextjs` is not a value anything reads).

**Topology is declared, not discovered.** `packages` is the authority; the plugin
never walks the tree matching a hardcoded allowlist of manifests — that is the
anti-pattern it exists to kill, and it drops a legacy or
uncommon stack straight back into a silent single-package fallback. Instead:

- **First run:** build a best guess from cheap, generic signals, fold it into the
  confirmation step the plugin already has ("I found these units — confirm or
  correct"), and persist the answer here.
- **Later runs:** read topology from this file. No re-scan, no re-ask.
- **A new unit later** is a delta, not a re-map: a top-level directory no declared
  package covers gets one question ("`services/legacy/` — is it a package? what
  stack?"), then it is cached here too.

Invariant checks (`scope: package`) run once per entry and score per package;
repo-level checks run once. The doctor rolls both into one overall number. This is
discovery-and-scoring behaviour, not a schema break — `packages` was always a list.

## Why `preset` is null on existing projects

Presets are opinions about how to build software (DDD, rich entities, event-only
communication). They apply to a project being started, where someone is choosing.
On an existing project the plugin measures and advises; it does not retrofit a
philosophy.

## Why `model_preference` lives here

The harness subagents (`harness-orchestrator`, `harness-scanner`, `harness-herald`)
need to know which model to run on for this project. That preference used to be a
marker comment in the top-level agent file (`CLAUDE.md`/`AGENTS.md`). It moved here
because the plugin no longer writes to that file at all — it only *proposes* a
top-level file under `harness-engineering/`, and a preference the plugin has to read
and update on every run cannot live in a file the plugin is forbidden to touch.

`inherit` (the recommended default) follows whatever model drives the current
session and needs no upkeep. Any specific model name/alias the coding agent
recognises is equally valid; the value is stored verbatim and not validated against
a fixed list.

## What is NOT in this file

- **Rules.** They live in `docs/rules/` and belong to the project.
- **Proposal state.** It lives in each proposal's frontmatter, so a proposal stays
  self-contained and can be attached to an issue as-is.
- **The score.** It is generated into `harness-engineering/doctor-report.md`, never
  written by hand.
