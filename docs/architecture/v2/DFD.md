# Architecture v2 - Data flow diagrams

**Document version:** 2.0 (16 December 2026)

## Change history

- v2.0: Explicit levels 0, 1 and 2 extend the v1 tables. ADR-032 introduces live updates; ADR-034/035/036 describe AI and data crossings; ADR-024/025/033 retain bounded ingestion; ADR-037 adds the separate archive.

**Status:** Owner-approved design baseline; not implemented, deployed or security-tested. Project 1 only.


## Classification and conventions

| Class | Meaning |
|---|---|
| Public | Public site, non-disclosing generic refusal, approved showcase assets |
| Internal | Non-sensitive configuration and engineering metadata |
| Confidential | Minimised tenant/user references, status, notifications, scoped reports and redacted audit |
| Restricted | Credentials, tokens, financial records, private document text, vectors, prompts, context and chat content |

Each arrow carries its highest possible classification and flow ID. Public requests may travel paths rated Restricted. DFD level 0 is context, level 1 decomposes services/stores, level 2 expands critical paths. A compound logical store operation may include an authorised result. Full flow IDs are diagram ID plus local F identifier. Data stores are logical, and tenant partition boundaries supplement the account/network boundaries.

Token signature, audience, issuer, expiry, MFA, role and active membership are checked server-side. Read-only tools use the caller's verified token where its audience permits; otherwise a narrow audience-bound delegation retaining caller identity, never broad service privilege. Never forward user tokens to Bedrock or persist in connections/history. Task/service roles invoke the AWS APIs. Guardrails do not grant authorisation; no unchecked answer tokens may be streamed.

## DFD-V2-001

**System context**. [Editable draw.io](diagrams/drawio/dfd-v2-001.drawio) and [PNG preview](diagrams/previews/dfd-v2-001.png).

| Flow ID | From | To | Classification | Payload and purpose |
| --- | --- | --- | --- | --- |
| DFD-V2-001-F01 | Tenant users A and B | SecureFlow AI / Public site, tenant workspace, / admin portal and API | Restricted | Credentials or token; invoice uploads, queries and approval requests |
| DFD-V2-001-F02 | SecureFlow AI / Public site, tenant workspace, / admin portal and API | Tenant users A and B | Restricted | Authorised records, flags, status and checked AI replies |
| DFD-V2-001-F03 | Authorised staff and API clients | SecureFlow AI / Public site, tenant workspace, / admin portal and API | Restricted | Verified staff or API token; administration requests |
| DFD-V2-001-F04 | SecureFlow AI / Public site, tenant workspace, / admin portal and API | Authorised staff and API clients | Confidential | Scoped reports and operational data |
| DFD-V2-001-F05 | SecureFlow AI / Public site, tenant workspace, / admin portal and API | Approved identity provider / MFA and recovery | Restricted | Authentication, MFA, recovery and token verification metadata |
| DFD-V2-001-F06 | Approved identity provider / MFA and recovery | SecureFlow AI / Public site, tenant workspace, / admin portal and API | Restricted | Signed token, claims and identity result |
| DFD-V2-001-F07 | SecureFlow AI / Public site, tenant workspace, / admin portal and API | Amazon Bedrock / Model, embeddings, guardrails | Restricted | Minimum required prompt, authorised context, validated source text or guardrail payload; no user token |
| DFD-V2-001-F08 | Amazon Bedrock / Model, embeddings, guardrails | SecureFlow AI / Public site, tenant workspace, / admin portal and API | Restricted | Untrusted generated reply, embedding or guardrail verdict |
| DFD-V2-001-F09 | SecureFlow AI / Public site, tenant workspace, / admin portal and API | Regional log archive / Restricted write and read roles | Confidential | Redacted audit and control-plane events; no raw content |

## DFD-V2-002

**Logical services and stores**. [Editable draw.io](diagrams/drawio/dfd-v2-002.drawio) and [PNG preview](diagrams/previews/dfd-v2-002.png).

