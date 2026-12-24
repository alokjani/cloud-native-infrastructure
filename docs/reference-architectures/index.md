# Reference Architectures

These six architectures cover recurring enterprise infrastructure decisions. They are intentionally provider-aware but not tied to one cloud provider unless the example explicitly says so.

| # | Architecture | Primary leadership question |
|---|---|---|
| 01 | [Cloud Foundation & Landing Zone](01-cloud-foundation-landing-zone.md) | How do we scale governance and account provisioning without creating a central bottleneck? |
| 02 | [Enterprise Resilience & Disaster Recovery](02-enterprise-resilience-disaster-recovery.md) | Which workloads need which level of resilience, and what is the economically justified recovery strategy? |
| 03 | [Global Network & Connectivity](03-global-network-connectivity.md) | How do we connect teams, workloads and locations securely while controlling complexity and cost? |
| 04 | [Infrastructure Economics & FinOps](04-infrastructure-economics-finops.md) | How do we make infrastructure expenditure visible, attributable and actionable? |
| 05 | [Enterprise Capacity & Scalability Engineering](05-enterprise-capacity-scalability.md) | How do we anticipate demand and protect service performance across a portfolio? |
| 06 | [Hybrid Cloud & Infrastructure Strategy](06-hybrid-cloud-infrastructure-strategy.md) | Where should workloads run, and how should the organization modernize and source infrastructure? |

## Architecture review lens

Use the following questions when reviewing any proposed design:

- Does it solve a defined business problem and support an explicit service tier?
- Are trust boundaries, ownership boundaries and failure domains visible?
- Are availability, recovery, security and performance requirements measurable?
- Are the full lifecycle costs understood, including data transfer, operations and exit?
- Can teams consume the capability through documented interfaces and automation?
- Is there evidence from tests, exercises or operational telemetry?

!!! tip "A decision, not just a diagram"
    Each architecture should be accompanied by a decision brief, an ADR where a consequential choice is made, an operating model, and validation evidence. The diagrams explain the design; the evidence demonstrates that it works.
