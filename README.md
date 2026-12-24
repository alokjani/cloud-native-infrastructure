# Cloud-Native Infrastructure

**Enterprise cloud infrastructure strategy, reference architectures, and engineering patterns.**

This repository explores how to design, govern, operate and evolve infrastructure across products, teams, regions and business domains. It combines executive decision frameworks with architecture patterns and implementation evidence.

## Architecture practice

The [documentation site](https://alokjani.github.io/cloud-native-infrastructure/) brings together six decision-led reference architectures:

1. [Cloud Foundation & Landing Zone](docs/reference-architectures/01-cloud-foundation-landing-zone.md)
2. [Enterprise Resilience & Disaster Recovery](docs/reference-architectures/02-enterprise-resilience-disaster-recovery.md)
3. [Global Network & Connectivity Architecture](docs/reference-architectures/03-global-network-connectivity.md)
4. [Infrastructure Economics & FinOps](docs/reference-architectures/04-infrastructure-economics-finops.md)
5. [Enterprise Capacity & Scalability Engineering](docs/reference-architectures/05-enterprise-capacity-scalability.md)
6. [Hybrid Cloud & Infrastructure Strategy](docs/reference-architectures/06-hybrid-cloud-infrastructure-strategy.md)

Each architecture covers business context, decision rationale, logical design, alternatives, economics, risk, operating model, measures and an implementation path.

## Scope and boundaries

- **Owns:** Cloud foundations, account and network topology, connectivity, storage, resilience, capacity, infrastructure economics and hybrid-cloud strategy.
- **Does not own:** Kubernetes scheduling, multi-tenant admission policy, internal developer platform services or GitOps application delivery. Those concerns belong in the companion platform-engineering work.

## Repository layout

- `docs/reference-architectures/` — six enterprise infrastructure reference architectures.
- `docs/executive-playbooks/` — leadership decision and governance frameworks.
- `docs/engineering-patterns/` — implementation standards and reusable pattern backlog.
- `docs/adr/` — architecture decision records.
- `docs/` — published MkDocs Material documentation.
- `.github/workflows/pages.yml` — documentation build and GitHub Pages deployment.

## Run the documentation locally

Requires Python 3.x.

~~~bash
python -m pip install mkdocs-material
mkdocs serve
~~~

Build the site with strict validation:

~~~bash
mkdocs build --strict
~~~

The generated website is written to `site/`.

## GitHub Pages

The site is built and deployed with GitHub Actions when changes reach `main`. Pull requests run the strict documentation build without deploying.

For the first deployment, open **Settings → Pages** in the repository and set the build and deployment source to **GitHub Actions**. The workflow then publishes the site at:

https://alokjani.github.io/cloud-native-infrastructure/

## Status

These are reference designs, not claims that every pattern is deployed or production-certified. Scenario assumptions must be adapted to the organization's business impact analysis, regulatory obligations, provider capabilities and cost model. Executable infrastructure examples and validation evidence will be added incrementally.
