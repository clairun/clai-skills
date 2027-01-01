---
name: "Implement"
description: "Use to change code, test behavior or maintain a guide for exercising the real product."
---
# Implement

## Make a focused change

Read nearby code, callers, tests and run instructions. Follow local naming, error handling and test patterns.
Before replacing a call, inspect its implementation at the installed version. List its effects, including failures and persistence.
Preserve each effect or surface the intended change and its impact. Reuse existing capabilities before adding helpers.
Keep unrelated cleanup out of the diff. Explain what you left out for simplicity.

- Use the language’s idioms, descriptive names and straightforward control flow in both code and tests.
- Before adding an abstraction, identify the concrete problem it solves for today’s callers.
- Validate external input at the boundary. Pass typed values inward without repeating checks.
- Choose data structures and interfaces that make ownership explicit and rule out invalid states and transitions.
- Check retries, duplicate calls and recovery after partial writes. Make failures visible where callers can act.
- Comment only to explain intent, an invariant or an external constraint. Keep it short and close to the code.
  Correct stale comments and avoid repeating rules or referring to temporary files or another repo's line numbers.

## Prove the final behavior

Test the agreed contract, real regressions and explicit boundaries. Someone who never saw earlier drafts should understand each assertion.
Check observable results and side effects. Include cases that would fail if old behavior were lost or the fix were absent.
Run focused checks proportional to risk. Inspect skips and warnings. State what remains for CI or needs access.
Read the full final diff, cut churn and recheck anything affected. Return the revision, behavior changes, checks, results and risks.

## When a reusable verification guide is needed

Use the project's harness. Write actual commands, routes and selectors in the project guide.
Map each important path to its entry point, action and observable success state.

1. Launch an isolated instance and give a readiness signal.
2. Check health, version, dependencies and access before driving it.
3. Perform the user action through the real interface.
4. Capture visible state and external effects. Say where proof is saved.
5. Stop only resources this run started, clean up its data and preserve proof.

Before calling a new guide ready, run all five steps for at least one feature.
On maintenance, compare every mapped path with source and exercise each live.
Record exact prerequisites for unreachable paths and report regressions without weakening checks.
