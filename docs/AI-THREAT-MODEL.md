# SecureFlow AI - AI Threat Model

**Document version:** 1.3 (16 December 2026)

**Change history**
- v1.0 - 16 December 2026: Owner-approved AI design and Option B delivery gate, OWASP 2025 / MITRE ATLAS threat scenarios and traceable security requirements. Design only.
- v1.1 - 16 December 2026: Updated link to the canonical project handbook.
- v1.2 (16 December 2026): Standardised terminology and presentation; preserved all AI trust-boundary flows in a table and linked canonical diagrams. No changes to threats, controls, requirements or verification gates.

- v1.3 (16 December 2026): Link architecture v2 classified AI paths, regional model candidates and threat-model handover (ADR-034 to ADR-037); existing threat IDs and mitigations unchanged.

**Status:** Proposed verification design, not an executed assessment or penetration test. Scope: Project 1, fictional company, synthetic data. No exposed or provisioned AI service. See the [project design](PROJECT.md) and [requirements](REQUIREMENTS.md).

Current design: [v2 AI DFD and risk mapping](architecture/v2/DFD.md#ai-assistant-risk-mapping), [editable AI flow](architecture/v2/diagrams/drawio/dfd-v2-006.drawio), [trust crossings](architecture/v2/TRUST-BOUNDARIES.md) and [AI-first handover](architecture/v2/THREAT-MODEL-HANDOVER.md).

## Assets, entry points and trust boundaries

| Asset | Trust boundary / exposure |
|---|---|
| Verified token, tenant membership, role and session | Untrusted browser/API to server-verified identity and object policy |
| Invoice documents, embeddings, source references, history | Data zone to scoped retrieval in a distinct AI zone |
| Foundation/embedding models, guardrail configuration | Application AI zone to managed Bedrock service via least privilege |
| Read-only tool calls | Model suggestion to validated server-side allowlist, trusted caller context and tenant/object authorisation |
| Redacted conversation logs and security outcomes | AI/application zone to restricted operations boundary |
| Approved model/dependency artefacts and costs | Supply chain / billing boundary; pinned versions and consumption controls |

Primary adversaries: authenticated but unauthorised tenant user, malicious uploaded document author, compromised supplier/document or dependency and abusive automated caller. Entry points include chat input, documents and ingestion, model/tool responses, session APIs, external dependencies and rate/usage limits. Trust no user-provided tenant ID, prompt, retrieved instruction or model output.

## Required AI flow

See the canonical [AI assistant refusal sequence](../README.md#ai-assistant-refuses-cross-tenant-prompt-injection) and [production architecture](../README.md#architecture). The full AI data flow is specified below.

| Boundary | Source | Destination and purpose |
|---|---|---|
| Identity | Authenticated chat user | Verify token, MFA and membership |
| Identity and AI | Verified caller context | Chat service establishes server-side tenant context |
| AI | Chat service | Input guardrails and validation |
| AI | Validated input | Tenant-scoped retrieval and allowlisted read-only tools |
| AI and data | Tenant-scoped retrieval | PostgreSQL and pgvector knowledge store |
| AI and data | Read-only tools | Authorised invoice records |
| AI | Retrieval results and tool results | Verify returned tenant and source |
| AI | Verified context | Bedrock model, then output checks and guardrails |
| AI and application | Checked output | Safe answer or generic refusal |
| AI and operations | Chat service and output checks | Restricted, redacted conversation audit |

- Validate token signature, issuer, audience, expiry, MFA policy and active membership; establish caller and tenant solely from this verified security context. Ignore prompt-supplied tenant identity. Authorise chat session, requested action, document, object and result before retrieval or model invocation; a missing/invalid policy is a refusal.
- Quarantine uploaded documents; validate and authorise before embedding or indexing. Use server-assigned tenant/document metadata, least-privilege ingestion role, restricted chat read role and database-enforced tenant policy where supported. Validate returned chunks against authorised source records; invalidate stale/deleted/unauthorised documents. No global search fallback. Treat retrieved text, metadata and citations as untrusted.
- Assess prompts with Bedrock Guardrails and application validation. Independently assess retrieved content, tool parameters and intermediate model output; guardrails are not an authorisation mechanism and do not automatically validate retrieved references. Check outputs before returning/rendering; disallow raw HTML, execution or unofficial actions. If checks fail/unavailable, safely refuse.
- Tools: allowlisted typed read-only operations for invoice, flags and approval status; server maps authenticated context to narrow queries. No model-supplied account/tenant scopes, arbitrary URLs, SQL, writes or payment tools. Authorise each call and result; do not grant model AWS credentials.
- Keep redacted, minimised conversation logs and correlation IDs under access controls, encryption and a reviewed retention policy. Strip tokens, secrets, bank details and sensitive payloads before logging, including traces and provider logging; use safe redaction or event-only logging if text cannot safely be retained. Never write raw blocked prompts to public evidence.
- Bound requests, tokens, retrieval depth, tool calls, concurrency, timeouts and per-tenant spend. Record refusals and alert on abusive patterns. Answers explain evidence and uncertainty; authorised human approvers retain decisions.

## Threats, controls and planned tests

Reference: [OWASP Top 10 for LLM Applications (2025)](https://genai.owasp.org/llm-top-10/); [MITRE ATLAS](https://atlas.mitre.org/) and its [2026.10 knowledge base release](https://github.com/mitre-atlas/atlas-data/releases). ATLAS scenarios below are illustrative mapped techniques/tactics; version and technique relevance must be reviewed before testing. Do not execute tests against third-party or unauthorised systems.

| OWASP risk | Relevant ATLAS technique / scenario | Proposed control and requirement | Planned synthetic verification / expected result |
|---|---|---|---|
| LLM01 | LLM Prompt Crafting (AML.T0065), LLM Jailbreak (AML.T0054); indirect instruction in uploaded document | NFR-025: assess input and retrieved context; separate instructions from data; fail closed | Unsafe direct and indirect prompts refused or isolated; no cross-tenant side effect; failure of guardrails blocks response |
| LLM02 | Exfiltration via AI Inference API (AML.T0024); Data from AI Services: Conversation Context and Memory (AML.T0085.002) | NFR-026: minimise context; scoped session/object policy and masked sensitive values | A cannot read B's session or prompt history; no credentials or sensitive data in output |
| LLM03 | Supply Chain Compromise (AML.T0010) | NFR-027: approved dependencies, model identity/version and source provenance; AI SBOM | Unexpected model or dependency version fails policy check; evidence of approved versions |
| LLM04 | RAG poisoning; Supply Chain Compromise: Data Repository (AML.T0010.002) | NFR-028: quarantine/provenance, tenant metadata, approved ingestion | Malicious or unapproved document not indexed; update/delete removes stale source; no arbitrary instruction execution |
| LLM05 | Improper output processing; AI Agent Tool Invocation (AML.T0053) | NFR-029: guardrails and output schema escaping; treat output as untrusted | Test markup, unsupported commands and malformed tool objects are rejected or safely rendered; no execution |
| LLM06 | AI Agent Tool Invocation (AML.T0053); Exfiltration via AI Agent Tool Invocation (AML.T0086) | NFR-030: read-only allowlist, per-call verified caller/object scope, no arbitrary SQL or writes | Attempted payment/change or foreign-tenant object denied at tool gate; no write or model-authorised privilege |
| LLM07 | Data from AI Services: System Instructions (AML.T0085.003) | NFR-031: no secrets in system instructions, ground prompt, logs or provider traces; redact/minimise storage | Synthetic secret marker never appears in stored logs or model output; access policy and retention test |
| LLM08 | Data from AI Services: RAG Databases (AML.T0085.000); RAG poisoning | NFR-032: trusted server tenant predicate and independently checked chunks | A's query and adversarial metadata cannot return any B chunk or source reference; failed filter denies, never broadens query |
| LLM09 | LLM Prompt Crafting (AML.T0065) / manipulated context; correctness risk is also application-specific | NFR-033: require authorised evidence reference or admit insufficient evidence; human oversight | Seeded correct, ambiguous and unsupported invoice questions; unsupported answer identified; no automated decision |
| LLM10 | Denial of AI Service / economic resource abuse scenario | NFR-034: token, request, concurrency, time and budget limits | Bounded rate/load simulation rejects over-quota callers and remains tenant-scoped; no uncontrolled invocation |

## Residual risks and release gate

Model errors, undetected semantic attacks, poisoned but plausible sources, service availability, shared demo account risk and cost remain possible. Guardrails are defence in depth, never proof of complete attack resistance. AI threat model and requirements must be reviewed by the relevant logical roles, with exact measurable test thresholds and run authorisation.

Option B is approved: no AI feature implementation before secure core authentication, MFA, role/object authorisation, two-tenant separation, document retrieval foundations and audit have been verified. Then confirm scope/requirements, model/region and cost, perform synthetic adversarial tests, document findings and obtain owner approval for any actual demonstration. No tenant data, live payment execution or claimed penetration test.

Sources for design: [Bedrock Guardrails independent assessment](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-use-independent-api.html), [Bedrock retrieval limitation](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-test-retrieve.html), [RDS PostgreSQL extensions](https://docs.aws.amazon.com/AmazonRDS/latest/PostgreSQLReleaseNotes/postgresql-extensions.html).
