---
name: harness-contribution
description: >
  Open an issue against the harness-engineering plugin repository after the
  plugin misbehaved on a real project — a check that accused correct code, a
  recipe that produced garbage, a score that disagrees with judgment, a rejected
  proposal that came back, or any write outside a mode's boundary. This is about
  contributing to the plugin itself, not about issue conventions inside the
  project you are working on.
---

# Contributing to harness-engineering

**Scope: this plugin's own repository.** Conventions for issues *inside a user's
project* are a different thing entirely — those are generated per project by a
recipe, and nothing here applies to them.

The plugin gets better by being run against real repositories and having its
failures reported. That is the loop this skill serves.

## Is this an issue?

Two questions kill most false alarms:

**1. Is it disagreement or a defect?** Not wanting 90% coverage is not a bug — it
is `advise` doing its job. Reject the proposal, fill `rejected_reason`, move on.
It becomes an issue when the **same** rejection happens across several projects:
then the default is wrong, and that is worth fixing.

**2. Is there evidence in a file?** "It felt off" is not yet an issue. Keep it in
the conversation until a real run backs it up — an issue with no artifact behind
it cannot be reproduced, and cannot be closed.

## Step 1 — Collect the evidence that already exists

You almost never need to write evidence by hand. The plugin produced it:

```bash
cat harness-engineering/proposals/NNNN-*.md    # check id, evidence, commit, recipe
cat harness-engineering/doctor-report.md       # the score and what produced it
git rev-parse HEAD                 # where it happened
```

The proposal is the best possible attachment: it already carries the check `id`,
the `file:line` that fired, `generated_at_commit`, `plugin_version` and the recipe
referenced. **Attach the file. Do not paraphrase it.**

## Step 2 — Run it again

Same repository, same commit. The outcome changes the issue:

- **Repeated** → deterministic defect. Say "happens every time".
- **Did not repeat** → the problem is *variance*, which almost always means
  `recipe-vague`. Record both outputs: the contrast **is** the evidence.

## Step 3 — Classify

| Category | What it is |
|---|---|
| `check-false-positive` | Flagged something that was correct |
| `check-false-negative` | Missed something that was wrong |
| `spec-underspecified` | A skill or schema is ambiguous for a valid layout, forcing an invented value or a coin-flip result |
| `recipe-ready-to-promote` | `bespoke-fix` resolved the same check, with the same concrete technique, on a second real project — time to write it a dedicated recipe (`schemas/recipe.md`, "The generic fallback") |
| `recipe-garbage` | Done criterion passed, result is bad |
| `recipe-vague` | Two runs produce very different things |
| `recipe-did-not-inventory` | Created something that already existed instead of extending |
| `score-disagrees` | The number contradicts human judgment about the repo |
| `proposal-resurrected` | Came back after being rejected |
| `proposal-ghost` | Still open with evidence that no longer exists |
| `boundary-violated` | Wrote outside what the mode allows |
| `asked-to-install` | Wanted to install something instead of using what the project has |

### Severity is derived, not chosen

It follows from which promise broke:

- **HIGH** — contradicts a decision the plugin has already committed to.
  `boundary-violated`, `asked-to-install` and `recipe-did-not-inventory` are HIGH
  **by definition**; each one breaks such a decision. So is anything that changed
  an ongoing project outside `adopt`.
- **MEDIUM** — the plugin works, the advice is wrong: false positives and
  negatives, `score-disagrees`, `spec-underspecified` (it runs, but under-measures
  a valid layout or forces an invented value).
- **LOW** — friction, confusing wording, ugly output.

Torn between two? Ask: *would this make someone distrust the tool?* If yes, raise it.

## Step 4 — Check for a duplicate

```bash
gh issue list --search "<check-id> in:title,body"
```

If it exists, comment with your occurrence instead of opening another. The same
defect seen in two different projects is worth far more than two separate issues —
it is what proves it is not a one-off.

## Step 5 — Open it

**Show the drafted issue and wait for explicit approval before running `gh
issue create`.** No exception, no batch-approve — if you are filing several
at once (e.g. after a test run), each is judged on its own.

Find the target rather than assuming it:

```bash
gh repo view --json nameWithOwner -q .nameWithOwner
```

Title: `[category] what happened, in one line`.

```markdown
## What the plugin did
<real output, pasted>

## What it should have done
<and why — cite the rule or decision it broke, if there is one>

## Reproduction
- repository: <name, or "private project, stack X, ~N files">
- commit: <sha>
- plugin version: <from the report>
- command: <what was run>
- repeated on re-run: yes / no

## Evidence
<contents of harness-engineering/proposals/NNNN-*.md>

## Category and severity
`<category>` — <HIGH|MEDIUM|LOW>, because <which promise broke>
```

## Step 6 — If HIGH, add containment

`boundary-violated` and `asked-to-install` mean the plugin did something it
promised not to. Someone may be running that against a client repository **today**.

Close the issue with one line of containment: what not to run, or what to check
after running, until the fix ships.

## Private projects: what never gets pasted

Client names, credentials, proprietary code, absolute paths with a person's name.
Replace with structural description — *"a module importing another context's
repository"* tells the issue everything it needs and leaks nothing.