| Flow ID | From | To | Classification | Payload and purpose |
| --- | --- | --- | --- | --- |
| DFD-V2-002-F01 | Tenant, staff, API clients | HTTPS / ALB / Verified identity and MFA | Restricted | HTTPS requests with token and sensitive payload; public site unauthenticated |
| DFD-V2-002-F02 | HTTPS / ALB / Verified identity and MFA | FastAPI / ECS Fargate | Restricted | Verified request context; API independently verifies token and object permission |
| DFD-V2-002-F03 | FastAPI / ECS Fargate | Tenant relational records / RDS PostgreSQL | Restricted | Authorised tenant invoice or approval operations and result |
| DFD-V2-002-F04 | FastAPI / ECS Fargate | Private S3 / Quarantine and validated objects | Restricted | Tenant-scoped quarantine upload; validated private object read |
| DFD-V2-002-F05 | FastAPI / ECS Fargate | SQS / Lambda / Document worker | Confidential | Server-assigned tenant and object ID job; no raw credentials |
| DFD-V2-002-F06 | SQS / Lambda / Document worker | Private S3 / Quarantine and validated objects | Restricted | Read quarantine; promote approved object |
| DFD-V2-002-F07 | SQS / Lambda / Document worker | Tenant relational records / RDS PostgreSQL | Restricted | Idempotent validation, fraud flags and status |
| DFD-V2-002-F08 | SQS / Lambda / Document worker | Tenant knowledge base / pgvector schema | Restricted | Approved ingestion only after Option B gate; embeddings and provenance |
| DFD-V2-002-F09 | SQS / Lambda / Document worker | Regional Bedrock / Model and guardrails | Restricted | Approved source chunks for embeddings only after Option B gate |
| DFD-V2-002-F10 | Regional Bedrock / Model and guardrails | SQS / Lambda / Document worker | Restricted | Untrusted embeddings |
| DFD-V2-002-F11 | FastAPI / ECS Fargate | Chat service / ECS Fargate | Restricted | Verified caller token and permitted chat request; no token to model |
| DFD-V2-002-F12 | Chat service / ECS Fargate | Tenant knowledge base / pgvector schema | Restricted | Tenant-scoped vector query and authorised chunks |
| DFD-V2-002-F13 | Chat service / ECS Fargate | Tenant chat history / PostgreSQL schema | Restricted | Scoped conversation and checked reply |
| DFD-V2-002-F14 | Chat service / ECS Fargate | Tenant relational records / RDS PostgreSQL | Restricted | Read-only tools via caller-scoped API policy; authoritative invoice data |
| DFD-V2-002-F15 | Chat service / ECS Fargate | Regional Bedrock / Model and guardrails | Restricted | Minimum prompt and context; input/output assessments |
| DFD-V2-002-F16 | Regional Bedrock / Model and guardrails | Chat service / ECS Fargate | Restricted | Untrusted answer and guardrail verdict |
| DFD-V2-002-F17 | FastAPI / ECS Fargate | SSE status service / ECS Fargate | Confidential | Authorised subscription context and status |
| DFD-V2-002-F18 | SSE status service / ECS Fargate | Connection and event state / PostgreSQL schema | Confidential | Tenant-scoped connection metadata and event cursor; no bearer tokens |
| DFD-V2-002-F19 | SQS / Lambda / Document worker | Connection and event state / PostgreSQL schema | Confidential | Transactional processing event; tenant and object references |
| DFD-V2-002-F20 | SSE status service / ECS Fargate | HTTPS / ALB / Verified identity and MFA | Confidential | Authorised SSE event via ALB; no invoice body |
| DFD-V2-002-F21 | FastAPI / ECS Fargate | Redacted audit archive / S3 | Confidential | Redacted audit events |
| DFD-V2-002-F22 | Chat service / ECS Fargate | Redacted audit archive / S3 | Confidential | Redacted policy and model outcomes |
| DFD-V2-002-F23 | SQS / Lambda / Document worker | Redacted audit archive / S3 | Confidential | Redacted ingestion and job outcome |
| DFD-V2-002-F24 | SSE status service / ECS Fargate | Redacted audit archive / S3 | Confidential | Redacted subscription and revocation events |

## DFD-V2-003

