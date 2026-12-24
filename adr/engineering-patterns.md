# Engineering Patterns

This guide connects the reference architectures and decision records to reusable implementation practices.

## Current foundations

- [Cloud Foundation & Landing Zone](../reference-architectures/01-cloud-foundation-landing-zone/README.md) — account structure, identity, security guardrails and foundational services.
- [Resilience & Disaster Recovery](../reference-architectures/02-resilience-disaster-recovery/README.md) — availability, recovery objectives, backup and failover.
- [Global Network & Connectivity](../reference-architectures/03-global-network-connectivity/README.md) — topology, segmentation, routing and hybrid connectivity.
- [Hybrid Cloud & Infrastructure Strategy](../reference-architectures/04-hybrid-cloud-infrastructure-strategy/README.md) — workload placement, portability and control boundaries.
- [ADR 0001](0001-multi-az-vs-region.md) — multi-AZ default versus multi-region topology.
- [ADR 0002](0002-storage-classes-and-durability.md) — storage classes, lifecycle rules and backup semantics.
- [ADR 0003](0003-local-emulation-vs-sandbox.md) — local emulation versus real cloud sandboxes.

## Pattern development backlog

| Pattern | Expected implementation evidence |
|---|---|
| Cloud foundation | Terraform modules, policy tests and account onboarding workflow |
| Resilience | Backup configuration, restore automation, failover and failback validation |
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
