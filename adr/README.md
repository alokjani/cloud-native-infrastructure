# Architecture & Engineering Decision Records

This directory is the repository's decision knowledge base. ADRs capture material decisions, reusable decision policies and their consequences. Reference architectures show how those decisions shape target designs.

## Decision catalogue

The groups below organize records by the kind of decision they support. ADR numbers preserve the order in which records were created. They do not indicate priority.

### 1. Strategic sourcing

Use these records when deciding how to obtain a capability and which external dependencies to accept.

- [ADR 0004: Build, Buy, or Partner](0004-build-buy-or-partner.md)
- [ADR 0007: Vendor Selection](0007-vendor-selection.md)

### 2. Platform architecture

Use these records to evaluate workload location, availability and data durability.

- [ADR 0001: Multi-AZ Default vs. Multi-Region Topology](0001-multi-az-vs-region.md)
- [ADR 0002: Storage Classes, Lifecycle Rules, and Backup Semantics](0002-storage-classes-and-durability.md)
- [ADR 0005: Workload Placement](0005-workload-placement.md)

### 3. Operational engineering

Use these records to guide capacity investment, recovery capability and safe infrastructure change.

- [ADR 0006: Capacity Investment](0006-capacity-investment.md)
- [ADR 0009: Operational Resilience Baseline](0009-operational-resilience-baseline.md)
- [ADR 0010: Infrastructure Change and State Isolation](0010-infrastructure-change-and-state-isolation.md)

### 4. Governance

Use this record to define central guardrails, delegated decisions and exception handling.

- [ADR 0008: Federated Governance and Guardrails](0008-federated-governance-and-guardrails.md)

### 5. Engineering practices

Use this record when choosing the balance between local feedback and validation in real cloud environments.

- [ADR 0003: Local Cloud Emulation vs. Real Cloud Sandboxes](0003-local-emulation-vs-sandbox.md)

## Supporting guidance

These documents support the decision records. They are guidance, not numbered ADRs.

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