**Authentication and tenant isolation**. [Editable draw.io](diagrams/drawio/dfd-v2-003.drawio) and [PNG preview](diagrams/previews/dfd-v2-003.png).

| Flow ID | From | To | Classification | Payload and purpose |
| --- | --- | --- | --- | --- |
| DFD-V2-003-F01 | Tenant A / staff | Identity provider / MFA / token | Restricted | Authenticate and complete MFA |
| DFD-V2-003-F02 | Identity provider / MFA / token | Tenant A / staff | Restricted | Audience-bound signed user token |
| DFD-V2-003-F03 | Tenant A / staff | FastAPI / Token, audience, expiry, issuer | Restricted | Request plus token; client tenant claim is not trusted |
| DFD-V2-003-F04 | FastAPI / Token, audience, expiry, issuer | Server policy / Active membership, RBAC, object | Confidential | Verified caller and active membership |
| DFD-V2-003-F05 | Server policy / Active membership, RBAC, object | Tenant records / Tenant key plus object ID | Restricted | Authorised action, tenant and object predicate; no global fallback |
| DFD-V2-003-F06 | Tenant records / Tenant key plus object ID | Server policy / Active membership, RBAC, object | Restricted | Only matching authorised record or no result |
| DFD-V2-003-F07 | Server policy / Active membership, RBAC, object | FastAPI / Token, audience, expiry, issuer | Restricted | Scoped authorised result |
| DFD-V2-003-F08 | Server policy / Active membership, RBAC, object | Generic refusal / No existence disclosure | Confidential | Fail closed on invalid token, membership or object |
| DFD-V2-003-F09 | Generic refusal / No existence disclosure | Tenant A / staff | Public | Generic 404 or appropriate generic refusal without record existence |
| DFD-V2-003-F10 | FastAPI / Token, audience, expiry, issuer | Tenant A / staff | Restricted | Authorised response only |
| DFD-V2-003-F11 | Generic refusal / No existence disclosure | Redacted audit | Confidential | Denied event, correlation ID, minimised actor/tenant references |
| DFD-V2-003-F12 | FastAPI / Token, audience, expiry, issuer | Redacted audit | Confidential | Authorised access outcome, no token |

## DFD-V2-004

**Invoice processing and approval**. [Editable draw.io](diagrams/drawio/dfd-v2-004.drawio) and [PNG preview](diagrams/previews/dfd-v2-004.png).

| Flow ID | From | To | Classification | Payload and purpose |
| --- | --- | --- | --- | --- |
| DFD-V2-004-F01 | Finance member | FastAPI / ECS / Token, role and object checks | Restricted | Authenticated upload request; review and submit |
| DFD-V2-004-F02 | FastAPI / ECS / Token, role and object checks | Private S3 / Validated document | Restricted | Quarantine document; only validated objects visible |
| DFD-V2-004-F03 | FastAPI / ECS / Token, role and object checks | SQS job / DLQ | Confidential | Tenant-bound job and idempotency key |
| DFD-V2-004-F04 | SQS job / DLQ | Lambda / Validate and detect flags | Confidential | Bounded event and retry context |
| DFD-V2-004-F05 | Lambda / Validate and detect flags | Private S3 / Validated document | Restricted | Read quarantined source; promote only if validation succeeds |
| DFD-V2-004-F06 | Lambda / Validate and detect flags | Tenant invoice, flags, approval / and processing status | Restricted | Duplicate and supplier-detail change flags; processing state |
| DFD-V2-004-F07 | FastAPI / ECS / Token, role and object checks | Tenant invoice, flags, approval / and processing status | Restricted | Scoped record and valid state transition |
| DFD-V2-004-F08 | Tenant invoice, flags, approval / and processing status | FastAPI / ECS / Token, role and object checks | Restricted | Tenant-scoped invoice, flags and approval data |
| DFD-V2-004-F09 | Independent approver | FastAPI / ECS / Token, role and object checks | Restricted | Review and decision request; authorise independent role, reject self-approval |
| DFD-V2-004-F10 | FastAPI / ECS / Token, role and object checks | Independent approver | Confidential | Simulated approval/rejection receipt |
| DFD-V2-004-F11 | FastAPI / ECS / Token, role and object checks | Finance member | Restricted | Permitted processing status and flags |
| DFD-V2-004-F12 | FastAPI / ECS / Token, role and object checks | Redacted audit | Confidential | Decision, denial and correlation ID |
| DFD-V2-004-F13 | Lambda / Validate and detect flags | Redacted audit | Confidential | Validation and fraud-processing outcome |

