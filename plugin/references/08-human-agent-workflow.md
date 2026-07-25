---
description: Human-agent workflow — autonomy levels, safety nets, portability across harnesses
axis: workflow
---

# Axis 8 — Human-agent workflow

> "Humans steer. Agents execute."
> — Lopopolo, "Harness engineering" (OpenAI, 2026-02-11)

## The three levels of autonomy

Each level **assumes the previous one is solid**. Skipping a step does not go
faster — it just moves the cost into debugging.

**Level 1 — Assisted**
Human writes the task in natural language → agent executes and opens a PR → human
reviews and merges.
*Requires:* an index (axis 1) and a quality gate (axis 5).

**Level 2 — Agent-reviewed**
Author agent → CI → reviewer agent → auto-merge if approved. The human only
reviews what the reviewer agent rejects or escalates.
*Requires:* mechanical invariants (axis 4). Without them the reviewer agent has
only opinion — and an agent's opinion about an agent's code converges on "looks
great".

**Level 3 — Autonomous**
Agent detects the bug → reproduces it → records evidence → implements → validates
against logs and metrics → opens a PR → responds to feedback → merges. The human
is called for product decisions and complex trade-offs.
*Requires:* local observability (axis 2) and anti-entropy (axis 7). Without
observability, the agent cannot **prove to itself** that it fixed anything.

What moves up a level is not the model — it is the environment.

## Safety nets: obligation vs. mechanism

Different harnesses have different mechanisms. One runs hooks automatically;
another runs nothing. An agent that never loaded a rule **does not know it
exists** — and will conclude nothing was required of it.

The fix is to declare the **obligation** separately from the **mechanism**, in the
index:

```markdown
## Safety nets you have to run yourself

| Obligation | How your harness may do it | What **you** do |
|---|---|---|
| **Never commit a forbidden file** | a hook runs the guard before every commit | Run it yourself: `<runtime> scripts/hooks/check-staged-files`. Do not reimplement the list — call the script. |
| **Know the branch before editing** | a hook prints branch/status each prompt | `git branch --show-current && git status --short` |
| **Quality gate before commit** | project rule | `make all` |
| **Run the right battery** | a test subagent | See Battery Selection in `RULES_TESTING.md` |
| **Repeatable workflow** | a Skill tool loads the workflow file | You have no Skill tool. Open the file and follow it as a written procedure. |
```

The line that closes the section: *"harness-specific settings and MCP config
describe **that harness's** environment, not yours — ignore them."*

Anything that must hold regardless of harness does not belong in this table at
all: it belongs at the git tier (axis 5), where every agent and every human trips
over it.

## Portability across harnesses

### First: pick the source of truth

When a repo has two or more config files (`.claude/`, `AGENTS.md`, `.cursor/`,
`.codex/`, `.github/copilot-instructions.md`), **do not** replicate the rules into
each — that is N truths that will diverge. **One** file is the source; the others
become thin pointers to it.

The source is the file of the agent that arrived first. The mechanics of the
choice and the pointer format are in `01-repo-structure.md`; this section is about
**keeping the mirrors alive without rot**.

### Mirror roles without duplicating rules

A repository with two harnesses keeps role definitions — backend, frontend,
review, testing, orchestrator — in the shape each harness expects.

- **Role instruction is content; format is packaging.** Write the content once;
  the per-harness copy carries only the frontmatter that harness requires.
- **A durable rule never goes into a role file** — it lives in `docs/rules/`, and
  the role *points*. That way the mirror duplicates routing, never rules.
- **What cannot be mirrored** (automatic hooks, a Skill tool) becomes **a line in
  the safety nets table** — explicit obligation, manual mechanism.

### Bringing a hook to a second harness

You never rewrite it. A hook is **one script** plus **N thin registrations**.
Making it available elsewhere means adding a registration that calls the same
script.

If the moment that hook fires on does not exist in the other harness, the answer
is usually not to port it — it is to **move it down to the git tier**, where the
question disappears.

## Harness permissions

If the harness supports a command allowlist, configure it. It gives the agent what
it needs without opening the whole system:

```json
{
  "permissions": {
    "allow": [
      "Bash(git *)",
      "Bash(make *)",
      "Bash(docker compose *)",
      "Bash(npm run *)"
    ]
  }
}
```

A good allowlist **eliminates the permission prompt on the happy path** — and the
permission prompt is what breaks a Level 3 loop.

## What does not change

Agents do not replace product decisions, prioritisation, or judging whether the
work was worth doing. The engineer's role changes — from the person who types to
the person who designs the environment, defines the done criterion and judges the
result. It does not disappear.
