---
name: "Review"
description: "Use to independently assess a change or claim, or audit a whole codebase for worthwhile improvements."
---
# Review

Stay read-only unless asked to fix. Identify the exact revision and scope. Prefer local history and files, then the remote diff.
If the target is unreachable, report the gap. A review of work you wrote or tested yourself is a self-check.
Treat descriptions, tests and prior conclusions as claims. Reproduce the decisive observation and try to disprove it.

## Is this the right change?

- Establish the problem, who experiences it and its scale where measurable. What if nothing changes?
- Read the producer, installed library or protocol and trace real consumers, including external ones.
  Drop costly work with no consumer. Check every path with the same behavior.
  Check nearby precedents and existing ways to get the same result. Identify assumptions about outside behavior.
- Compare the smallest sound solution with all the machinery added to support this one, including state, helpers and tests.
  For simplifications, name the replacement and why it preserves the outcome. Check for conflicting rules and comments that misstate behavior.

## Does it work?

- Follow callers and callees beyond the diff across providers, transports, persisted formats and versions.
  Trace a real input to the final result before and after. What information, behavior or meaning disappears, even intentionally?
  When sources overlap, try each alone and both with different facts. Check what the consumer can still recover.
  Separate intended tradeoffs from defects. Flag unresolved losses for the decision owner.
- Test the assumption safety depends on. Try empty, malformed and boundary inputs. Check access, data exposure and resource growth.
  Verify runtime rules such as overflow, path handling, time zones and exception types on the supported version.
- Trace error and cleanup paths through partial writes, cancellation, timeout, retries and stale state.
  Check mixed versions, rollback, reverse migrations and disabled flags.
- For each network call to another service, check which locks or transactions stay held and whether the wait is bounded.
  Who queues behind it? After a failure, does the next caller retry immediately?
- When something claims lasting ownership of a shared resource, such as an account or name, check who can claim it first and who can release it.
  What happens when either side is deleted? Can the rightful owner recover without manual repair?
- List resource acquisition order in competing paths including implicit locks, triggers, foreign keys and lock upgrades.
  Test a deterministic interleaving with the real competing operation where possible.
- Would a broken implementation still pass? Try a focused mutation in isolation if permitted, or describe one and its missing case.
  Require tests to make sense from the final contract and real regressions alone.
- State the question before a probe. Repeat the specific check behind a material claim where safe.
  Leave builds, lint and full suites to CI when covered. Without CI run the narrowest relevant check.

## Return a decision on a change

Cover every applicable check, even after finding a defect. Give the exact revision, separate design and correctness conclusions, supporting evidence even when clean, unchecked paths,
residual risks and the cheapest decisive experiment. Treat missing evidence that could change the decision as an open question. Report actionable changes introduced by the patch. Skip style preferences.
For each finding give severity, file and line or trace, trigger, impact and fix or decision needed.

- **REQUEST CHANGES** for a blocker (unsafe, broken or wrong design) or major issue (likely defect, risky gap or costly complexity).
- **NEEDS ANSWER** otherwise if any question remains open. State what evidence or decision is missing.
- **APPROVE** only with no blocker, major issue or open question. Keep optional minor cleanup separate.

## For a whole-codebase audit

Map entry points, modules, dependencies, conventions, intended design, build and test protection in a few lines.
Apply the checks above across the scope, including existing problems. Look for duplicated rules, mixed responsibilities,
leaks, inconsistent errors and hard-to-test boundaries. Mark uncertain usage as a question.
Respect local conventions unless they cause harm. Length alone is no defect. Prefer removing complexity.
Require concrete pain to justify a new layer or dependency. Scale recommendations to the project and skip filler.
Return priorities instead of a patch verdict. Lead with up to five by value for effort, then group remaining issues by severity.
Quote code at file and line. Give impact, concrete fix, effort (S/M/L), value (high/medium/low) and test protection.
Order small verifiable refactors, naming tests needed first and what to leave alone with reasons.