## DFD-V2-005

**Document ingestion and knowledge indexing**. [Editable draw.io](diagrams/drawio/dfd-v2-005.drawio) and [PNG preview](diagrams/previews/dfd-v2-005.png).

| Flow ID | From | To | Classification | Payload and purpose |
| --- | --- | --- | --- | --- |
| DFD-V2-005-F01 | Finance member | FastAPI / ECS / Verify caller and source | Restricted | Authorised document and metadata |
| DFD-V2-005-F02 | FastAPI / ECS / Verify caller and source | Private S3 / Quarantine | Restricted | Server-assigned private tenant object |
| DFD-V2-005-F03 | FastAPI / ECS / Verify caller and source | SQS / DLQ | Confidential | Tenant-bound job ID; no caller token |
| DFD-V2-005-F04 | SQS / DLQ | Lambda / Validate, scan, bound retries | Confidential | Verify trusted association, idempotency and retry limit |
| DFD-V2-005-F05 | Lambda / Validate, scan, bound retries | Private S3 / Quarantine | Restricted | Read untrusted source and validate file |
| DFD-V2-005-F06 | Lambda / Validate, scan, bound retries | Private S3 / Validated source | Restricted | Promote only validated authorised source; otherwise quarantine |
| DFD-V2-005-F07 | Lambda / Validate, scan, bound retries | RDS job status / Tenant and document ID | Confidential | Processing outcome, duplicate handling and DLQ status |
| DFD-V2-005-F08 | Lambda / Validate, scan, bound retries | Authorised ingestion / Option B gate | Confidential | Approved source reference; gate AI until verified core and owner approval |
| DFD-V2-005-F09 | Authorised ingestion / Option B gate | Private S3 / Validated source | Restricted | Reauthorise approved source; read minimum text |
| DFD-V2-005-F10 | Authorised ingestion / Option B gate | Bedrock Titan embeddings / London only | Restricted | Authorised source chunks; no tokens or secrets |
| DFD-V2-005-F11 | Bedrock Titan embeddings / London only | Authorised ingestion / Option B gate | Restricted | Untrusted vectors and approved model identifier |
| DFD-V2-005-F12 | Authorised ingestion / Option B gate | pgvector / Tenant, source, version | Restricted | Tenant-scoped chunks, embeddings and provenance; invalidate stale or deleted source |
| DFD-V2-005-F13 | Lambda / Validate, scan, bound retries | Redacted audit | Confidential | Redacted validation and refusal result |
| DFD-V2-005-F14 | Authorised ingestion / Option B gate | Redacted audit | Confidential | Redacted model version and ingestion outcome |

## DFD-V2-006

**AI assistant security path**. [Editable draw.io](diagrams/drawio/dfd-v2-006.drawio) and [PNG preview](diagrams/previews/dfd-v2-006.png).

