# cloud-native-infrastructure

Foundational cloud substrate patterns covering VPC/networking topology, ingress, storage classes, disaster recovery runbooks, and local/CI emulation (`aws-emulator-local`).

## Scope & Boundaries
- **Owns:** Cloud substrate, network isolation, cross-AZ/region failover trade-offs, storage durability tiers, and fast local/CI testing recipes.
- **Does not own:** Cluster scheduling, multi-tenant admission policy, or GitOps app delivery (see `kubernetes-platform-engineering`).

## Thin-Slice Layout
- `docs/adr/` - Architecture decision records (availability vs. cost, blast radius, regional failover).
- `runbooks/` - DR drills, RTO/RPO verification, and degraded-mode checklists.
- `examples/aws-emulator-local/` - Runnable local/CI emulation setup with explicit fidelity limits.