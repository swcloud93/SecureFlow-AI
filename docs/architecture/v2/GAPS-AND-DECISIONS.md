# Architecture v2 - Gaps and decisions

**Document version:** 2.0 (16 December 2026)

## Change history

- v2.0: Records actual open retention and regional capability gates and preserves Option B; ADR-031 to ADR-037 approved for design, not operation.

**Status:** Owner-approved design baseline; not implemented, deployed or security-tested. Project 1 only.

## Decisions already agreed

ECS Fargate; existing Lambda/SQS, PostgreSQL/pgvector and Bedrock; Kinesis deferred until measured need. SSE on ECS is the live-update design. Demo has one workload account plus independent log archive (ADR-037). No technology swap or cloud work. AI is Option B: design now, implement after secure core verification and owner approval.

## Open questions and gates

| ID | Question / required evidence | Owner / gate |
| --- | --- | --- |
| Q1–Q8 | Retention of identity, financial, quarantine/job, knowledge, chat, live event, audit and recovery records; see [data catalogue](DATA-CATALOGUE.md#retention-questions) | Owner and data/security roles; before relevant data persists |
| Q9 | Confirm London eu-west-2 direct Nova Pro and Titan V2 use, account/model access, in-region Guardrails capability, model versions/lifecycle, terms and retention; no cross-region inference, geographic or global inference profiles. Confirm regional endpoints and enforcement with approved synthetic test. | AI/security/cloud roles; before any invocation |
| Q10 | Chatbot delivery date: Option B already selected; no date agreed. Owner confirms implementation milestone after evidence of core controls. | Owner at secure core gate |
| Q11 | Exact Cognito/local identity configuration, tenant/role schema, token audience, MFA and recovery acceptance. | Identity/security roles, core design |
| Q12 | Availability and capacity, SSE timeout limits/reconnect, RPO/RTO, quotas, costs including separate archive and approved budget alerts. | Cloud/product roles before infrastructure plan or demo |
| Q13 | Confirm pgvector extension/version, search/RLS integration, embedding dimensions, deletion and model suitability; evaluate synthetic source provenance. | Data and AI roles, Option B |
| Q14 | Confirm MVP requirements and reconcile Jira product descriptions through KAN-79/80 without changing IDs. | Product owner; before scope acceptance |
| Q15 | Archive key/bucket policies, delivery failure reconciliation, retention/immutability, independent readers and no destructive demo dependency. | Cloud/security roles; prior to deployment |
| Q16 | Validate diagram sources in diagrams.net and re-render all previews natively when a renderer is available. | Documentation review |


Official AWS capability references are in [ADR-036](ADR.md). Published regional availability is not verification of the actual account, network or contractual data processing terms. Default to no invocation until every relevant gate is met. No agreed deployment date or expenditure is implied.
