# Architecture v2 - Data entity catalogue

**Document version:** 2.0 (16 December 2026)

## Change history

- v2.0: Adds knowledge, chat, connection/event and archive entities and explicit retention gaps under ADR-032/034/035/036/037; retains v1 relational and document relationships.

**Status:** Owner-approved design baseline; not implemented, deployed or security-tested. Project 1 only.


## Entity ownership and keys

The owners are existing logical engineering roles, not named assignees; GRC and founder approve retention. Tenant ID here is a logical key derived from verified membership; map to the existing organisation identifier at schema implementation review, do not rename established identifiers. Use tenant-aware composite foreign/unique constraints and scoped row policies; global identity records are reached only through membership. Connection and event state, chat and vectors are separately permissioned schemas/tables in the same PostgreSQL service, not new physical stores. CloudTrail provider records are not necessarily tenant-keyed. Credentials and tokens never go into model context or logs.

| Entity ID | Entity | Logical owner | Classification | Tenant key | Retention status |
| --- | --- | --- | --- | --- | --- |
| E01 | Organisation | Software Engineer | Confidential | tenant_id (logical organisation key) | Q1 - tenant lifecycle |
| E02 | User and membership | Software Engineer | Restricted | user_id; membership includes tenant_id | Q1 - account/deletion |
| E03 | Supplier and approved bank reference | Software Engineer | Restricted | tenant_id + supplier_id | Q2 - financial records |
| E04 | Invoice | Software Engineer | Restricted | tenant_id + invoice_id | Q2 |
| E05 | Document source and object reference | Software Engineer | Restricted | tenant_id + document_id | Q2; quarantine Q3 |
| E06 | Fraud flag, approval and workflow state | Software Engineer | Restricted | tenant_id + invoice_id | Q2 |
| E07 | Processing job, retry and DLQ metadata | Software Engineer | Confidential | tenant_id + job_id + document_id | Q3 |
| E08 | Knowledge document / source version | AI Engineer | Restricted | tenant_id + document_id + version | Q4; invalidate on source revocation/deletion |
| E09 | Chunk and embedding | AI Engineer | Restricted | tenant_id + source version + chunk_id | Q4; same source lifecycle, no orphan vectors |
| E10 | Chat session | AI Engineer | Confidential | tenant_id + user_id + session_id | Q5 |
| E11 | Chat message and checked reply | AI Engineer | Restricted | tenant_id + session_id + message_id | Q5; redact/minimise; no token |
| E12 | Tool outcome and source citation metadata | AI Engineer | Confidential | tenant_id + session_id + correlation_id | Q5 or Q7 depending on history/audit; no raw tool arguments |
| E13 | Live connection metadata | Software Engineer | Confidential | tenant_id + user_id + opaque connection_id | Close on expiry/logout/revocation; Q6 maximum cleanup delay; no bearer token |
| E14 | Status/notification event and cursor | Software Engineer | Confidential | tenant_id + event_id + authorised object_id | Q6 event replay window |
| E15 | AI usage and model version | AI Engineer | Confidential | tenant_id + correlation_id | Q7 usage records |
| E16 | Redacted security audit event | SecOps Engineer | Confidential | tenant_id when applicable; system ID for account event | Q7 active and archived |
| E17 | CloudTrail provider log and archive manifest | Cloud Security Engineer | Restricted | account/profile namespace; tenant only where legitimately available | Q7; independent archive |
| E18 | Backup, restore and approved evidence artefact | Cloud Security Engineer | Restricted | tenant-scoped records or workload/profile namespace | Q8 backup and evidence |
| E19 | Authentication token/secret (transient, not a table) | Cloud Security Engineer | Restricted | verified user/membership context; never prompt-derived | Q1 token/session policy; no persistence in chat, URLs, logs or connection state |

## Retention questions for the owner

Every numbered question is unresolved; no retention period is invented. No real data is permitted. Before a demo, approve deletion/retention, preserve only approved redacted evidence, and separately authorise teardown. Enforce access revocation immediately independent of physical backup expiry, validate lifecycle, legal hold and restoration of access policy. No user tokens are persisted.

| Question | Data scope | Decision required |
| --- | --- | --- |
| Q1 | Tenant and user identity, organisation membership, inactive account data, token/session policy | How long after closure should membership and account metadata be retained, and what are approved session/token expiry settings? |
| Q2 | Invoices, supplier records, documents, flags and approvals | What retention/deletion schedule applies to simulated and eventual authorised financial records? |
| Q3 | Quarantine, failed jobs, retries and DLQ | How long may rejected source files and failed-job metadata remain before controlled review/deletion? |
| Q4 | Knowledge sources, chunks, embeddings | How soon must deleted or revoked documents be purged from vectors, caches and recoverable copies? |
| Q5 | Chat history and tool citation metadata | Should optional history be kept, for how long, and when should user/session deletion cascade? |
| Q6 | Connections, cursors and status events | What maximum expiry/cleanup delay and event replay window should be accepted after termination? |
| Q7 | Usage, redacted application and cloud/AI logs, operational reports and archive | What periods apply to active logs and immutable/retained archive, audit evidence and usage summaries? |
| Q8 | Backups and demonstration evidence | What backup expiry, legal hold exception and evidence retention apply; what is retained after demo teardown? |

The v1 entity relationships remain in the [archived handbook data model](../../PROJECT.md#proposed-structured-and-unstructured-data-model). FR-015, NFR-010, NFR-013, NFR-026, NFR-028 and NFR-031 drive deletion/retention and validation.
