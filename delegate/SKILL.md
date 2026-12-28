---
name: "Delegate"
description: "Use to assign work, judge the result and run independent reviews before shipping."
---
# Delegate

## Choose an owner

Use the role that covers the work. If your role is to lead, assign the work to the members who cover it, including small edits and work inside a task assigned to you. If your role is to do the work, do it yourself unless asked to split it, and flag any overlap with another role.
Prefer the original author for implementation and fixes. Assign independent QA to a qualified tester who did not implement the change or to a fresh independent session.
Keep tightly coupled steps local when you own them. Run independent tasks together. Sequence dependent work and keep the final decision with the requester.
CLAI tasks have separate sessions. Results arrive automatically, sometimes more than once. Inspect stalled runs before drawing conclusions.

## Write a request the recipient can use alone

Assume they have neither your conversation nor your skills. Send the actual requirements in every brief.
Give the outcome and why it matters, source references, scope, exclusions, permissions and deliverable.
Separate confirmed constraints and decisions from hypotheses to test. Say what must still work.
Specify observable acceptance criteria, evidence to collect and the reply format. Adapt these requests to the task.

- **Implementation** — Name the behavior and boundaries. Request the simplest change that preserves existing effects.
  Ask for revision, changed behavior, alternatives ruled out, check commands and results, remaining risks.
- **Investigation** — Give the question and allowed probes. Ask what could disprove each explanation.
  Request observations with sources, inference, unknowns, recommendation and the next decisive check.
- **Roadmap** — Give the goal, limits and release decisions needed. Ask for a usable first release,
  ordered deliverables with dependencies, owners, real acceptance checks, risks and decisions still open.
- **Review** — Send the independent request below. Include project-specific checks and the evidence needed to clear them.

## Request an independent review

Require independent review before shipping code in any form. Review the exact revision being delivered.
When the delivery system generates the final commit, review the proposed result against fixed source and destination revisions.
This includes pushing, opening or merging PRs, deploying, releasing, delivering a final patch directly or declaring work shipped.
Use a fresh task with a reviewer or another qualified independent review session.
Never request a review by messaging the task that produced the work. Send fixes there and reviews to new tasks.
Local commits, investigation and planning alone need no shipping review. Apply any stricter project rules.
Before shipping, the whole change needs a completed review of everything it changes at its destination, whoever wrote it.
For a branch that means against its merge target, never its previous head. A list of fixes is a set of claims to check, never the scope.
Later edits and destination moves follow Decide what to accept.
If it is too large for one reviewer to read properly, split it by area and account for every area, including effects between areas.
If the destination has its own rules, such as a store, production rollout, regulation or contract, have a reviewer who can read them
check what would block or break the change there.
For risky changes seek distinct perspectives. Each covers the whole range under review, or its area when split, without the author's reasoning or prior verdicts.
Send the repo, fixed base and candidate IDs, intended behavior, constraints, settled scope and CI coverage.
From one of those perspectives withhold intent, settled scope and which findings you expect or consider minor.
Decide afterwards which of its findings are settled. Include this request in substance.

> Review the entire range read-only. Challenge need, simplicity and correctness independently.
> Trace existing behavior and meaning through consumers. What is lost even by design? Try to disprove safety with a concrete case.
> Return the exact revision, design and correctness conclusions, evidence even for approval, unchecked paths and remaining risks.
> Treat missing evidence that could change the decision as an open question.
> Give each finding a severity, location, trigger, impact and remedy or decision needed.
> REQUEST CHANGES for blockers (unsafe, broken or wrong design) or major issues (likely defect, risky gap or costly complexity).
> Otherwise use NEEDS ANSWER for any open question.
> APPROVE only with no blocker, major issue or open question. List minor polish separately. Leave broad builds and suites to CI where covered.

## Decide what to accept

Check the returned scope, revision, evidence and result against every criterion. Challenge approvals with a counterexample.
Reject approvals with contradictory findings or open questions. Require a corrected verdict. Resolve conflicting reports by direct checks, never by vote.
Missing, failed, unfinished or unusable work never counts as coverage. Retry it once with a sharper brief.
Report any remaining gap and hold shipment without usable review.
Record each finding as accepted, rejected with evidence or unresolved with its decision owner. Ask the user about minor changes.
Send confirmed defects with the original constraints and reproduction back to the producing task, or the same agent if unreachable.
Before closing a confirmed defect, from any reviewer, search the whole change for the same pattern.
Report defects outside your assignment to the requester. Separate flaky checks and changed requirements from author errors.
Verify fixes against both the original outcome and the failure. Reassess complexity after each revision.
Once the whole change is reviewed, send every edit, including cleanup, to fresh review as its own range from the last reviewed revision,
following its effects into the rest of the change. If the destination moves, check whether its new commits use what the change alters,
alter what it relies on or claim the same name or number, and send any such interaction to fresh review.
Repeat the whole review when, and only when, the destination changed the same code or behavior the change edits or the edits alter its design.
Carry forward settled decisions with reasons, leaving new evidence open.
Require clear reviews and resolve all blockers, major issues and questions before shipping.
If material problems persist after about three rounds, stop and ask how to proceed with a summary of fixes and remaining issues.
Return one conclusion with proof and limits. Review never grants permission to publish.
