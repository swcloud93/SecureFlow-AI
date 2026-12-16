# Architecture v2 - Traceability

**Document version:** 2.0 (16 December 2026)

## Change history

- v2.0: Reconciles every retained requirement, DLD and ADR with v2 artefacts; ADR-031 to ADR-037 appended; no renumbering or Jira changes.

**Status:** Owner-approved design baseline; not implemented, deployed or security-tested. Project 1 only.

## Requirement mapping

Original wording, role and Jira relationships stay authoritative in the [requirements register](../../PROJECT.md#requirements-register). Component IDs refer to the [HLD](HLD.md). Each entry is design trace, not implemented evidence. For generic requirements whose MVP scope is still open, trace is to the original register and QA; do not invent features.

| Requirement | Original requirement | Component / artefact | Evidence status |
| --- | --- | --- | --- |
| FR-001 | User registration and authentication | C02, C04 | HLD component catalogue; original requirement, role and Jira trace retained |
| FR-002 | Role-based access control | C02, C04, C09 | HLD component catalogue; original requirement, role and Jira trace retained |
| FR-003 | User dashboard | C01, C04 | HLD component catalogue; original requirement, role and Jira trace retained |
| FR-004 | AI-powered application functionality | C12, C15 | HLD component catalogue; original requirement, role and Jira trace retained |
| FR-005 | Input and output validation | C04, C07, C12, C16 | HLD component catalogue; original requirement, role and Jira trace retained |
| FR-006 | Security risk identification | C04, C07 | HLD component catalogue; original requirement, role and Jira trace retained |
| FR-007 | Vulnerability reporting | C21, C23, C25 | HLD component catalogue; original requirement, role and Jira trace retained |
| FR-008 | Security notifications and alerts | C10, C11, C19, C21 | HLD component catalogue; original requirement, role and Jira trace retained |
| FR-009 | User activity and audit logging | C19, C20 | HLD component catalogue; original requirement, role and Jira trace retained |
| FR-010 | Administrative controls | C01, C04 | HLD component catalogue; original requirement, role and Jira trace retained |
| FR-011 | Secure data management | C04, C08, C09 | HLD component catalogue; original requirement, role and Jira trace retained |
| FR-012 | Security report generation | C19, C20, C21, C25 | HLD component catalogue; original requirement, role and Jira trace retained |
| FR-013 | External API integrations | C04 | HLD component catalogue; original requirement, role and Jira trace retained |
| FR-014 | Security incident reporting | C19, C20, C21, C25 | HLD component catalogue; original requirement, role and Jira trace retained |
| FR-015 | User data deletion and management | C08, C09, C13, C14 | HLD component catalogue; original requirement, role and Jira trace retained |
| FR-016 | Public company website | C01, C24 | HLD component catalogue; original requirement, role and Jira trace retained |
| FR-017 | Tenant organisation management | C04, C09 | HLD component catalogue; original requirement, role and Jira trace retained |
| FR-018 | Multi-tenant workspaces | C01, C04, C09 | HLD component catalogue; original requirement, role and Jira trace retained |
| FR-019 | Structured workflow data management | C04, C09 | HLD component catalogue; original requirement, role and Jira trace retained |
| FR-020 | Document upload, storage and retrieval | C04, C06, C07, C08, C09 | HLD component catalogue; original requirement, role and Jira trace retained |
| FR-021 | AI-assisted document retrieval | C12, C13, C15 | HLD component catalogue; original requirement, role and Jira trace retained |
| FR-022 | Versioned REST API | C03, C04 | HLD component catalogue; original requirement, role and Jira trace retained |
| FR-023 | Account recovery | C02 | HLD component catalogue; original requirement, role and Jira trace retained |
| FR-024 | Authenticated tenant-scoped conversation UI and history after verified secure core | C12, C13, C14, C15 | HLD component catalogue; original requirement, role and Jira trace retained |
| FR-025 | Caller-scoped allowlisted read-only AI tools for invoices, flags and approval status | C12 | HLD component catalogue; original requirement, role and Jira trace retained |
| FR-026 | Tenant-scoped asynchronous processing status and controlled retries | C04, C06, C07, C09, C10, C11 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-001 | Encryption in transit and at rest | C03, C08, C09, C17, C18, C20, C22 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-002 | Least privilege and secure access | C02, C03, C08, C10, C11, C17, C18, C20, C22 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-003 | Prompt injection protection | C12, C16 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-004 | Sensitive data leakage prevention | C12, C14, C15, C16, C17 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-005 | Human oversight of high-risk AI actions | C12, C26 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-006 | Acceptable application response times | C04, C10 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-007 | Support increasing user demand | C04, C06, C10 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-008 | Service availability targets | C03, C04, C09, C18 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-009 | Graceful handling of system failures | C04, C06, C07, C10, C11 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-010 | Applicable regulatory and privacy obligations | C08, C14, C20, C25 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-011 | Modular, documented and testable code | C04, C22, C23, C24 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-012 | Centralised logging, metrics and monitoring | C19, C20, C21 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-013 | Backup and disaster recovery | C08, C09, C20, C22, C26 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-014 | Dependency and software integrity verification | C05, C23 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-015 | Accessible and intuitive user experience | C01, C24 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-016 | Traceability of engineering and security decisions | C23, C25, C26 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-017 | Mandatory security verification before releases | C05, C17, C22, C23, C24, C26 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-018 | Ongoing vulnerability detection and remediation | C21, C23, C25 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-019 | AI accuracy and output reliability | C12, C15 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-020 | Secure use of Codex and AI-generated code | C23, C26 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-021 | Infrastructure and AI consumption cost efficiency | C15, C18, C22, C24 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-022 | Mandatory multi-tenant data isolation | C02, C04, C08, C09, C10, C11, C13, C17, C18 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-023 | Incident detection and response targets | C19, C20, C21, C25 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-024 | Security verification against threat scenarios | C22, C23, C24, C26 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-025 | Assess direct/indirect prompt injection at input and retrieved context; fail closed on unsafe or unavailable checks | C12, C16 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-026 | Minimise sensitive context and enforce verified tenant/caller scope for chat history | C12, C14 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-027 | Verify AI dependencies, model and embedding provenance and approved versions | C05, C13, C15, C23 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-028 | Validate source provenance, quarantine untrusted uploads and control vector ingestion and updates | C07, C08, C13 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-029 | Guardrail and validate model replies; render safely, no code execution, raw HTML or untrusted tool authority | C12, C16 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-030 | Allow only explicit read-only tools with server-side caller/tenant/object checks; no payment or write tools | C12 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-031 | Keep secrets out of prompts and stored conversation/audit logs; redact content, limit access and retention | C12, C14, C16, C17, C19, C20 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-032 | Require server-enforced tenant filtering, trusted tenant metadata and independently validated retrieved results; no global fallback | C12, C13 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-033 | Evidence-grounded explanations with authorised source references or explicit insufficient evidence; no autonomous financial decisions | C12, C15 | HLD component catalogue; original requirement, role and Jira trace retained |
| NFR-034 | Bound requests, tokens, concurrency, processing time, usage and cost by caller/tenant; graceful refusal | C06, C10, C11, C12, C15 | HLD component catalogue; original requirement, role and Jira trace retained |

## Detailed designs

Existing DLD contracts and their verification criteria are preserved in the [handbook](../../PROJECT.md#detailed-level-designs-dlds).

| DLD | HLD components | v2 artefact |
| --- | --- | --- |
| DLD-001 | C02, C04 | DFD-V2-003 |
| DLD-002 | C02, C04 | DFD-V2-003/004 |
| DLD-003 | C04, C08, C09, C12, C13 | DFD-V2-003/004/006/007 |
| DLD-004 | C04, C07, C09 | DFD-V2-004/005 |
| DLD-005 | C04, C09 | DFD-V2-004 |
| DLD-006 | C07, C08 | DFD-V2-005 |
| DLD-007 | C03, C04 | DFD-V2-003/004 |
| DLD-008 | C12–C16 | DFD-V2-006/007 |
| DLD-009 | C17, C18, C22 | HLD-V2-001/002 |
| DLD-010 | C05, C22, C23 | HLD-V2-002 |
| DLD-011 | C19–C21 | DFD-V2-008 |
| DLD-012 | C26 | Threat model handover |
| DLD-013 | C22, C24, C26 | HLD-V2-002; deployment profiles |
| DLD-014 | C06–C09 | DFD-V2-005 |
| DLD-015 | C12–C16 | DFD-V2-006/007 |
| DLD-016 | C12–C17, C20 | DFD-V2-006/008 |

## Decisions

All 30 original and seven appended IDs are in the [ADR register](ADR.md).

| Decision | Component / artefact | Relationship or status |
| --- | --- | --- |
| ADR-001 | C22, C26 | Operating rule retained; single-account demo assumption superseded by ADR-037 |
| ADR-002 | C01 | Retained; original status unchanged |
| ADR-003 | C04 | Retained; original status unchanged |
| ADR-004 | C02 | Retained; original status unchanged |
| ADR-005 | C09 | Retained; original status unchanged |
| ADR-006 | C08 | Retained; original status unchanged |
| ADR-007 | ADR register; original v1 handbook | Provider retained; refined by ADR-036 |
| ADR-008 | C22, C26 | Retained; original status unchanged |
| ADR-009 | C24 | Retained; original status unchanged |
| ADR-010 | C23, C26 | Retained; original status unchanged |
| ADR-011 | C19, C25 | Retained; original status unchanged |
| ADR-012 | C21, C25 | Retained; original status unchanged |
| ADR-013 | C21, C25 | Retained; original status unchanged |
| ADR-014 | C08, C17 | Retained; original status unchanged |
| ADR-015 | C17 | Retained; original status unchanged |
| ADR-016 | C23 | Retained; original status unchanged |
| ADR-017 | C23 | Retained; original status unchanged |
| ADR-018 | C23 | Retained; original status unchanged |
| ADR-019 | C23 | Retained; original status unchanged |
| ADR-020 | C24 | Retained; original status unchanged |
| ADR-021 | C03, C18, C22 | Retained; refined by ADR-031 and ADR-037 |
| ADR-022 | ADR register; original v1 handbook | Superseded by ADR-031 |
| ADR-023 | C05 | Retained; original status unchanged |
| ADR-024 | C07 | Retained; original status unchanged |
| ADR-025 | C06, C07 | Retained; original status unchanged |
| ADR-026 | ADR register; original v1 handbook | Superseded by ADR-033 |
| ADR-027 | ADR register; original v1 handbook | Superseded by ADR-035 |
| ADR-028 | C16 | Retained; original status unchanged |
| ADR-029 | C03, C18 | Retained; original status unchanged |
| ADR-030 | C03 | Retained; original status unchanged |
| ADR-031 | C04, C12, C18 | Supersedes ADR-022; refines ADR-021. Design approved |
| ADR-032 | C10, C11 | New; design approved, implementation acceptance pending |
| ADR-033 | C06 | Supersedes ADR-026 with same deferral; design approved |
| ADR-034 | C12, C14, C15, C16 | New; design approved; implement only after Option B gate |
| ADR-035 | C09, C11, C13, C14 | Supersedes ADR-027 with same vector choice; design approved |
| ADR-036 | C15, C16, C18 | Refines ADR-007 (provider retained); design candidates approved; deployment verification gate |
| ADR-037 | C17, C19, C20, C22, C25 | Partially supersedes demo account assumption of ADR-001/DLD-013, production-first rule retained; design approved |

## Acceptance

Every ID is accounted for; this is documentation coverage, not proof of acceptance or security test success. Check DLD and requirement acceptance criteria with the responsible roles before implementation. No Jira changes are made.
