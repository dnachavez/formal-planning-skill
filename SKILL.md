---
name: formal-planning-skill
description: Formalise a non-trivial feature or fix before implementation, and keep an append-only decision ledger through delivery. Use in any repository before writing code or creating branches when the work has multiple reasonable designs, user-visible behaviour, security/data/failure choices, integrations, rollout risk, or more than one implementation step. Also use when a new decision appears mid-implementation. Tiny atomic changes may skip only with a recorded reason. If the repository ships its own formal-planning skill, use that one instead.
---

# Formal planning (portable)

Produce a durable plan another session can resume with no chat history. The plan
and its decision ledger live in one Markdown file committed to the repository.

If the repository has its own planning skill, process doc or tooling (for
example a project-level `formal-planning` skill, a `docs/plans/` convention, or a
planning CLI), follow that instead and stop here.

## Where the plan lives

- Path: `docs/plans/<issue-or-slug>.md`. Use the repo's existing plans folder if
  one exists (`plans/`, `tasks/`, `docs/rfcs/`, …).
- Commit it on its own branch (`<slug>-planning`) or as the first commit of the
  work, following the repo's branch conventions. Keep plan edits out of code
  commits so plan amendments never force a restack.
- If the project uses an issue tracker, link the plan from the issue and mirror
  each decision there when the repo's conventions expect it. Never put secrets
  or personal data in the plan or the tracker.

## Plan file template

```markdown
# Plan: <title>

Status: drafting | refining | ready | delivery-complete
Issue: <link or none>
Content revision: 1

## Problem
## Intended outcome
## Scope / non-goals
## Constraints
## Acceptance criteria
- AC-1 …
## Steps
1. <step> — verification: <tests/checks that prove this step alone>
## Rollout
## Rollback
## Risks

## Decision ledger (append-only)
### D-1 <plain question>
- Phase: initial | ongoing
- Status: open | answered (<who>) | assumed | delegated (<to whom, by whom>) | deferred | reopened
- Route: human | engineering
- Blocking: yes/no — affects steps <n>, ACs <n>
- Recommended: …
- Alternatives: … (rejected because …)
- Trade-offs / blast radius: …
- Resolution: <answer, date, provenance>

## Refinement log
| Cycle | Content rev | Outcome | System | Delivery | Contradiction |
```

Never rewrite or delete a ledger entry. To change one, append a new entry or a
dated resolution line that supersedes it, and say which.

## Initial planning

1. Resolve the task's issue if the project uses a tracker. If none exists and
   the project expects one, propose creating it.
2. Read the code paths involved before writing the plan. Fill every template
   section: problem, outcome, scope/non-goals, constraints, acceptance criteria,
   ordered steps, verification per step, rollout, rollback, risks.
3. Discover material decisions across: outcome, data/security, authorization,
   integrations, failure/retry/concurrency, compatibility, delivery, testing,
   observability, rollout, rollback, and step boundaries.
4. Form every decision fully: plain question, recommended option, at least one
   alternative, trade-offs, blast radius, affected steps, route, blocking flag.
   A budget on how many questions go to a human never permits an unrecorded
   choice.

Routing:

- **Human-routed** (user-visible behaviour, product/pricing, promises to users,
  irreversible data or security choices): append it as `open`, commit the plan,
  and only then ask. Ask about three per feature at most; rank the rest and
  settle them yourself as `assumed`.
- **Engineering-routed**: record it already resolved as `assumed`, with the
  rejected alternative and why the default is safe.
- Never mark anything `answered` that a human did not decide. `assumed` is a
  different fact, not a softer `answered`.
- A deferral must name the deferred scope, owner, who authorised it, the reopen
  trigger, and why the remaining plan is still coherent. "Decide later" is not a
  deferral.

## Refine until ready

Run full cycles of four lenses against the current content revision:

1. **Outcome** — does the plan deliver what was asked, no more? Every AC maps
   to a step.
2. **System** — every caller, writer, data flow, failure and concurrency path
   the change touches is accounted for.
3. **Delivery** — steps are discrete, independently testable, ordered; rollout
   and rollback are owned and workable.
4. **Contradiction** — ledger and plan prose agree; no step depends on an open
   decision it isn't blocked on.

A pass that changes the plan or adds a decision bumps the content revision and
restarts the count. Log each cycle in the refinement log.

Ready only when the latest two complete cycles are clean and:

- no initial decision is open;
- every acceptance criterion maps to the plan;
- every step has verification;
- rollout and rollback are owned and coherent;
- ledger and prose do not contradict each other.

Then set `Status: ready`, commit, and tell the user. **Do not write
implementation code or cut implementation branches before this.**

## Ongoing decisions

If implementation exposes a new fork:

1. pause every affected step;
2. append an `ongoing` decision naming the exact affected steps;
3. commit it as `open` before asking a human, or record an engineering choice
   as `assumed`;
4. update the plan's consequences and commit;
5. resume only once nothing the affected steps depend on is open.

Before final delivery there must be zero open decisions. Set
`Status: delivery-complete` and commit.

## The read line before merge

At the end of planning, paste every decision into chat with the line:
`I have read decisions D-1 to D-N`.

Before the work merges to the main branch, the human types that line. Check it
covers every current decision; if one was added or reopened since, say which
and ask again. Copy what they typed word for word into the merge PR
description, marked as typed by them. Never write it yourself: "go ahead" or
"merge it" is not the line. A decision can be delegated; reading it cannot.

If they disagree with a decision, ask whether to reopen planning. Yes: append a
`reopened` entry with their reason, set `Status: refining`, block the affected
steps, and ask for the read line again before merge. No: record the objection
and continue. Never argue them out of it.

## Tiny atomic escape

Skip only for one obvious, reversible edit with no material fork and no
multi-step delivery. Record the skip reason in the PR (and issue, if any). If a
second reasonable design shows up, use this skill after all.
