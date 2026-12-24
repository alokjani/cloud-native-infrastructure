# 01. Cloud Foundation & Landing Zone

An enterprise cloud foundation that establishes the account and organizational structure, identity, security guardrails, network baseline, shared services and governance required to host workloads safely.

## Architecture
- [Detailed design](design.md)

## Design focus
- Organization and account / subscription structure.
- Identity federation, privileged access and baseline security controls.
- Network foundations, centralized services and connectivity.
- Policy-as-code, provisioning automation and ownership boundaries.
- Adoption roadmap and operating model.

## Executive decision

**How can an enterprise provide secure, repeatable cloud foundations across many teams and accounts without turning the central cloud team into a provisioning bottleneck?**

The recommended pattern is a governed multi-account or multi-subscription foundation with centrally managed identity, security baselines, audit capabilities and shared network services. Workload teams receive standardized, automated environments within clear policy boundaries.

## Business scenario

An organization is expanding cloud adoption across multiple product teams, business units or geographies. Teams need autonomy to deploy and operate workloads, while the enterprise must retain control over identity, security, auditability, network boundaries, data protection and financial accountability.

The design must support growth in account count and workload diversity without relying on manual ticket-based provisioning.

## Decision brief

| Decision area | Recommended direction | Why |
|---|---|---|
| Isolation | Separate accounts/subscriptions by environment, domain or risk boundary | Limits blast radius and clarifies ownership |
| Identity | Federated workforce identity and short-lived workload credentials | Reduces long-lived credential risk |
| Governance | Organization-level policies plus automated preventive and detective controls | Establishes guardrails without centralizing every deployment |
| Audit | Centralized, protected audit and security telemetry | Supports investigation and compliance evidence |
| Networking | Shared connectivity capabilities with explicit workload segmentation | Avoids unmanaged point-to-point networks |
| Provisioning | Versioned landing-zone modules and self-service workflows | Makes compliant onboarding repeatable |

## Logical architecture

~~~mermaid
flowchart TB
    ID["Enterprise Identity Provider"] --> ORG["Cloud Organization / Tenant"]
    ORG --> GOV["Governance and Policy"]
    ORG --> SEC["Security and Audit Accounts"]
    ORG --> NET["Network Services"]
    ORG --> SHARED["Shared Services"]
    GOV --> W1["Workload Account A"]
    GOV --> W2["Workload Account B"]
    GOV --> W3["Workload Account C"]
    NET --- W1
    NET --- W2
    NET --- W3
    SEC --> LOG["Central Audit and Security Telemetry"]
    W1 --> LOG
    W2 --> LOG
    W3 --> LOG
~~~

## Key architecture choices

### Account and environment strategy

Avoid both extremes: one shared account for every workload and an account-per-microservice model with no operating rationale. Define account boundaries using ownership, environment isolation, regulatory scope, blast radius and lifecycle needs.

A typical organization-level structure includes security/audit, network, shared services, sandbox and workload groupings. The exact hierarchy should follow the cloud provider's organization model and the enterprise's ownership structure.

### Guardrails and autonomy

Use policy-as-code and centrally managed controls for non-negotiable requirements such as approved regions, baseline logging, encryption, public exposure restrictions and mandatory security services. Give workload teams delegated permissions to provision approved resources and manage their applications.

Exceptions should be explicit, time-bound, owned and reviewable.

### Provisioning contract

Treat a landing zone as a product. Publish supported account types, network attachment options, identity patterns, baseline controls, service expectations, onboarding steps and decommissioning procedures. Version the underlying modules and communicate breaking changes.

## Alternatives and trade-offs

| Model | Advantages | Limitations |
|---|---|---|
| Single shared account | Low initial setup overhead | Weak isolation, ownership ambiguity and large blast radius |
| Fully centralized provisioning | Strong central control | Slow queues and low team autonomy |
| Federated landing zone with guardrails | Scalable governance and delegated delivery | Requires product ownership, policy automation and lifecycle management |

## Economics, risk and controls

**Cost drivers:** shared network appliances and transit, security tooling, centralized logging, support operations, duplicated baseline services and idle non-production accounts.

**Key risks:** over-segmentation, policy sprawl, excessive central privileges, inconsistent module versions, orphaned accounts and centralized services becoming single points of failure.

**Controls:** automated account inventory, policy conformance reporting, ownership metadata, budget assignment, access reviews, module release management and account closure workflows.

## Operating model

| Capability | Central cloud foundation team | Workload team |
|---|---|---|
| Organization policies | Owns baseline and exceptions | Complies and requests justified exceptions |
| Identity integration | Owns federation patterns | Owns workload/service access within guardrails |
| Network foundations | Owns shared connectivity | Owns approved workload-level configuration |
| Account lifecycle | Provides automated workflow | Supplies owner, purpose, environment and exit date |
| Cost accountability | Provides allocation model and shared-cost reporting | Owns workload consumption and optimization |

## Measures of effectiveness

- Lead time from approved request to usable cloud environment.
- Percentage of accounts meeting baseline policy.
- Percentage of spend attributed to an accountable owner or service.
- Number and age of policy exceptions.
- Unowned or inactive account count.
- Provisioning failure rate and platform support demand.

## Implementation path

1. Define account archetypes, ownership boundaries and mandatory controls.
2. Build the organization hierarchy, identity federation and audit foundation.
3. Deliver network and shared-service patterns with infrastructure as code.
4. Publish a versioned landing-zone interface and automated onboarding workflow.
5. Add continuous conformance, cost allocation and lifecycle automation.
6. Validate isolation, access boundaries, audit completeness and account recovery.

## Evidence to add

- [ ] Organization and account hierarchy diagram for a chosen provider.
- [ ] Terraform modules for account baseline, identity, audit and network attachment.
- [ ] Policy-as-code tests and exception workflow.
- [ ] Example account vending pipeline and teardown process.
- [ ] Threat model and landing-zone conformance report.

!!! warning "Design caveat"
    A landing zone is not secure merely because it has multiple accounts. Identity, network paths, organization policies, service control boundaries, logging access and recovery procedures must be tested together.

