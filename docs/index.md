# Cloud-Native Infrastructure

## Engineering infrastructure for enterprise scale

A practical architecture practice exploring how to design, govern, operate, and evolve cloud infrastructure across products, teams, regions, and business domains.

This repository brings together **executive decision frameworks**, **reference architectures**, and **implementation patterns**. It is intended for engineering leaders and practitioners who need to connect business outcomes with sound infrastructure engineering.

<div class="grid cards" markdown>

-   :material-cloud-cog: **Cloud Foundation & Landing Zone**

    ---

    Establish secure, governed cloud foundations while preserving workload-team autonomy.

    [:octicons-arrow-right-24: Explore architecture](reference-architectures/01-cloud-foundation-landing-zone.md)

-   :material-shield-check: **Resilience & Disaster Recovery**

    ---

    Translate business impact, RTO and RPO into tested recovery strategies.

    [:octicons-arrow-right-24: Explore architecture](reference-architectures/02-enterprise-resilience-disaster-recovery.md)

-   :material-lan: **Global Network & Connectivity**

    ---

    Design repeatable, secure connectivity across regions, accounts, data centres and providers.

    [:octicons-arrow-right-24: Explore architecture](reference-architectures/03-global-network-connectivity.md)

-   :material-currency-usd: **Infrastructure Economics & FinOps**

    ---

    Connect cloud expenditure to unit economics, accountability and investment decisions.

    [:octicons-arrow-right-24: Explore architecture](reference-architectures/04-infrastructure-economics-finops.md)

-   :material-chart-line: **Capacity & Scalability Engineering**

    ---

    Build a portfolio-level approach to forecasting, headroom, quotas and performance.

    [:octicons-arrow-right-24: Explore architecture](reference-architectures/05-enterprise-capacity-scalability.md)

-   :material-cloud-sync: **Hybrid Cloud & Infrastructure Strategy**

    ---

    Make deliberate workload-placement, modernization, sovereignty and sourcing decisions.

    [:octicons-arrow-right-24: Explore architecture](reference-architectures/06-hybrid-cloud-infrastructure-strategy.md)

</div>

## How to use this practice

Each reference architecture follows the same decision-led structure:

1. **Business context** — the problem, constraints and desired outcomes.
2. **Decision brief** — the recommended direction and the alternatives considered.
3. **Architecture** — logical building blocks, trust boundaries and failure domains.
4. **Economics and risk** — cost drivers, trade-offs, risks and controls.
5. **Operating model** — ownership, governance, service expectations and measures.
6. **Implementation path** — stages, validation gates and reusable engineering artifacts.

## Two complementary perspectives

| Executive perspective | Engineering perspective |
|---|---|
| Business alignment and investment rationale | Deployable architecture and infrastructure as code |
| Risk appetite and resilience objectives | Failure testing, recovery procedures and runbooks |
| Governance and organizational ownership | Policy, automation and operational controls |
| Unit economics and financial accountability | Cost allocation, telemetry and optimization |
| Strategic roadmap and sourcing choices | Migration patterns and technical validation |

## Scope and boundaries

This repository focuses on the **cloud infrastructure substrate**: cloud foundations, accounts, network topology, connectivity, storage, resilience, capacity, cost governance and hybrid infrastructure strategy.

It does not attempt to replace the companion platform-engineering work for Kubernetes scheduling, internal developer platforms, multi-tenant admission, or GitOps application delivery.

## Status and use

The architectures are reference designs, not claims that every pattern is deployed or production-certified. Scenario values and decision criteria should be adapted to each organization's business impact analysis, regulatory obligations, cloud-provider capabilities and cost model.

Implementation examples will be added incrementally. A diagram or decision brief is not a substitute for workload-specific security review, load testing, disaster-recovery exercises or production approval.
