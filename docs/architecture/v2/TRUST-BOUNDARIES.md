# Architecture v2 - Trust boundary crossings

**Document version:** 2.0 (16 December 2026)

## Change history

- v2.0: Adds model call, scoped knowledge retrieval, document ingestion and independent archive under ADR-032/034/035/036/037; explicit flow and verification references.

**Status:** Owner-approved design baseline; not implemented, deployed or security-tested. Project 1 only.


A crossing is a change of authority, not merely a network hop. The external managed model boundary remains distinct even with PrivateLink. No evidence of executed controls is claimed. Class is maximum expected payload. DFD references use the diagram ID plus local F identifiers.

| ID | Crossing | Flow reference | Classification | Required controls | Planned verification | Requirements |
| --- | --- | --- | --- | --- | --- | --- |
| TB01 | External client to ingress/identity | DFD-V2-001 F01–F06; DFD-V2-003 F01–F04 | Restricted | HTTPS, verify signed token and MFA, membership; recovery and rate limits | Invalid/missing claims or MFA; independently show denial | FR-001, FR-023, NFR-001, NFR-002 |
| TB02 | Application to tenant data | DFD-V2-002 F03/F04; DFD-V2-003 F05–F08; DFD-V2-004 F07/F08 | Restricted | Private DB and object access, scoped roles, tenant predicate and composite keys, row policies, generic denials | Cross-tenant guessed IDs, URL, DB/cache and unapproved role denied | FR-002, FR-011, FR-018, NFR-002, NFR-022 |
| TB03 | Application to queue and worker | DFD-V2-004 F03–F06; DFD-V2-005 F03–F07 | Confidential / Restricted | Server-generated tenant/job and source association; bounded retries, idempotency, private quarantine, job role; no token | Forged metadata, duplicate, oversized/invalid upload and DLQ checks | FR-020, FR-026, NFR-009, NFR-028 |
| TB04 | Document source to knowledge ingestion | DFD-V2-005 F08–F12 | Restricted | Option B gate, approved source ownership, quarantine, version, scan, tenant metadata; immutable provenance; revoke stale/deleted vectors | Poisoned/unvalidated source refused; delete/update removes stale chunks | FR-015, FR-021, NFR-027, NFR-028, NFR-032 |
| TB05 | Chat service to tenant knowledge base | DFD-V2-006 F07/F08; DFD-V2-002 F12 | Restricted | Before search enforce trusted tenant predicate and read role; recheck returned source and snippets; no global search fallback | Two tenant queries, forged metadata and revoked source denied | FR-021, NFR-022, NFR-025, NFR-032 |
| TB06 | Chat to authorised read-only tools and records | DFD-V2-006 F09–F13 | Restricted | Caller token or audience-bound delegation, per-tool/object permission, typed allowlist; no SQL, writes, URLs, payment or tool credentials | Attempt foreign invoice, writes, arbitrary SQL/URLs and invalid audience; verify no side effect | FR-025, NFR-002, NFR-030 |
| TB07 | AI zone to Bedrock external managed boundary | DFD-V2-006 F04/F05/F17–F20; DFD-V2-005 F10/F11 | Restricted | London direct model/embedding and independent guardrail calls through private endpoint; scoped task role, approved version, minimal data; deny geographic/global inference profiles; no bearer token | Validate endpoint/model/region and IAM deny, wrong profile, unsafe prompt/reply, absent guardrail, bounded cost | NFR-003, NFR-004, NFR-025, NFR-027, NFR-029, NFR-031, NFR-034 |
| TB08 | AI output and history to tenant | DFD-V2-006 F21–F27 | Restricted | Safe output, citations, reauthorise history and caller, no unchecked streaming; fail closed; redacted logs | Output schema, injection, misinformation, history access and refusal | FR-024, NFR-026, NFR-029, NFR-033 |
| TB09 | Live client and tenant event store | DFD-V2-007 F01–F12 | Confidential / Restricted | Authenticated fetch stream, short session tied to token, server tenant/object, per-event revocation checks, scoped cursor, rate limit; no token URL/store | Foreign subscriptions, forged cursor, role loss, reconnect, replay and quota tests | FR-008, FR-026, NFR-002, NFR-022, NFR-034 |
| TB10 | Workload telemetry to archive | DFD-V2-008; HLD-V2-001 last archive flows | Confidential / Restricted | Separate workload and archive account; scoped delivery prefix/key and no workload read/delete; CloudTrail integrity checking; redacted app logs; independent MFA reader; reconcile failures | Attempt workload archive read/delete/wrong prefix, duplicate failures, invalid key, independent retrieval; audit restore | FR-009, NFR-001, NFR-002, NFR-012, NFR-013, NFR-031 |
| TB11 | Engineering to approved cloud environment | HLD-V2-002 F01–F10 | Internal / Confidential | Plan review, state segregation, CI policies, approved run and separate teardown, regional account guardrails and security parity | Wrong profile/account/state, unauthorised plan change or weakened config blocked | NFR-014, NFR-016, NFR-017, NFR-021, NFR-024 |
