# 02. Resilience & Disaster Recovery

A decision-led approach to service availability and recovery across failure domains, availability zones and regions.

## Architecture
- [Detailed design](design.md)

## Design focus
- Business impact, service tiers, RTO and RPO.
- Multi-AZ and multi-region topology choices.
- Backup, restore, replication, failover and failback.
- Dependency mapping, operational readiness and recovery testing.
- Cost, consistency and complexity trade-offs.

## Executive decision

**What level of resilience should the business buy for each service, and how do we prove that recovery works?**

Adopt service-tiered resilience. Make multi-AZ availability the normal production baseline where supported, and select regional recovery patterns using business impact, recovery objectives, data characteristics, regulatory requirements and total cost. Treat recovery as an exercised operational capability, not a diagram or a replication setting.

## Business scenario

An enterprise operates customer-facing and internal services with different business impacts. A regional outage, data corruption, identity-provider failure or loss of a shared dependency could affect multiple products. A single recovery pattern is unlikely to be economically or operationally appropriate for every service.

## Decision brief

1. Define service criticality with business owners, not infrastructure teams alone.
2. Establish approved RTO and RPO for each service and its dependencies.
3. Design for common infrastructure failures within a region before paying for regional duplication.
4. Protect against logical corruption and operator error in addition to infrastructure failure.
5. Exercise failover, recovery and failback with evidence and accountable owners.

## Recovery patterns

| Pattern | Typical fit | Cost and complexity | Important limitation |
|---|---|---|---|
| Backup and restore | Lower-criticality workloads | Lowest steady-state footprint | Longer recovery; restore throughput must be proven |
| Pilot light | Workloads with moderate recovery needs | Core data/services retained in a recovery region | Infrastructure still needs orchestration and scale-up |
| Warm standby | Important services with tighter RTO | Reduced-capacity environment running continuously | Requires data and configuration consistency |
| Active-active | Strict latency/availability needs with suitable application design | Highest complexity and operating cost | Conflict resolution, data consistency and split-brain risks |

RTO is the target time to restore a service. RPO is the maximum tolerable data-loss window. Neither should be selected solely from what a cloud service can technically deliver.

## Logical architecture

~~~mermaid
flowchart LR
    USERS["Users and Channels"] --> DNS["Global DNS / Traffic Management"]
    DNS --> PRI["Primary Region"]
    DNS -. controlled failover .-> DR["Recovery Region"]
    subgraph P["Primary Region"]
      PRI --> PAZ["Multi-AZ Service"]
      PAZ --> DATA["Primary Data Services"]
      PAZ --> BKP["Backup and Snapshot Pipeline"]
    end
    subgraph R["Recovery Region"]
      DR --> RAZ["Recovery Service Capacity"]
      DR --> RDATA["Replicated / Restorable Data"]
    end
    BKP --> VAULT["Protected Backup Vault"]
    VAULT --> RDATA
    RDATA --> DR
~~~

## What must be recoverable

A recovery plan should include more than application compute:

- Identity, authorization and break-glass access.
- DNS, certificates, secrets and key-management dependencies.
- Network routes, firewall rules, private endpoints and external connectivity.
- Data stores, queues, object storage and backup catalogs.
- Container images, package repositories and infrastructure-as-code state.
- Observability, alert routing, incident coordination and customer communications.
- Third-party services and contractual recovery dependencies.

## Data protection decisions

Replication improves availability but can replicate accidental deletion, malicious changes or corruption. Pair replication with independently protected backups, retention controls and restore testing. Define consistency requirements and recovery order for databases, object stores, queues and dependent services.

## Operating model

| Activity | Accountable owner | Evidence |
|---|---|---|
| Business impact analysis | Business/service owner | Approved service tier and impact assessment |
| RTO/RPO approval | Business owner with technology risk | Signed recovery objectives |
| Recovery architecture | Service and infrastructure architects | ADR and dependency map |
| Backup protection | Data/service owner and cloud platform | Backup policy and immutability evidence |
| DR exercise | Service owner and SRE/operations | Exercise report, actual RTO/RPO and actions |
| Exception acceptance | Designated risk owner | Time-bound risk acceptance |

## Measures of effectiveness

- Actual recovery time and data-loss window versus approved targets.
- Percentage of tiered services with current, tested recovery plans.
- Backup restore success rate and age of last successful restore test.
- Recovery dependency coverage.
- Time to detect, declare and coordinate a regional incident.
- Number of unresolved findings from recovery exercises.

## Implementation path

1. Inventory services and map technical and business dependencies.
2. Run business impact analysis and agree service tiers, RTO and RPO.
3. Select patterns per tier and document cost/risk trade-offs.
4. Automate backup, recovery-region foundations and failover steps.
5. Test isolated component recovery, then full service recovery.
6. Run regular game days and track corrective actions to closure.

## Evidence to add

- [ ] Service-tier and RTO/RPO template.
- [ ] Dependency mapping example.
- [ ] Backup and restore infrastructure-as-code example.
- [ ] Regional failover and failback runbooks.
- [ ] DR exercise report with measured recovery results.

!!! warning "Avoid false confidence"
    A successful backup job is not proof of recoverability. A green replication metric is not proof of application consistency. Only a representative restore or failover exercise provides evidence that the recovery path works.