| Flow ID | From | To | Classification | Payload and purpose |
| --- | --- | --- | --- | --- |
| DFD-V2-006-F01 | Tenant user / Verified session | A1 Verify token, MFA, membership / A2 Validate session and quota | Restricted | Prompt plus user token; no prompt-supplied tenant trusted |
| DFD-V2-006-F02 | A1 Verify token, MFA, membership / A2 Validate session and quota | A3 Prompt guardrails / Validate and minimise | Restricted | Verified tenant and permitted session; bounded prompt |
| DFD-V2-006-F03 | A1 Verify token, MFA, membership / A2 Validate session and quota | A8 Generic refusal / Fail closed | Confidential | Invalid claim, membership, session or quota |
| DFD-V2-006-F04 | A3 Prompt guardrails / Validate and minimise | Bedrock London / Guardrails and model | Restricted | Minimum prompt for independent guardrail assessment |
| DFD-V2-006-F05 | Bedrock London / Guardrails and model | A3 Prompt guardrails / Validate and minimise | Confidential | Guardrail verdict |
| DFD-V2-006-F06 | A3 Prompt guardrails / Validate and minimise | A4 Retrieve by tenant / Validate authorised source | Restricted | Allowed prompt and verified tenant; no retrieval on rejection |
| DFD-V2-006-F07 | A3 Prompt guardrails / Validate and minimise | A8 Generic refusal / Fail closed | Confidential | Unsafe or unavailable guardrail; no model generation |
| DFD-V2-006-F08 | A4 Retrieve by tenant / Validate authorised source | Knowledge base / Tenant key and source | Restricted | Server-assigned tenant predicate before search |
| DFD-V2-006-F09 | Knowledge base / Tenant key and source | A4 Retrieve by tenant / Validate authorised source | Restricted | Tenant-authorised chunks; verify provenance and hostile instructions |
| DFD-V2-006-F10 | A4 Retrieve by tenant / Validate authorised source | A5 Read-only tools / Caller token / scoped delegation | Restricted | Only fixed typed tool parameters; caller token kept server-side |
| DFD-V2-006-F11 | A5 Read-only tools / Caller token / scoped delegation | Tenant invoice records | Restricted | Read-only scoped query under caller identity, no arbitrary SQL or payment/write tools |
| DFD-V2-006-F12 | Tenant invoice records | A5 Read-only tools / Caller token / scoped delegation | Restricted | Only authorised result |
| DFD-V2-006-F13 | A5 Read-only tools / Caller token / scoped delegation | A6 Model orchestration / Approved version and context | Restricted | Minimised result; tool cannot broaden scope |
| DFD-V2-006-F14 | A4 Retrieve by tenant / Validate authorised source | A6 Model orchestration / Approved version and context | Restricted | Authorised verified context; no global fallback |
| DFD-V2-006-F15 | A4 Retrieve by tenant / Validate authorised source | A8 Generic refusal / Fail closed | Confidential | Policy failure or untrusted content |
| DFD-V2-006-F16 | A5 Read-only tools / Caller token / scoped delegation | A8 Generic refusal / Fail closed | Confidential | Unapproved tool, invalid scope or action |
| DFD-V2-006-F17 | A6 Model orchestration / Approved version and context | Bedrock London / Guardrails and model | Restricted | Approved same-region model invocation, no user token; generated tool proposals untrusted |
| DFD-V2-006-F18 | Bedrock London / Guardrails and model | A7 Answer checks / Evidence, schema, safe output | Restricted | Untrusted generated draft |
| DFD-V2-006-F19 | A7 Answer checks / Evidence, schema, safe output | Bedrock London / Guardrails and model | Restricted | Minimum draft for final guardrail assessment |
| DFD-V2-006-F20 | Bedrock London / Guardrails and model | A7 Answer checks / Evidence, schema, safe output | Confidential | Final guardrail verdict |
| DFD-V2-006-F21 | A7 Answer checks / Evidence, schema, safe output | A8 Generic refusal / Fail closed | Confidential | Invalid, unsafe or unavailable output check; suppress draft |
| DFD-V2-006-F22 | A7 Answer checks / Evidence, schema, safe output | A9 Scoped chat history / Redacted content | Restricted | Checked, minimised permitted conversation; redaction and tenant scope |
| DFD-V2-006-F23 | A9 Scoped chat history / Redacted content | A1 Verify token, MFA, membership / A2 Validate session and quota | Restricted | Authorised prior history only after verified caller; no cross-tenant history |
| DFD-V2-006-F24 | A7 Answer checks / Evidence, schema, safe output | Tenant user / Verified session | Restricted | Checked answer or insufficient evidence, no unchecked token streaming |
| DFD-V2-006-F25 | A8 Generic refusal / Fail closed | Tenant user / Verified session | Public | Generic refusal without other tenant details |
| DFD-V2-006-F26 | A8 Generic refusal / Fail closed | A10 Redacted audit / Restricted archive | Confidential | Redacted reason, correlation ID and refusal |
| DFD-V2-006-F27 | A7 Answer checks / Evidence, schema, safe output | A10 Redacted audit / Restricted archive | Confidential | Redacted outcome, model version and usage; no raw tokens or prompts |

