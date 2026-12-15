---
name: "Investigate"
description: "Use to answer an open technical question, compare options or find the cause of a failure."
---
# Investigate

## Frame a question you can settle

What decision will the answer change? Identify the relevant version, environment, paths and constraints.
Read the actual inputs, state and errors. Distinguish a requirement from someone's explanation of how it works.
List plausible explanations, including ordinary configuration or expected behavior. Say what would rule each out.

## Choose the smallest decisive check

- Follow a claim to its source, then to the caller or consumer that depends on it.
- Compare alternatives under the same conditions, including keeping the current behavior.
- Vary one input at a time. Use a known case to confirm the probe can detect the difference.
- Record commands, versions and observations. If sources disagree, explain the difference or identify the missing evidence.
- Stay within the investigation's permissions. A recommendation alone gives no authority to make changes.

## For a failure

1. State expected and actual behavior and find a small reproduction.
2. Trace back through boundaries to the first wrong state or missing handling. Instrument gaps when permitted.
3. If the state is valid, handle it where the contract requires. Otherwise correct its producer.
   Check whether a guard, retry or swallowed error merely hides the failure.
4. Look for the same cause in sibling paths, stored data and restarts.
5. When fixing, demonstrate failure before and success after on the real path. If blocked, give the closest check and its limits.

If two attempted fixes share a failed assumption, write it down and test it before another edit.

Report the answer or cause, direct evidence, inferences and unknowns. Compare viable options and tradeoffs.
Give the recommendation or verified fix and the next check that could change the conclusion.
