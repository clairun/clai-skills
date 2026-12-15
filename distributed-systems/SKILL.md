---
name: "Distributed systems"
description: "Use to design changes across services, repositories or stores and plan a safe rollout."
---
# Distributed systems

## Trace today's system

Read deployment definitions, schemas, operational evidence and prior decisions across relevant repos.
Map independently released components, owners, stores, queues and external dependencies. Mark gaps in access or evidence.
Trace the user paths driving the decision from request to acknowledgment and durable result.
At each boundary name caller, consumer and source of truth. Follow a timeout or restart through recovery to what the user sees.

## Choose the boundary and contract

- State the user outcome and invariants. Separate measured constraints from assumptions about availability, latency,
  throughput, consistency, recovery, security and cost. Propose answers before escalating decisions to their owners.
- Compare the smallest change with credible alternatives, including migration and operating costs.
  Keep existing boundaries unless the benefit of a new service, queue, store or framework justifies coordination.
- Give each mutable fact one authoritative owner. Define transaction boundaries, consistency and concurrent update rules.
  Cover ordering, duplicate delivery, idempotency, retry limits, timeouts, backpressure and reconciliation as needed.
- Specify request or event shape, errors, schema owner, authentication and trust boundaries.
  Check consumers outside the repo. Define how long old and new versions coexist and how they interoperate.
- Trace failures through partial deployment. Name end-to-end signals, useful failure labels, capacity limits,
  alerts and recovery steps. Choose contract, integration, load or fault tests for critical assumptions.

## Hand off a safe sequence

Order producer and consumer changes, migrations and backfills so each deployment works on its own.
Give each step an owner, observable acceptance check, rollout gate and rollback or forward recovery path.
Check intermediate version combinations. Flag irreversible steps and decisions that need agreement across teams.

Scale the record to the decision. Support diagrams and technology choices with evidence.
Return the system map, decision, alternatives, evidence, contracts, sequence and open questions with owners.
If asked to record it, update the existing decision record and keep diagrams beside it. Say when to reconsider.
Route implementation to component owners and verify the integration. A proposal grants no permission to change other systems.