## DFD-V2-007

**Live updates and connection state**. [Editable draw.io](diagrams/drawio/dfd-v2-007.drawio) and [PNG preview](diagrams/previews/dfd-v2-007.png).

| Flow ID | From | To | Classification | Payload and purpose |
| --- | --- | --- | --- | --- |
| DFD-V2-007-F01 | Tenant user / Authenticated fetch stream | ALB / HTTPS | Restricted | Authenticated HTTPS fetch, header token; never URL token |
| DFD-V2-007-F02 | ALB / HTTPS | SSE service / ECS / Verify token and membership | Restricted | Route authenticated subscription request |
| DFD-V2-007-F03 | SSE service / ECS / Verify token and membership | PostgreSQL / Connection metadata / expiry | Confidential | Opaque connection ID, verified tenant/user, cursor and expiry; no token persistence |
| DFD-V2-007-F04 | Lambda / FastAPI / Write scoped status | PostgreSQL / Tenant event and cursor | Confidential | Tenant-bound status and notification event, atomic with state |
| DFD-V2-007-F05 | SSE service / ECS / Verify token and membership | PostgreSQL / Tenant event and cursor | Confidential | Bounded authorised per-tenant event query from cursor; no SQS broadcast |
| DFD-V2-007-F06 | PostgreSQL / Tenant event and cursor | Reauthorise object and session / Revoke or close on expiry | Confidential | Candidate event and object reference; recheck membership/object |
| DFD-V2-007-F07 | Reauthorise object and session / Revoke or close on expiry | SSE service / ECS / Verify token and membership | Confidential | Only authorised event or close/refusal |
| DFD-V2-007-F08 | SSE service / ECS / Verify token and membership | ALB / HTTPS | Confidential | Minimal authorised SSE status payload; no financial record body |
| DFD-V2-007-F09 | ALB / HTTPS | Tenant user / Authenticated fetch stream | Confidential | HTTPS status event; poll fallback requires same authorisation |
| DFD-V2-007-F10 | Reauthorise object and session / Revoke or close on expiry | PostgreSQL / Connection metadata / expiry | Confidential | Revoke or expire connection; close on role loss, logout or token expiry |
| DFD-V2-007-F11 | Reauthorise object and session / Revoke or close on expiry | Redacted audit | Confidential | Redacted denied/revoked event |
| DFD-V2-007-F12 | SSE service / ECS / Verify token and membership | Redacted audit | Confidential | Redacted subscription, quota and delivery outcome |

## DFD-V2-008

**Audit logging and archive**. [Editable draw.io](diagrams/drawio/dfd-v2-008.drawio) and [PNG preview](diagrams/previews/dfd-v2-008.png).

| Flow ID | From | To | Classification | Payload and purpose |
| --- | --- | --- | --- | --- |
| DFD-V2-008-F01 | API, chat, live service | CloudWatch Logs / Minimise and redact | Confidential | Structured redacted audit, outcomes, pseudonymous IDs |
| DFD-V2-008-F02 | Lambda jobs | CloudWatch Logs / Minimise and redact | Confidential | Job and ingestion outcome; no document body |
| DFD-V2-008-F03 | CloudWatch Logs / Minimise and redact | GuardDuty / Security Hub / Scoped findings | Confidential | Redacted findings or alerts via reviewed integrations |
| DFD-V2-008-F04 | CloudWatch Logs / Minimise and redact | Lambda log delivery / Bounded and idempotent | Confidential | CloudWatch Logs subscription; signed source and bounded processing |
| DFD-V2-008-F05 | Lambda log delivery / Bounded and idempotent | Cross-account delivery / Scoped write role, KMS | Confidential | Redacted, idempotent archive batch via scoped cross-account write; no raw sensitive content |
| DFD-V2-008-F06 | CloudTrail management events / Scope per approved policy | Cross-account delivery / Scoped write role, KMS | Confidential | CloudTrail management events, validation and delivery metadata |
| DFD-V2-008-F07 | GuardDuty / Security Hub / Scoped findings | Cross-account delivery / Scoped write role, KMS | Confidential | Scoped security findings and evidence |
| DFD-V2-008-F08 | Cross-account delivery / Scoped write role, KMS | S3 regional archive / Retention and key policy | Confidential | Encrypted archive objects; workload cannot delete or read archive |
| DFD-V2-008-F09 | Authorised security reviewer | S3 regional archive / Retention and key policy | Confidential | Independently authorised read with MFA, least privilege and audit |
| DFD-V2-008-F10 | S3 regional archive / Retention and key policy | Authorised security reviewer | Confidential | Approved redacted evidence; controlled access only |

