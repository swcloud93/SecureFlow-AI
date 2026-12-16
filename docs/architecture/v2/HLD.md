# Architecture v2 - High-level design

**Document version:** 2.0 (16 December 2026)

## Change history

- v2.0: ADR-031 extends the compute platform; ADR-032 adds SSE, ADR-034/035/036 detail AI and data, ADR-037 adds separate logging account, retaining ADR-021/029/030 tiered ingress.

**Status:** Owner-approved design baseline; not implemented, deployed or security-tested. Project 1 only.


## HLD-V2-001

Production runtime and network tiers. [Editable draw.io](diagrams/drawio/hld-v2-001.drawio) and [PNG preview](diagrams/previews/hld-v2-001.png).

![Production runtime design](diagrams/previews/hld-v2-001.png)

| Tier or boundary | Design |
|---|---|
| Public | Public HTTPS ALB and ACM, two public availability-zone subnets; approved listener and TLS to private targets. No public task, DB or AI service. Identity provider is an external boundary; selection open. |
| Private application | ECS Fargate API and SSE tasks, production across AZs; no public IP, least-privilege task roles and security groups. VPC-attached Lambda where RDS access needed, SQS managed event source mapping. |
| AI | Separate logical trust zone and service roles/security groups in private tier; no direct public ingress. Bedrock is an external managed service reached through a regional private runtime endpoint. |
| Isolated data | RDS PostgreSQL production Multi-AZ target in isolated subnets, TLS and scoped roles; no public DB; S3 accessed through private gateway endpoint. Logical tenant relational, knowledge, chat and event tables, not additional database products. |
| Private service access | S3 gateway; interface endpoints for Bedrock runtime (guardrail calls), ECR API/DKR, Logs, Secrets Manager, SQS and required KMS/service APIs as justified by call path, region and cost. Private DNS, endpoint policies where supported, restricted network/role policy; approved bounded egress only for necessary external dependencies. |
| AWS managed boundary | Bedrock, S3, KMS, ECR, SQS and cloud security services are managed regional services, not servers in private subnets. SQS event source mapping is managed, not inbound subnet traffic. |
| Log archive | Separate account with independent keys and roles; separate production/demo prefix and IAM policy. CloudTrail directly writes management events; CloudWatch subscriptions invoke workload Lambda to write redacted, idempotent batches to restricted archive prefix. Monitor delivery failure/duplicate events and reconcile retained source. No workload read/delete, no stream platform introduced. |

