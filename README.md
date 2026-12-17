# Formal Planning (Claude Code skill)

Plan a non-trivial feature or fix before writing code, and keep an append-only
decision ledger through delivery.

The skill makes the agent:

- write a resumable plan (problem, outcome, scope, acceptance criteria, steps
  with verification, rollout, rollback, risks) as a Markdown file in the repo;
- record every material decision with a recommended option, alternatives,
  trade-offs and provenance: `answered` only when a human decided, `assumed`
  when the agent did;
- refine the plan through four lenses (outcome, system, delivery,
  contradiction) until two consecutive cycles come back clean;
- refuse to start implementation until the plan is `ready`;
- pause affected steps when a new decision appears mid-implementation;
- require the human to type `I have read decisions D-1 to D-N` before merge.

No scripts, no tracker or VCS-host dependency. If a repository ships its own
planning skill or process, the skill defers to it.

## Install

Personal (every project):

```sh
git clone https://github.com/dnachavez/formal-planning-skill ~/.claude/skills/formal-planning-skill
```

Project-scoped:

```sh
git clone https://github.com/dnachavez/formal-planning-skill .claude/skills/formal-planning-skill
```

Invoke with `/formal-planning-skill`, or let Claude pick it up from the
description when a task needs planning.

## Files

- `SKILL.md` — the skill.
- `evals.json` — prompts the skill should trigger on, with expected behaviour.
