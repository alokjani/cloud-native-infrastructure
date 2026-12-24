# Engineering Patterns

This section connects the executive architectures to reusable engineering practices and the existing technical foundation in this repository.

## Current foundations

- [Architecture overview](architecture-overview.md) — failure domains, network/VPC baseline and storage durability tiers.
- [Operational model](../governance/operating-model.md) — reference recovery targets, drill cadence and blast-radius guardrails.
- [ADR 0001](../../adr/0001-multi-az-vs-region.md) — multi-AZ default versus multi-region topology.
- [ADR 0002](../../adr/0002-storage-classes-and-durability.md) — storage classes, lifecycle rules and backup semantics.
- [ADR 0003](../../adr/0003-local-emulation-vs-sandbox.md) — local cloud emulation versus real cloud sandboxes.

## Pattern development backlog

The next implementation increments should turn selected reference decisions into testable artifacts:

| Pattern | Expected implementation evidence |
|---|---|
| Cloud foundation | Terraform modules, policy tests and account onboarding workflow |
| Resilience | Backup configuration, restore automation, failover and failback runbooks |
| Global networking | Network modules, IPAM conventions, DNS and reachability tests |
| FinOps | Cost taxonomy, allocation examples and unit-economics model |
| Capacity | Forecast template, quota register and load-test scenarios |
| Hybrid cloud | Workload placement scorecard and cross-environment control matrix |

## Engineering quality bar

A pattern is ready to be called reusable when it has:

- Clear supported use cases and explicit non-goals.
- Versioned inputs, outputs and configuration contracts.
- Security and failure-mode considerations.
- Automated validation or a repeatable test procedure.
- Operational ownership, upgrade and deprecation guidance.
- Cost implications and known limitations.

The goal is not to maximize the number of modules. It is to create a small set of well-understood, well-tested building blocks that make the approved architecture easier to adopt.
