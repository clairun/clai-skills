---
name: "Plan"
description: "Use to turn a goal into reviewable units and track substantial work across runs."
---
# Plan

Draft a written plan before work with several deliverables or multiple workers. Skip it for one self-contained change.
Check claims about the existing system against its source. Propose answers before asking questions.

## Write one roadmap

State the goal, smallest useful first release and technical design. Mark assumptions. Make each hard constraint checkable.
Link each unit to relevant examples and constraints in a specification readers can open. Otherwise record them in the roadmap.
Reuse decisions the user has made, including those in chat. Keep proposals separate. Open choices block only the units that depend on them.
Include what must never happen, which data leaves the system and who receives it, even if the answer is none.
Name who merges, releases and publishes. Record decisions and their owners, open questions, risks and unverified claims.

Use one list in build order. Give each unit an owner and an acceptance check. Review each unit separately.

- A **deliverable** is one visible behavior small enough to review in one sitting and release without later work.
  Specify where and how to exercise it for real and what success looks like.
- A **dependency** enables a deliverable without visible behavior of its own. If visible, make it a deliverable.
  List each dependency under its first consumer and build it immediately before that consumer. Skip unused dependencies.
  Check that it protects existing behavior and supplies exactly what the consumer needs.
- Give substantial algorithms such as parsers their own unit.

Start implementation once the user approves the plan, explicitly confirms the data assumption and the first unit has no blocking questions.
Ask for any missing decision. Settle visible behavior before each unit and include its hard constraints in assignments.
Exercise each deliverable for real before the next, even with passing tests. Keep the system working after each step.
When a decision changes, update the specification and its examples if present, then the roadmap and affected units before handoff.
If the source cannot be edited, record the correction in the roadmap and flag what it supersedes. Reopen review of changed behavior.

## Keep a ledger when work spans runs, subsystems or handoffs

Resume existing entries. Skip routine one-off edits, conversation, read-only investigations and memory updates.
Start tracking if the work grows. Report missing write access. Keep reusable lessons separate from project state.

Read or create `.work-ledger/index.md`. Match the request to its entry or create the next `NNN-short-slug`.
Index by ID, title, status and updated date. Log newly found unrelated work as separate `open` entries and work only on the requested one.
Keep one entry `in-progress`. Before switching, record the stopping point and return the prior entry to `open`.

Under `.work-ledger/<id>/` keep these files.

- `scope.md` records goal, boundaries and exclusions.
- `plan.md` holds the roadmap or steps and checks for a single change.
- `state.md` records dated progress, blockers and next steps. Update it and the index after each run.
- Append consequential choices and pivots to `decisions.md` with reason, alternative, evidence and result.
- At validation, record commands, observations, outcomes, review evidence and proof links in `validation.md`.

Mark `completed` only after recording validation. Use `closed` with a reason for abandoned or superseded work.
