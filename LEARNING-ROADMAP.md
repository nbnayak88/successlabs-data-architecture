# SuccessLabs Data Architecture 84 — Living enterprise lab

Launch the [interactive dashboard](https://nbnayak88.github.io/successlabs-data-architecture/).

## Learning architecture

- **Learn:** 120-minute executive discovery across the 13 publicly listed IBM certificate topics. This is not an official completion tracker. Finish required graded labs, assessments and capstone on [Coursera](https://www.coursera.org/professional-certificates/ibm-data-architect).
- **Apply:** Begin with a source inventory and synthetic export of learner, enrollment, membership and attendance data; confirm source ownership, permissions and retention before production ingestion.
- **Architect:** Design canonical identifiers, logical/physical models, integration contracts, data quality tests, lineage and the founder intelligence model.
- **Simulate:** Nine BPMN visual labs model source capture, validation, human decision, rework and controlled release.
- **Teach:** 84 stream-specific proposed data products mapped to the canonical Learning Township catalog (7 × 12), with 11 GICS sectors and 20 SuperLabs as blueprint parameters. The resulting 18,480 combinations are potential learning variants, not completed content.
- **Scale:** Pilot Learner 360, then extend to other Agentic series based on evidence.

## Implementation phases and exit criteria

| Phase | Evidence | Exit criteria |
|---|---|---|
| Today | Course mapping, data inventory draft, learner ER model | Identify gaps and choose first pilot |
| Days 1–7 | Source register, keys, synthetic SQL tests | Data owners and approved export method identified |
| Days 8–14 | Ingestion and quality prototype | Duplicate/missing keys quarantined; counts reconcile |
| Days 15–30 | Data contracts, lineage, access matrix, recovery runbook | Human governance review; sample restore verified |
| Days 31–60 | 84 architecture series blueprints | Flagship labs peer-reviewed |
| Days 61–90 | Sector pilots and commercial plan | Learner feedback and business value measured |

## Data platform decisions

Use CSV, SQLite/DuckDB and Python first. Adopt PostgreSQL when collaboration and operational access warrant it. Only introduce event streaming, distributed compute or a lakehouse when measured volume/latency/operational needs justify the cost. GitHub Pages hosts synthetic and architectural material only. No credentials, real personal records, private URLs or transaction data belong in this public repository. The platform names in the labs are proposed examples, not evidence of connected production systems.

## Current assets

- [Dashboard source](index.html)
- [Learning data and nine scenario definitions](data.js)
- [Canonical stream catalog](catalog.json)
- [Simulation engine](app.js)
- [Existing Syniti go/no-go](Advanced%20Data%20Migration%20and%20Management%20by%20Syniti/go-no-go/index.html)
- [Existing SAP data learning](learning/sap-successfactors/master-vs-transactional-data.md)
- [Warehouse, Lake, Lakehouse, Mesh and Fabric made simple](learning/data-paradigms/index.html): plain-language explainers, six-domain examples, comparison table, Data Architect Quest game and a BPMN-style flow simulation ([live page](https://nbnayak88.github.io/successlabs-data-architecture/learning/data-paradigms/))

The BPMN diagrams are illustrative single-pool models. Human reviewers select approve/rework; no calls to production systems are made. Vendor icons may require network access and platform text remains visible. 
