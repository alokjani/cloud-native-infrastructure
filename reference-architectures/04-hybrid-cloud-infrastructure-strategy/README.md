# 04. Hybrid Cloud & Infrastructure Strategy

A framework for placing workloads across public cloud, private cloud and on-premises environments based on business, technical, regulatory and operational constraints.

## Architecture
- [Detailed design](design.md)

## Design focus
- Workload placement and decision criteria.
- Portability versus cloud-native differentiation.
- Identity, network, security and policy control boundaries.
- Data gravity, latency, sovereignty and resilience.
- Lifecycle cost, operating model and exit strategy.

## Executive decision

**Where should workloads run, which capabilities should be sourced or built, and how should the enterprise evolve its infrastructure without creating unnecessary lock-in or migration risk?**

Adopt workload placement as a deliberate portfolio decision. Evaluate business criticality, latency, data residency, security, economics, resilience, skills, ecosystem dependencies and exit costs. Public cloud, private cloud, colocation and managed services can coexist where the operating model makes the boundaries explicit.

## Business scenario

An enterprise operates a mix of legacy applications, modern cloud-native services, regulated data workloads and emerging compute-intensive platforms. It needs to modernize selectively while managing sovereignty, latency, investment constraints, existing contracts and organizational capability.

## Decision brief

There is no universally correct target of 100% public cloud, private cloud or portability. Select the hosting model per workload and revisit it when economics, regulation, technology or business requirements materially change.

## Workload placement framework

| Decision dimension | Questions to ask |
|---|---|
| Business criticality | What is the impact of downtime, degraded performance or data loss? |
| Data and sovereignty | Where may data be stored, processed, backed up and accessed from? |
| Latency and locality | Must the workload be close to users, devices, factories or data sources? |
| Economics | What are the full costs of compute, storage, network, licenses, operations and exit? |
| Elasticity | Is demand variable, bursty, predictable or capacity-constrained? |
| Technology constraints | Are there hardware, software, licensing or dependency constraints? |
| Skills and operations | Can the organization securely operate the chosen environment? |
| Exit and portability | What would it take to move data, workloads and operating processes later? |

## Logical architecture

~~~mermaid
flowchart TB
    PORT["Workload Portfolio and Placement Decisions"] --> GOV["Common Governance, Identity and Risk Controls"]
    GOV --> PUB["Public Cloud"]
    GOV --> PRIV["Private Cloud / Data Centre"]
    GOV --> EDGE["Edge / Local Infrastructure"]
    GOV --> MSP["Managed Services / SaaS"]
    PUB --- CONNECT["Connectivity, DNS and Integration"]
    PRIV --- CONNECT
    EDGE --- CONNECT
    MSP --- CONNECT
    CONNECT --> OBS["Common Inventory, Security and Observability"]
    OBS --> OPS["Shared Operating Model and Service Management"]
~~~

## Build, buy or partner

| Choice | Appropriate when | Watch for |
|---|---|---|
| Build | Capability is differentiating and the organization can sustain it | Long-term ownership, staffing and opportunity cost |
| Buy | Capability is commodity or a mature product meets requirements | Contract terms, integration, data access and exit |
| Partner | Specialized expertise or operating scale is needed | Dependency, accountability boundaries and knowledge transfer |
| Hybrid | Different workloads have materially different needs | Fragmented controls and inconsistent service experience |

Use total cost of ownership rather than infrastructure unit price alone. Include migration, integration, network egress, skills, support, resilience, security, compliance, licensing and exit costs.

## Modernization strategy

Choose a migration approach based on business and technical constraints:

- **Retain:** keep workloads in place when change risk or economics do not justify movement.
- **Retire:** remove capabilities that no longer serve a business need.
- **Rehost:** move with limited changes when speed is the primary driver.
- **Replatform:** adopt managed or standardized services with controlled changes.
- **Refactor:** redesign when business value justifies deeper change.
- **Replace:** move to a product or SaaS capability when it is strategically and economically sound.

Avoid treating migration completion as modernization success. Define the target operating model, security posture, service ownership and measurable outcome before moving the workload.

## Governance and operating model

- Maintain a workload placement register with rationale, owner, review date and key constraints.
- Establish common minimum controls for identity, vulnerability management, logging, backup, incident response and asset inventory.
- Assign service accountability across internal teams, providers and partners.
- Define data movement, cross-environment connectivity and exit requirements in contracts and architecture.
- Review placements when workload demand, regulation, vendor terms or technology constraints change.

## Measures of effectiveness

- Percentage of workloads with an approved placement decision and accountable owner.
- Migration outcomes against business case, schedule and risk assumptions.
- Full lifecycle cost and service quality by hosting model.
- Number of unsupported or end-of-life workloads.
- Recovery and security-control coverage across environments.
- Time and cost estimated to exit a critical provider or service.

## Implementation path

1. Build a workload and dependency inventory with business owners.
2. Classify workloads by criticality, data constraints and technical characteristics.
3. Define placement principles and an approved hosting-model catalogue.
4. Assess current-state cost, risk, contracts, skills and operating maturity.
5. Sequence modernization by business value and dependency readiness.
6. Validate the target controls and operating model before migration waves.
7. Reassess placement decisions as demand and constraints evolve.

## Evidence to add

- [ ] Workload placement scorecard.
- [ ] Build/buy/partner decision template.
- [ ] Total-cost-of-ownership model including exit costs.
- [ ] Modernization wave plan and dependency map.
- [ ] Cross-environment security and operations control matrix.

!!! note "Strategy is a portfolio decision"
    A hybrid estate is not automatically a strategy. It becomes a strategy when each placement has a reason, an owner, a support model, measurable outcomes and an explicit path for review or exit.

