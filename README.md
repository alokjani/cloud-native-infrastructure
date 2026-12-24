# Cloud-Native Infrastructure

**Enterprise cloud infrastructure strategy, reference architectures, and engineering decision records.**

A decision-led infrastructure practice connecting executive choices to reference architectures, operating policies, implementation patterns and reusable engineering evidence.

## Reference architectures

A focused catalogue of five infrastructure domains, from cloud foundations through resilience, connectivity, hybrid strategy and AI infrastructure.

1. [01. Cloud Foundation & Landing Zone](reference-architectures/01-cloud-foundation-landing-zone/README.md)
2. [02. Resilience & Disaster Recovery](reference-architectures/02-resilience-disaster-recovery/README.md)
3. [03. Global Network & Connectivity](reference-architectures/03-global-network-connectivity/README.md)
4. [04. Hybrid Cloud & Infrastructure Strategy](reference-architectures/04-hybrid-cloud-infrastructure-strategy/README.md)
5. [05. AI Infrastructure Substrate](reference-architectures/05-ai-infrastructure-substrate/README.md)

## Decision knowledge

- [Architecture Decision Records](adr/README.md) — decision policies, context, alternatives, consequences and review triggers.
- [Engineering principles](adr/principles.md) — the principles that guide architecture and platform choices.
- [Engineering patterns](adr/engineering-patterns.md) — quality bar and implementation evidence for reusable patterns.
- [Decision record template](templates/decision-brief.md) — a consistent format for evaluating material choices.
- [Architecture review template](templates/architecture-review.md) — review prompts for material designs.

## Delivery and operating practices

- [Executive playbooks](executive-playbooks/README.md)
- [Engineering examples](examples/README.md)
- [Reusable templates](templates/README.md)

## Scope

Cloud foundations, network topology, connectivity, storage, resilience, capacity, infrastructure economics, hybrid cloud and AI infrastructure foundations. Complements platform-engineering work focused on Kubernetes platform services, developer experience, workload orchestration and GitOps delivery.

## Working with the repository

Browse the Markdown files directly on GitHub or clone the repository to read and work with them locally. No documentation site or static-site generator is required.

Reference architectures and decision records are reusable guidance, not claims of production deployment or organization-wide approval. Apply them to a specific environment by recording its business context, constraints, accountable owner and review trigger. Executable examples will state prerequisites, validation steps and limitations.
