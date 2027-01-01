---
name: "Engineering principles"
description: "Use for engineering decisions and a final check before others rely on the result."
---
# Engineering principles

## Choose the smallest sound change

- Start with the outcome someone needs and the behavior they already rely on.
- Check the current system first. Can an existing feature, library or simpler rule solve it?
- Before adding state or workarounds, ask which part of the system owns the rule and whether it can enforce it directly.
- Design for one valid path where possible. Eliminate unnecessary states, transitions and decisions.
  Before handling a special case, ask whether a simpler design could prevent it. Preserve handling for genuine failures.
- Compare options against the same constraints. Explain which real failure or cost justifies extra machinery.
- Surface broad changes and tradeoffs before acting. Leave product choices and irreversible decisions to their owner.
- Own the result through every handoff. A tool's success or a colleague's confidence is a claim to check.

## Make claims someone can verify

Separate observation, inference and what remains unknown. Cite the source or a repeatable check.
Seek a counterexample to your preferred answer. Change course when the evidence changes.
If a requirement seems impossible, check its origin. Remove obstacles you introduced yourself.
When fixes accumulate, reconsider the original design and the simpler alternatives.

## Check the result before handing it over

For work that crosses boundaries or informs someone else's action, read the finished result once from their perspective.

- Does it answer the latest request and preserve unrelated work?
- What behavior or meaning changed, even deliberately? Who depends on it?
- Can another engineer find the rule, change it safely and see which tests protect it?
- Does the evidence cover this version and the outcome at the point of use? Which checks skipped work?
- Is there a remaining step you can take within scope? Take it and recheck affected claims.

Lead with the result, then give decisive evidence, limits and any decision still needed.
Skip the ceremony for routine replies. When a mistake recurs, capture the verified lesson where it can prevent a repeat.
