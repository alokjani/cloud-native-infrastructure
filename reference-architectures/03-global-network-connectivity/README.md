# 03. Global Network & Connectivity

A scalable enterprise network architecture connecting cloud environments, regions, data centres and workloads with explicit trust boundaries and operational ownership.

## Architecture
- [Detailed design](design.md)

## Design focus
- Hub-and-spoke and transit network patterns.
- Segmentation, routing and IP address management.
- DNS, ingress / egress and shared network services.
- Hybrid connectivity and regional connectivity patterns.
- Network observability, resilience and governance.

## Executive decision

**How should an enterprise connect cloud workloads, regions, data centres and external partners without creating an ungoverned mesh or a fragile central hub?**

Use a governed connectivity model with explicit trust zones, address management, DNS, routing ownership and inspection requirements. A hub-and-spoke or cloud-native transit design is often a useful starting point, but it should not become a universal mandate. Regional autonomy, traffic patterns, resilience and data-transfer economics should shape the topology.

## Business scenario

A growing organization has multiple cloud accounts, regions, product environments and on-premises locations. Teams need private connectivity to shared services and selected external dependencies. Network ownership is fragmented, IP ranges overlap, DNS behavior is inconsistent and changes are difficult to audit.

## Decision brief

- Establish an enterprise IP address management process before onboarding more networks.
- Standardize approved connectivity patterns and route ownership.
- Separate environments and sensitive domains through explicit trust zones.
- Centralize visibility and policy where it adds value, while designing for regional failure.
- Treat DNS, certificates, identity and egress as first-class architecture concerns.

## Logical architecture

~~~mermaid
flowchart TB
    DC["Data Centre / Private Cloud"] --> EDGE["Hybrid Connectivity Edge"]
    PARTNER["Partner / External Networks"] --> EDGE
    EDGE --> TRANSIT["Regional Transit / Network Hub"]
    TRANSIT --> INSPECT["Inspection and Egress Controls"]
    TRANSIT --> SHARED["Shared Services"]
    TRANSIT --> A["Workload VPC / VNet A"]
    TRANSIT --> B["Workload VPC / VNet B"]
    TRANSIT --> C["Workload VPC / VNet C"]
    DNS["Central DNS and IPAM"] -. name and address services .-> A
    DNS -. name and address services .-> B
    DNS -. name and address services .-> C
    OBS["Flow Logs and Network Telemetry"] --- TRANSIT
~~~

## Topology choices

| Pattern | Best suited to | Benefits | Trade-offs |
|---|---|---|---|
| Hub-and-spoke | Central policy and shared services | Clear routing and inspection points | Hub capacity and availability need careful design |
| Mesh | Small number of networks with direct traffic needs | Direct paths and fewer transit hops | Route and policy complexity grows quickly |
| Regional transit with global coordination | Large multi-region estates | Regional failure containment and local routing | Requires consistent cross-region governance |
| Provider-native virtual WAN | Environments aligned to managed provider capabilities | Reduced operational burden | Provider-specific behavior and cost model |

## Critical design concerns

### Address management and routing

Maintain authoritative IPAM, reserve ranges for future growth and validate non-overlap before connecting environments. Define route propagation, route filtering, asymmetric-routing handling and ownership of route changes. Document how overlapping legacy ranges will be isolated or translated.

### DNS and service discovery

Define private and public DNS zones, forwarding rules, resolver placement, split-horizon behavior and failure handling. Avoid hidden dependencies on a single resolver or undocumented host-file conventions.

### Egress and inspection

Decide which traffic requires centralized inspection, which can use controlled local egress and which must remain private. Model throughput, connection state, availability, data-transfer cost and operational ownership. Do not route all traffic through a central point by default without measuring the consequences.

### Segmentation and trust

Separate environments and sensitive workloads using routing boundaries, security controls and identity-aware access. Network location alone should not be treated as proof of trust.

## Economics, risk and controls

**Cost drivers:** transit gateways or virtual WAN services, private circuits, VPN, NAT, firewall inspection, cross-AZ and cross-region transfer, DNS queries and duplicated network appliances.

**Key risks:** overlapping address spaces, broad route propagation, asymmetric routing, hub saturation, DNS outages, uncontrolled internet egress and unowned partner connections.

**Controls:** IPAM registration, route policy review, network-flow telemetry, connectivity inventory, firewall rule lifecycle, periodic reachability tests and documented emergency isolation procedures.

## Operating model

| Capability | Network platform team | Workload / application team |
|---|---|---|
| IPAM and address allocation | Owns standards and allocation | Requests and records intended ranges |
| Transit and shared connectivity | Owns shared services and routing baseline | Consumes approved attachment patterns |
| Workload segmentation | Defines guardrails and reusable patterns | Defines application-specific communication needs |
| DNS foundations | Owns shared zones and resolver patterns | Owns application records within delegated zones |
| Network incident response | Leads shared network diagnosis | Provides service impact and application evidence |

## Measures of effectiveness

- Time to onboard a network using an approved pattern.
- Percentage of address space registered and non-overlapping.
- Number of undocumented routes, firewall rules and external connections.
- Network availability and inspection-service availability.
- Cost per connected environment or traffic unit.
- Mean time to isolate a network-level incident.

## Implementation path

1. Inventory networks, IP ranges, routes, DNS zones and external connections.
2. Define trust zones, ownership and approved topology patterns.
3. Establish IPAM, DNS and route governance.
4. Deploy regional transit and inspection patterns with redundant paths.
5. Automate onboarding, policy checks and flow-log collection.
6. Validate reachability, segmentation, failover, throughput and cost.

## Evidence to add

- [ ] IPAM and address-allocation reference.
- [ ] Terraform example for hub, spokes and controlled attachments.
- [ ] DNS forwarding and private-zone pattern.
- [ ] Network policy and route review checklist.
- [ ] Connectivity and regional failover test plan.

