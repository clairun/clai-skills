---
name: "Specify"
description: "Use to design a feature with the user, resolve choices about behavior or turn an idea into a testable specification. Skip when behavior is settled and only delivery planning remains."
---
# Specify

Start with a real situation. Who is trying to do what, what happens today and what would improve for them?
Treat a suggested solution as a proposal unless the user has chosen it. Preserve explicit constraints and decisions.
For a small, clear request, a worked example in chat may settle everything.

## Work through the choice together

Check existing behavior and constraints against the product, source or documentation. Distinguish evidence from assumptions.
If feasibility could reverse the recommendation, identify the smallest check and run it when authorized.
Keep unverified capabilities visible in the proposal.

Walk the user through the experience before committing to a design. Show the actual words, inputs and outcomes where they matter.
Compare viable options on the same example, including keeping today's behavior when useful. Recommend the simplest one that solves the problem.
Show what someone gains and what someone else might lose. Try a case where your preferred option fails.

Lead with the decision that changes the most. Explain its consequences and ask only for judgment or facts the user must supply.
Offer defaults for reversible details. Leave unanswered choices open and continue with independent parts.
When an answer changes the design, revisit affected examples and explain what changed.

## Capture what someone can verify

Use the shortest form that preserves the decisions. Update an existing spec when available. Write a standalone document when requested or useful for handoff.

- Define the smallest useful outcome, what remains unchanged and what is deliberately out of scope.
- Trace a realistic example from trigger to observable result. Add the failure or boundary cases that distinguish plausible interpretations.
  For example, if two operations overlap and one ends, what should the user still see?
- Identify who can act, who can observe the result and which information crosses boundaries when relevant.
- Give a check that would catch a plausible wrong implementation. State what must never happen, including during failure or recovery.
- Separate agreed behavior from proposed defaults, unresolved decisions and assumptions. Name who can settle each material gap and what it blocks.

Read the result as a user and as an implementer. Could two teams follow it and produce materially different experiences?
Resolve that ambiguity or surface the choice. Leave implementation details open unless they constrain the outcome.
Link the agreed specification from any delivery plan. Design work alone grants no permission to build or publish.