London is the approved target. Account IDs, CIDRs, AZ IDs, encryption/TLS evidence, actual endpoint inventory, capacity, CloudTrail scope and log delivery configuration remain pending. CloudTrail records may contain sensitive metadata; review and restrict them, do not pretend all provider events are app-redacted. References: [CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-receive-logs-from-multiple-accounts.html), [CloudWatch subscriptions](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Subscriptions.html), [Bedrock PrivateLink](https://docs.aws.amazon.com/bedrock/latest/userguide/vpc-interface-endpoints.html).

## HLD-V2-002

Deployment profiles. [Editable draw.io](diagrams/drawio/hld-v2-002.drawio) and [PNG preview](diagrams/previews/hld-v2-002.png).

![Deployment profiles](diagrams/previews/hld-v2-002.png)

One workload account plus separate archive account in demo; shared applied controls and modules, never weakened by capacity settings. See [deployment profiles](DEPLOYMENT-PROFILES.md).

## Component catalogue

Every component declares requirements. Scope candidates are explicitly identified. No service is installed.

| ID | Component | Placement/purpose | Decision IDs | Requirement IDs | Status |
| --- | --- | --- | --- | --- | --- |
| C01 | React / TypeScript: public site, separate tenant workspace and administration portal | Public interfaces; browser untrusted | ADR-002 | FR-003, FR-010, FR-016, FR-018, NFR-015 | Proposed |
| C02 | Identity provider (Cognito candidate) | External identity/MFA and recovery; provider open | ADR-004 | FR-001, FR-002, FR-023, NFR-002, NFR-022 | Candidate |
| C03 | ALB, ACM, VPC security groups | Public HTTPS and TLS target routing | ADR-021, ADR-029, ADR-030 | FR-022, NFR-001, NFR-002, NFR-008 | Design |
| C04 | FastAPI on ECS Fargate | Private, verify caller, tenant/object/action, no real payments | ADR-003, ADR-031 | FR-001, FR-002, FR-003, FR-005, FR-006, FR-010, FR-011, FR-013, FR-017, FR-018, FR-019, FR-020, FR-022, FR-026, NFR-006, NFR-007, NFR-008, NFR-009, NFR-011, NFR-022 | Design |
| C05 | ECR | Approved immutable container images; private access | ADR-023 | NFR-014, NFR-017, NFR-027 | Design |
| C06 | SQS plus DLQ | Asynchronous job metadata, bounded redrive | ADR-025, ADR-033 | FR-020, FR-026, NFR-007, NFR-009, NFR-034 | Design; no Kinesis |
| C07 | Lambda document worker | Bounded, idempotent validation and fraud flags | ADR-024, ADR-025 | FR-005, FR-006, FR-020, FR-026, NFR-009, NFR-028 | Design |
| C08 | Private S3 | Quarantine, validated object and authorised reads | ADR-006, ADR-014 | FR-011, FR-015, FR-020, NFR-001, NFR-002, NFR-010, NFR-013, NFR-022, NFR-028 | Design |
| C09 | RDS PostgreSQL | Isolated data, tenant constraints, row policy, backup | ADR-005, ADR-035 | FR-002, FR-011, FR-015, FR-017, FR-018, FR-019, FR-020, FR-026, NFR-001, NFR-008, NFR-013, NFR-022 | Version, sizing and RPO/RTO open |
| C10 | SSE service on ECS Fargate | Authenticated fetch stream, scoped events, revoke on expiry | ADR-032 | FR-008, FR-026, NFR-002, NFR-006, NFR-007, NFR-009, NFR-022, NFR-034 | Owner-approved design; acceptance pending |
| C11 | PostgreSQL connection/event tables | Tenant event status and cursor, expiry, no token persistence | ADR-032, ADR-035 | FR-008, FR-026, NFR-002, NFR-009, NFR-022, NFR-034 | Design |
| C12 | AI chat service on ECS Fargate | Separate private zone; caller scoped, no public route | ADR-031, ADR-034 | FR-004, FR-005, FR-021, FR-024, FR-025, NFR-003, NFR-004, NFR-005, NFR-019, NFR-025, NFR-026, NFR-029, NFR-030, NFR-031, NFR-032, NFR-033, NFR-034 | Option B deferred |
| C13 | PostgreSQL / pgvector knowledge schema | Tenant/source ACL, validated ingestion, version and provenance | ADR-035 | FR-015, FR-021, FR-024, NFR-022, NFR-027, NFR-028, NFR-032 | Option B deferred |
| C14 | PostgreSQL chat history schema | Tenant, user and session keys, minimisation and deletion | ADR-034, ADR-035 | FR-015, FR-024, NFR-004, NFR-010, NFR-026, NFR-031 | Option B deferred; retention open |
| C15 | Bedrock Nova Pro and Titan Text Embeddings V2 candidates | External managed AI; direct London endpoint, task identity | ADR-034, ADR-036 | FR-004, FR-021, FR-024, NFR-004, NFR-019, NFR-021, NFR-027, NFR-033, NFR-034 | Candidate design; account access, lifecycle and evaluation unverified |
| C16 | Bedrock Guardrails and app output checks | Input/output checks, no authorisation from guardrails | ADR-028, ADR-034, ADR-036 | FR-005, NFR-003, NFR-004, NFR-025, NFR-029, NFR-031 | Option B deferred |
| C17 | KMS / Secrets Manager / IAM | Scoped keys, roles and credentials | ADR-014, ADR-015, ADR-037 | NFR-001, NFR-002, NFR-004, NFR-017, NFR-022, NFR-031 | Design |
| C18 | Private VPC endpoints and constrained egress | S3 gateway, required interfaces/private DNS, endpoint policy | ADR-021, ADR-029, ADR-031, ADR-036 | NFR-001, NFR-002, NFR-008, NFR-021, NFR-022 | Exact endpoint inventory and cost open |
| C19 | CloudWatch logs, metrics and alerts | Redacted workload telemetry and alert routing | ADR-011, ADR-037 | FR-008, FR-009, FR-012, FR-014, NFR-012, NFR-023, NFR-031 | Scope open |
| C20 | CloudTrail, Lambda log writer, independent S3 archive | Direct management event delivery and redacted subscription batch writes, segregated keys/roles | ADR-037 | FR-009, FR-012, FR-014, NFR-001, NFR-002, NFR-010, NFR-012, NFR-013, NFR-023, NFR-031 | Design; retention and evidence open |
| C21 | GuardDuty / Security Hub candidates | Cloud findings and triage | ADR-012, ADR-013 | FR-007, FR-008, FR-012, FR-014, NFR-012, NFR-018, NFR-023 | Candidates retained; no active service claimed |
| C22 | Terraform, IaC policies | Common modules, isolated state, reviewed plan | ADR-001, ADR-008, ADR-021, ADR-037 | NFR-001, NFR-002, NFR-011, NFR-013, NFR-017, NFR-021, NFR-024 | Planned |
| C23 | GitHub Actions, CodeQL, Trivy, Gitleaks, dependency checks and SBOM | Scoped CI, pinned supply chain, no bypass; SCA tool remains open | ADR-010, ADR-016, ADR-017, ADR-018, ADR-019 | FR-007, NFR-011, NFR-014, NFR-016, NFR-017, NFR-018, NFR-020, NFR-024, NFR-027 | Planned |
| C24 | Docker Compose and static showcase | Equivalent applicable local controls; synthetic public showcase | ADR-009, ADR-020 | FR-016, NFR-011, NFR-015, NFR-017, NFR-021, NFR-024 | Separate publication approval |
| C25 | Scoped operational reporting and incident process | Generic reporting scope pending KAN-79/80; no new product service | ADR-011, ADR-012, ADR-013, ADR-037 | FR-007, FR-012, FR-014, NFR-010, NFR-016, NFR-018, NFR-023 | Unresolved MVP scope |
| C26 | QA, restore, review and release approval | Synthetic threat tests, evidence, human release | ADR-001, ADR-008, ADR-010 | NFR-005, NFR-013, NFR-016, NFR-017, NFR-020, NFR-024 | Planned |

## Classified runtime and configuration flows

### HLD-V2-001

**Production runtime and network tiers**. [Editable draw.io](diagrams/drawio/hld-v2-001.drawio) and [PNG preview](diagrams/previews/hld-v2-001.png).

| Flow ID | From | To | Classification | Payload and purpose |
| --- | --- | --- | --- | --- |
| HLD-V2-001-F01 | Users and API clients | Public ALB / ACM / TLS ingress, two AZs | Restricted | Public HTTPS / token, requests and SSE; ingress allowed only on approved listeners |
| HLD-V2-001-F02 | Users and API clients | Identity provider / Candidate Cognito | Restricted | Authentication, MFA, recovery |
| HLD-V2-001-F03 | Identity provider / Candidate Cognito | Users and API clients | Restricted | Verified token |
| HLD-V2-001-F04 | Public ALB / ACM / TLS ingress, two AZs | ECS Fargate / FastAPI replicas, no public IP | Restricted | TLS target connection to private API tasks |
| HLD-V2-001-F05 | Public ALB / ACM / TLS ingress, two AZs | ECS Fargate / SSE service, no public IP | Confidential | TLS status stream; service independently checks token |
| HLD-V2-001-F06 | ECS Fargate / FastAPI replicas, no public IP | ECS Fargate chat service / Least-privilege task identity | Restricted | Scoped chat request; no public AI task ingress |
| HLD-V2-001-F07 | ECS Fargate / FastAPI replicas, no public IP | RDS PostgreSQL Multi-AZ / Isolated subnets, pgvector | Restricted | TLS database connection scoped by network and role |
| HLD-V2-001-F08 | ECS Fargate / SSE service, no public IP | RDS PostgreSQL Multi-AZ / Isolated subnets, pgvector | Confidential | TLS tenant event metadata and authorised cursor |
| HLD-V2-001-F09 | VPC-attached Lambda / Bounded document jobs | RDS PostgreSQL Multi-AZ / Isolated subnets, pgvector | Restricted | TLS tenant document status and validated data |
| HLD-V2-001-F10 | ECS Fargate chat service / Least-privilege task identity | RDS PostgreSQL Multi-AZ / Isolated subnets, pgvector | Restricted | TLS tenant-scoped retrieval and conversation data |
| HLD-V2-001-F11 | ECS Fargate / FastAPI replicas, no public IP | VPC endpoints / S3 gateway; interface as required | Restricted | S3, registry, secrets, queue and log API calls scoped by policy |
| HLD-V2-001-F12 | VPC-attached Lambda / Bounded document jobs | VPC endpoints / S3 gateway; interface as required | Restricted | Authorised document, job and log APIs |
| HLD-V2-001-F13 | ECS Fargate chat service / Least-privilege task identity | VPC endpoints / S3 gateway; interface as required | Restricted | Bedrock private runtime and authorised secret/log APIs |
| HLD-V2-001-F14 | ECS Fargate / SSE service, no public IP | VPC endpoints / S3 gateway; interface as required | Confidential | Required telemetry/service calls |
| HLD-V2-001-F15 | VPC endpoints / S3 gateway; interface as required | ECR / SQS / S3 / KMS, Secrets Manager | Restricted | Private service access; no implicit internet route or unrestricted egress |
| HLD-V2-001-F16 | ECR / SQS / S3 / KMS, Secrets Manager | VPC-attached Lambda / Bounded document jobs | Confidential | SQS managed event source mapping to Lambda; not inbound VPC packet path |
| HLD-V2-001-F17 | VPC endpoints / S3 gateway; interface as required | Bedrock runtime and guardrails / London, no cross-region profiles | Restricted | PrivateLink via in-region runtime endpoint |
| HLD-V2-001-F18 | VPC endpoints / S3 gateway; interface as required | CloudWatch / CloudTrail / GuardDuty / Security Hub | Confidential | Redacted logging and monitoring events |
| HLD-V2-001-F19 | CloudWatch / CloudTrail / GuardDuty / Security Hub | Lambda log delivery / Scoped cross-account write | Confidential | CloudWatch subscription to bounded Lambda delivery |
| HLD-V2-001-F20 | Lambda log delivery / Scoped cross-account write | Regional S3 log archive / Independent KMS and roles | Confidential | Cross-account regional log writes; distinct key and roles |
| HLD-V2-001-F21 | CloudWatch / CloudTrail / GuardDuty / Security Hub | Regional S3 log archive / Independent KMS and roles | Confidential | CloudTrail direct management-event delivery to archive |

### HLD-V2-002

**Deployment profiles and security parity**. [Editable draw.io](diagrams/drawio/hld-v2-002.drawio) and [PNG preview](diagrams/previews/hld-v2-002.png).

| Flow ID | From | To | Classification | Payload and purpose |
| --- | --- | --- | --- | --- |
| HLD-V2-002-F01 | One codebase / Versioned build and reviewed plan | Shared Terraform modules / Profile settings only | Internal | Versioned application artefacts and shared IaC |
| HLD-V2-002-F02 | Shared Terraform modules / Profile settings only | Production design / Full capacity, multi-AZ / Not deployed | Internal | Production settings only; full target design |
| HLD-V2-002-F03 | Shared Terraform modules / Profile settings only | On-demand demo / Smaller, synthetic / No unauthorised deployment | Internal | Demo non-security capacity and usage settings |
| HLD-V2-002-F04 | Security invariant policy / Same tests, no bypass | Production design / Full capacity, multi-AZ / Not deployed | Internal | Same authentication, tenant, encryption, audit, access, region and guardrails |
| HLD-V2-002-F05 | Security invariant policy / Same tests, no bypass | On-demand demo / Smaller, synthetic / No unauthorised deployment | Internal | Same invariant checks; no weaker controls |
| HLD-V2-002-F06 | Production design / Full capacity, multi-AZ / Not deployed | Central log-archive account / Separate namespaces and keys | Confidential | Independent production write-only archive route and segregated namespace |
| HLD-V2-002-F07 | On-demand demo / Smaller, synthetic / No unauthorised deployment | Central log-archive account / Separate namespaces and keys | Confidential | Independent demo write-only archive route and segregated namespace |
| HLD-V2-002-F08 | One codebase / Versioned build and reviewed plan | Local Docker Compose / Equivalent applicable controls | Internal | Same application with free local equivalents |
| HLD-V2-002-F09 | One codebase / Versioned build and reviewed plan | Static showcase / Public, synthetic, recorded | Public | Sanitised static frontend and recording only |
| HLD-V2-002-F10 | Owner approves each deploy / and separately each teardown | On-demand demo / Smaller, synthetic / No unauthorised deployment | Internal | Run-specific reviewed plan, approval and separately reviewed destroy plan |
