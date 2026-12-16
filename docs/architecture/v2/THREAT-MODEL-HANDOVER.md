# Architecture v2 - Threat model handover

**Document version:** 2.0 (16 December 2026)

## Change history

- v2.0: AI path first, new classified flows and trust crossings under ADR-032, ADR-034 to ADR-037; preserves original threat scenarios and requirements.

**Status:** Owner-approved design baseline; not implemented, deployed or security-tested. Project 1 only.

## Review order

Start with [DFD-V2-006](diagrams/previews/dfd-v2-006.png), then ingestion, account boundary and core flows. This is preparation for threat modelling and tests, not a completed assessment.

| Priority | Artefact / attack surface | Required activity and evidence |
| --- | --- | --- |
| 1 | DFD-V2-006; A1–A10, LLM01–LLM10 | Walk each path in [DFD](DFD.md#ai-assistant-risk-mapping); identify assets, actors, trust crossing, preconditions, abuse case and failure path; map OWASP LLM Top 10 and MITRE ATLAS techniques from [AI threat model](../../AI-THREAT-MODEL.md). Verify token/MFA and tenant, prompt/answer guardrails, tenant-filtered retrieval, caller-bound read-only tools, refusal, history and redacted audit. |
| 2 | DFD-V2-007; document ingestion and vector store | Test untrusted document instructions, provenance, forged tenant metadata, revoked documents, deletion/index freshness and no shared retrieval fallback. |
| 3 | DFD-V2-006 and HLD-V2-001; managed model boundary | Confirm regional direct model IDs, guardrail independent assessments, approved versions, minimal context, no raw tokens or secrets, bounded quotas, unavailable model and denied cross-region endpoints. |
| 4 | DFD-V2-003/004; identity, API and approvals | Two synthetic tenants; broken object-level authorisation, staff/role misuse, MFA, stale memberships, negative invoice and self-approval paths, audit evidence. |
| 5 | DFD-V2-005 and DFD-V2-002; jobs, live updates | Malicious upload, replay, retries, forged job metadata, SSE reconnect and foreign cursor, logout/revocation, load and scoped fallback. |
| 6 | DFD-V2-008, HLD-V2-001/002; operations and profiles | Least-privilege IAM/KMS, independent archive and redaction, failed delivery/reconciliation, parity checks, secrets, supply chain and recovery. Verify teardown excludes archive and shared resources. |
| 7 | Traceability and residual risk | Record threat ID, flow, classification, OWASP/ATLAS mapping when applicable, requirement ID, controlled test result, evidence link, owner, priority, acceptance rationale and residual risk. No completed status without evidence. |

## Deliverable gate

Baseline [AI threat model](../../AI-THREAT-MODEL.md) remains authoritative for existing threat IDs. Add new threats at the end, version the document, link findings to requirement IDs and maintain the separate workstream. Do not run a live cloud test or begin AI implementation before the approved core gate and per-run permission.
