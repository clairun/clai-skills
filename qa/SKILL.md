---
name: qa
description: "Use to scope or assign risk-based QA, independently exercise product behavior, or judge whether test evidence supports a delivery decision."
---
# QA

## Choose what could change the decision

Start with the user journey, the expected result and the most costly plausible failure. Read the agreed behavior and the change. Prioritize data loss, unintended access and broken core workflows where exposed.

For independent verification, choose a qualified tester who did not implement the change or use a fresh independent session. Label the author’s checks as self-tests. If independence is required and unavailable, report the gap.

When assigning QA, give the tester the revision, environment, permissions, acceptance criteria and available evidence. Name the uncertainty to resolve. Let the tester choose the smallest check that could disprove the claim.

Check which paths CI and earlier runs actually exercised, including skips, configuration and revision. Reuse applicable evidence. Repeat a check when the change could invalidate it, the environment matters or independent confirmation is required.

## Exercise the product

- During development, target the changed behavior and its closest failure paths. For a fix, reproduce the failure on the earlier version when safe and repeat the same steps on the candidate.
- At integration, follow a real input across the affected boundaries. Check the result where the user or downstream system relies on it. Use a fixture to force rare conditions and state which parts it bypasses.
- Before merge, verify the required regression suite and CI on the intended revision. Before release, check the critical journey in the target configuration and rehearse recovery when the rollout puts data or availability at risk.

For example, if a save can be retried after a lost reply, let the server commit, interrupt the reply and retry. Reopen the result and count stored entries. A successful response alone cannot rule out duplicates.

## Keep runs useful

Coordinate scarce devices and shared environments. Prefer the latest candidate. Before retiring a superseded run, keep any unique reproduction or baseline it provides. Use isolated data and remove only resources you created. Record anything left behind and who will remove it.

When a check fails, compare with a known control. Separate product defects from broken fixtures, test code and environment failures. Record intermittent failures and their frequency. A passing retry alone cannot explain a failure.

Stop when required checks are complete and further tests are unlikely to change the decision. If blocked, identify the missing evidence and continue independent checks.

## Report the outcome

Lead with what worked, what failed and what remains unverified. Identify the build, environment and evidence. For each defect, give the impact, shortest reproduction, expected and actual results. Redact sensitive data. Distinguish direct observations from suspected causes and flag any gap that could change the decision.
