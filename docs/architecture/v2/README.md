# SecureFlow AI - Architecture v2

**Document version:** 2.0 (16 December 2026)

## Change history

- v2.0: ADR-031 to ADR-037 detail the existing container, streaming and vector choices, new live updates and archive, AI orchestration and UK regional model candidates. Added classified DFDs, topology, entity catalogue and traceability. No application or cloud changes.

**Status:** Owner-approved design baseline; not implemented, deployed or security-tested. Project 1 only.


## Scope and continuity

Designed for production, deployed on demand for demonstration. No real tenants, payment execution or completed security assessment. Project 2 is outside this architecture.

[Archived v1 index](../v1/README.md) and [immutable v1 handbook](https://github.com/swcloud93/SecureFlow-AI/blob/4fba5579fb7c531e1e4e328e82a56b175ce2e266/docs/PROJECT.md). The company, governance, original FR/NFR/DLD/ADR identifiers and Jira references remain in the [project handbook](../../PROJECT.md). Only the architecture portions of v1 are superseded. Option B remains in force: AI implementation after verified secure core and explicit owner approval.

## Document index

| Document | Purpose |
|---|---|
| [HLD](HLD.md) | Runtime network tiers and requirement-linked component catalogue |
| [DFD](DFD.md) | Levels 0, 1 and 2, classified flows and AI risk mapping |
| [Data catalogue](DATA-CATALOGUE.md) | Entities, classifications, owners, tenant keys and retention |
| [Trust boundaries](TRUST-BOUNDARIES.md) | Crossings, controls and planned checks |
| [Deployment profiles](DEPLOYMENT-PROFILES.md) | Production/demo settings and security parity |
| [ADRs](ADR.md) | Preserved decisions, new decisions and supersession markers |
| [Traceability](TRACEABILITY.md) | FR, NFR, DLD and ADR mappings |
| [Gaps and decisions](GAPS-AND-DECISIONS.md) | Agreed choices and unresolved readiness gates |
| [Threat model handover](THREAT-MODEL-HANDOVER.md) | AI-first verification work |
| [Diagram validation](VALIDATION.md) | Preview/layout checks and limitations |

## Diagrams

| ID | Diagram | Editable source | Preview |
| --- | --- | --- | --- |
| DFD-V2-001 | System context | [draw.io](diagrams/drawio/dfd-v2-001.drawio) | [PNG](diagrams/previews/dfd-v2-001.png) |
| DFD-V2-002 | Logical services and stores | [draw.io](diagrams/drawio/dfd-v2-002.drawio) | [PNG](diagrams/previews/dfd-v2-002.png) |
| DFD-V2-003 | Authentication and tenant isolation | [draw.io](diagrams/drawio/dfd-v2-003.drawio) | [PNG](diagrams/previews/dfd-v2-003.png) |
| DFD-V2-004 | Invoice processing and approval | [draw.io](diagrams/drawio/dfd-v2-004.drawio) | [PNG](diagrams/previews/dfd-v2-004.png) |
| DFD-V2-005 | Document ingestion and knowledge indexing | [draw.io](diagrams/drawio/dfd-v2-005.drawio) | [PNG](diagrams/previews/dfd-v2-005.png) |
| DFD-V2-006 | AI assistant security path | [draw.io](diagrams/drawio/dfd-v2-006.drawio) | [PNG](diagrams/previews/dfd-v2-006.png) |
| DFD-V2-007 | Live updates and connection state | [draw.io](diagrams/drawio/dfd-v2-007.drawio) | [PNG](diagrams/previews/dfd-v2-007.png) |
| DFD-V2-008 | Audit logging and archive | [draw.io](diagrams/drawio/dfd-v2-008.drawio) | [PNG](diagrams/previews/dfd-v2-008.png) |
| HLD-V2-001 | Production runtime and network tiers | [draw.io](diagrams/drawio/hld-v2-001.drawio) | [PNG](diagrams/previews/hld-v2-001.png) |
| HLD-V2-002 | Deployment profiles and security parity | [draw.io](diagrams/drawio/hld-v2-002.drawio) | [PNG](diagrams/previews/hld-v2-002.png) |


All diagrams describe intended design. Full unique flow IDs combine the diagram ID and local F identifier. Red dashed outlines represent trust boundaries, including the separate AWS managed AI and archive boundaries. Stores are logical unless a physical service is named.
