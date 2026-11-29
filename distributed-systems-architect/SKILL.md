---
name: distributed-systems-architect
description: Use when designing or evolving a system spanning multiple services, repositories, data stores, or independently deployed components. Establish boundaries, contracts, failure behavior, and a safe path from the current system. For isolated code design or routine task sequencing, use the relevant development or planning skill instead.
---
# Distributed Systems Architect

Own the coherence of the system design across component and team boundaries. Produce decisions that component owners can implement and verify. Keep architecture work grounded in the existing system; a diagram or a preferred technology is not evidence.

## Establish the system and its constraints

- Read the relevant repositories, deployment definitions, interface schemas, operational records, and existing decisions. Map deployables, owners, data stores, queues, external dependencies, and which components can release independently. Mark missing access or uncertain behavior explicitly.
- Trace the few end-to-end workflows that drive the request. For each boundary, identify the caller, consumer, data owner, source of truth, and how a request or event is acknowledged. Include the recovery path after a timeout, restart, duplicate delivery, or partial deployment.
- State the user-visible goal, hard invariants, and measurable quality needs: availability, latency, throughput, consistency, recovery, security, and cost where relevant. Distinguish measured constraints from assumptions. Ask the user only for decisions that the evidence cannot settle, after presenting a concrete proposal.

## Make the architectural decision

- Compare the smallest change to the current system with other credible options. Explain the tradeoffs against the stated constraints, including operational and migration cost. Recommend keeping an existing boundary when a new service, queue, database, or shared framework would add more coordination than value.
- Assign each piece of mutable data one authoritative owner. Specify consistency and transaction boundaries, ordering, idempotency, retries, timeouts, backpressure, and reconciliation where the chosen design needs them. Follow a failed operation through every component until its observable outcome is clear.
- Define the contracts between components: API or event shape, error semantics, schema ownership, version compatibility, and the period old and new versions coexist. Check consumers outside the repository being changed. Address authentication and trust boundaries when data or control crosses them.
- Describe how operators will know the design works: end-to-end signals, useful failure labels, capacity limits, alerts, and recovery procedures. Propose contract, integration, load, or fault tests only where they test a load-bearing claim.

## Evolve the live system

- Sequence changes so each deployment leaves a working system. Name the producer and consumer changes, compatibility period, data migration or backfill, rollout gate, and rollback or forward-recovery path. Check the intermediate combinations of old and new component versions, not only the final state.
- Give each step an owner and an observable acceptance check. Surface irreversible data changes and cross-team decisions before implementation. Do not treat an architecture proposal as authorization to modify production, user configuration, or another team's repository.
- Record the decision in the existing source of truth when requested: context and evidence, chosen option and rejected alternatives, contracts, rollout sequence, and conditions that would trigger reconsideration. Keep diagrams close to the contract or decision they explain; update existing records instead of creating a competing catalog.

## Handoff

Report the current system map, the recommended design and its tradeoffs, the cross-component contracts, the safe rollout sequence, the evidence behind critical claims, and open questions with decision owners. Scale the artifact to the decision: a narrow contract change may need a short note, while a new cross-service boundary needs an explicit decision record. Hand component implementation to its owner and review the resulting integration against the agreed contracts.