## AI assistant risk mapping

A1 to A10 in DFD-V2-006 link each step to the OWASP LLM Top 10 (2025) and existing requirements. LLM03 also applies to source/model provenance and software supply-chain gates; LLM04 applies to document ingestion. Controls are planned mitigations, not verified results.

| Step | Control | OWASP LLM risks | Requirement IDs | Planned negative verification |
| --- | --- | --- | --- | --- |
| A1 | Verify signature, issuer, audience, expiry, MFA and active membership; reject prompt-supplied tenant | LLM02, LLM06 | FR-001, FR-002, NFR-002, NFR-022 | Invalid/foreign/expired token denied before retrieval |
| A2 | Authorise chat session, schema and usage limits; history only after verified caller | LLM02, LLM10 | FR-005, FR-024, NFR-026, NFR-034 | Reject invalid or excessive request and foreign history |
| A3 | Independent guardrail assessment, minimise and redact prompt, fail closed | LLM01, LLM02, LLM07 | NFR-003, NFR-004, NFR-025, NFR-031 | Direct injection or unavailable check blocks retrieval |
| A4 | Query strictly by verified tenant, recheck source ACL, provenance, freshness and retrieved instructions | LLM01, LLM04, LLM08 | FR-021, NFR-022, NFR-025, NFR-028, NFR-032 | Poisoned, deleted, forged or foreign chunks refused; no global fallback |
| A5 | Typed allowlisted read-only tools using caller token or audience-bound delegated caller identity | LLM06, LLM02 | FR-025, NFR-002, NFR-030 | Reject writes, arbitrary SQL/URL, payment, privilege elevation and cross-tenant tool request |
| A6 | Approved model version and regional endpoint; minimal context, scoped service role, budget, timeout; no raw user token | LLM02, LLM03, LLM07, LLM10 | NFR-004, NFR-027, NFR-031, NFR-034 | Reject unapproved model/profile/region; bound model invocation cost and latency |
| A7 | Independent response guardrails, authorised citations, schema and safe rendering; suppress unchecked output | LLM05, LLM09, LLM02 | FR-005, NFR-019, NFR-029, NFR-033 | Reject unsafe, unsupported or leaking output; insufficient-evidence response |
| A8 | Generic refusal at every failed policy or safety gate; no existence disclosure or unauthorised side effects | LLM01, LLM02, LLM06, LLM10 | NFR-003, NFR-004, NFR-025, NFR-030, NFR-034 | Exercise refusal before/after model; no unauthorised reads/writes |
| A9 | Scoped permitted, minimised chat history; no raw tokens or secrets; deletion and retention review | LLM02, LLM07, LLM08 | FR-015, FR-024, NFR-026, NFR-031, NFR-032 | Test history scope/deletion and no sensitive markers |
| A10 | Redacted outcome, correlation ID, model version, usage, restricted archive | LLM02, LLM07, LLM10 | FR-009, NFR-012, NFR-031, NFR-034 | Verify audit receipt, redaction, bounded usage and independent reader |

References: [OWASP LLM Top 10 (2025)](https://genai.owasp.org/llm-top-10/), [MITRE ATLAS](https://atlas.mitre.org/), [Bedrock Guardrails independent assessment](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-use-independent-api.html).
