# Architecture & Engineering Decision Records

This directory is the repository's decision knowledge base. It contains durable architecture decisions, reusable decision policies, engineering principles and operating guardrails. The records explain the reasoning behind choices; reference architectures show how those choices can shape a target design.

## Decision records

### Strategic decision frameworks

These records define how to evaluate a recurring class of decision. They do not prescribe a universal answer. Each material initiative should apply the framework to its own context and record the selected option, accountable owner and review trigger.

- [ADR 0001: Multi-AZ Default vs. Multi-Region Topology](0001-multi-az-vs-region.md)
- [ADR 0004: Build, Buy, or Partner](0004-build-buy-or-partner.md)
- [ADR 0005: Workload Placement](0005-workload-placement.md)
- [ADR 0006: Capacity Investment](0006-capacity-investment.md)
- [ADR 0007: Vendor Selection](0007-vendor-selection.md)

### Supporting architecture decisions

- [ADR 0002: Storage Classes, Lifecycle Rules, and Backup Semantics](0002-storage-classes-and-durability.md)
- [ADR 0003: Local Cloud Emulation vs. Real Cloud Sandboxes](0003-local-emulation-vs-sandbox.md)

### Governance and operating policies

- [ADR 0008: Federated Guardrails and Delegated Governance](0008-federated-guardrails-and-delegated-governance.md)
- [ADR 0009: Operational Resilience Baseline](0009-operational-resilience-baseline.md)
- [ADR 0010: Infrastructure Change and State Isolation](0010-infrastructure-change-and-state-isolation.md)

## Supporting guidance

- [Engineering principles](principles.md)
- [Engineering patterns and quality bar](engineering-patterns.md)
- [Decision brief template](../templates/decision-brief.md)
- [Architecture review template](../templates/architecture-review.md)

## When to create or update an ADR

Create or update a record when a decision is material, has meaningful alternatives, creates long-lived consequences, crosses team or platform boundaries, or establishes a reusable policy. Do not create an ADR for routine implementation details.

A useful record captures:

1. Status and decision owner.
2. Business and technical context, including constraints and assumptions.
3. Options considered and evaluation criteria.
4. Decision and rationale.
5. Positive and negative consequences, risks and controls.
6. Review trigger and date or event that would invalidate the decision.

Framework ADRs describe the evaluation method. A project-specific decision brief or ADR records the actual choice made for a particular workload, service or investment.
