# SecureFlow AI — Project handbook

[Employer-facing README](../README.md) · [Codex instructions](../AGENTS.md) · [AI threat model](AI-THREAT-MODEL.md)

**Security-first invoice management, fraud-risk detection and AI-assisted financial workflows**

**Document version:** 1.0 (16 December 2026), migrated from README v1.4

**Change history**
- v1.0 — 16 December 2026: Consolidated company, requirements, roles and HLD/DLD baseline (commit `54cb8a8`).
- v1.1 — 16 December 2026: Owner-approved production-first operating rule, deployment profiles, production deployment view and security parity; no feature or technology changes.
- v1.2 — 16 December 2026: Added ADRs, shared infrastructure implementation plan, per-profile cost management and demonstration/teardown runbook. Documentation only.
- v1.3 — 16 December 2026: Owner-approved workload-led technology decisions ADR-022–030; ECS/Fargate selected for design, Kinesis deferred. Public ticket references retain IDs without private workspace URLs.
- v1.4 — 16 December 2026: Owner-approved Option B, AI trust boundary and OWASP/ATLAS threat model; appended FR-024–026, NFR-025–034 and DLD-014–016. All are design-only.
- Handbook v1.0 — 16 December 2026: Moved the full detailed README v1.4 baseline to this handbook; retained all content, IDs and version history. The root README now summarises this handbook.

> **Project status:** Requirements and governance in progress. Architecture and detailed designs below are proposed, not deployed or verified. This repository contains the planning baseline for the core SecureFlow AI platform; approval of this documentation does not constitute approval to implement features, spend money or deploy.

## Contents

- [Company and product vision](#company-and-product-vision)
- [Product scope and user roles](#product-scope-and-user-roles)
- [Company roles and accountability](#company-roles-and-accountability)
- [High-level design (HLD)](#high-level-design-hld)
- [Deployment profiles](#deployment-profiles)
- [Reusable infrastructure and cost management](#reusable-infrastructure-and-cost-management)
- [Demonstration runbook](#demonstration-runbook)
- [Detailed-level designs (DLDs)](#detailed-level-designs-dlds)
- [Requirements register](#requirements-register)
- [Jira delivery plan](#jira-delivery-plan)
- [Security, testing and quality gates](#security-testing-and-quality-gates)
- [Development roadmap](#development-roadmap)
- [Decisions, risks and next actions](#decisions-risks-and-next-actions)
- [Working with OpenAI Codex](#working-with-openai-codex)

## Company and product vision

SecureFlow AI is a London, UK, FinTech and Cybersecurity initiative helping freelancers, accountants and small businesses securely manage invoices, identify fraudulent payment requests and protect financial information.

The application is intended to let organisations upload and manage invoices, flag duplicates and suspicious supplier bank-detail changes, and review and approve payment requests. A separate staff administration portal supports platform operations. An AWS Bedrock assistant is intended to explain flagged invoices, identify potential fraud risks and recommend next steps. The final payment decision must remain with an authorised human; the MVP will simulate approvals, not execute real payments.

**Primary security risk:** cross-tenant data exposure through APIs, access controls, document storage, retrieval or AI interactions. Tenant isolation is a release-blocking requirement.

| Workstream | Scope | Position |
|---|---|---|
| Project 1 — SecureFlow AI | Core multi-tenant invoice and fraud-risk platform | Requirements and governance; proposed HLD/DLD |
| Project 2 — SecureFlow AI (second workstream) | Separate initiative; specification not verified in available materials | Unknown; preserve separate backlog and milestones until its source documents are available |

This handbook describes Project 1. It does not merge the two projects or infer the second project's purpose.

**Operating rule — Design for Production, Deploy on Demand.** One production architecture, one application codebase and shared infrastructure modules; runtime profiles change configuration and capacity, not security. Local development remains free by default. The full production estate is designed and documented, not provisioned. A live demo is created only for an authorised run and destroyed only with separate run-specific authorisation. The persistent showcase is a public static frontend and recorded walkthrough derived from the same project, not a live customer application.

**Intended portfolio description, when supported by implementation evidence:** “Designed for production, built by me, deployed on demand for demonstration.” The current repository is still a documentation baseline.

## Product scope and user roles

### Proposed MVP

| Capability | Expected outcome |
|---|---|
| Public website and login | Public company page plus secure registration, authentication and recovery |
| Customer workspace | Two synthetic customer organisations with isolated users, invoices and documents |
| Invoice management | Upload documents and maintain invoice, supplier and approval records |
| Fraud signals | Deterministic duplicate detection and changed supplier bank-detail flags, with reasons |
| Approval workflow | Authorised human review, rejection or simulated approval; no real payment execution |
| Staff administration | Separate staff portal with platform-level controls and least-privilege access |
| AI assistant | Read-only, tenant-scoped explanations via Amazon Bedrock; Option B: implement only after the secure core is verified |
| Public API | Documented, versioned, internet-accessible REST API; tenant-scoped authentication and authorisation |
| Security telemetry | Structured JSON events for login success/failure, access denied, workflow decisions and security alerts |

These domain features refine the existing generic workflow baseline (especially FR-004, FR-006, FR-019–022); confirm their scope and acceptance criteria under KAN-79/80. Generic vulnerability reporting, security reports and incident reporting may be operational rather than customer-facing features; no automatic MVP expansion.

### Product access roles (proposed)

| User role | Permitted responsibilities | Restrictions |
|---|---|---|
| Platform administrator | Platform settings, organisation lifecycle and operational metadata in separate staff portal | No routine access to customer invoice contents; exceptional access requires separate approval and audit |
| Organisation administrator | Manage membership and organisation settings within own tenant | Cannot access other tenants or self-grant platform authority |
| Finance member | Upload invoices, review own tenant's records and fraud flags, submit for approval, use AI assistant | Cannot approve own requests or elevate privileges |
| Approver | Review and approve/reject eligible invoices within own tenant | No self-approval; no unreviewed AI-authorised changes |

Role separation and combinations require formal approval. Every protected operation enforces permission and tenant membership server-side; UI visibility does not grant access.

## Company roles and accountability

Logical roles, not separate employees or automatically running agents. Jira uses `role-*` labels; actual assignee accounts are unchanged. Security is shared across all roles.

| Role | Jira label | Responsibilities | Engineering / governance tickets |
|---|---|---|---|
| Founder / CEO | role-founder | Business scope, budget, material risk and final human approval | KAN-79, KAN-80 |
| CTO | role-cto | Technical strategy, standards, architecture decisions, Codex boundaries and release readiness; AI recommends, human approves | KAN-81, KAN-82, KAN-88, KAN-101 |
| Product Manager | role-product-manager | Requirements register, roadmap, prioritisation, acceptance criteria and RACI | KAN-4, KAN-13, KAN-83 |
| Solutions Architect | role-solutions-architect | Architecture, data flows, trust boundaries, system threat model and capacity design | KAN-6, KAN-14, KAN-15, KAN-99 |
| Software Engineer | role-software-engineer | Secure frontend/backend, identity, API, data model, tests and remediation | KAN-5, KAN-7, KAN-8, KAN-16–18, KAN-20–23 |
| AI Engineer | role-ai-engineer | Model integration, retrieval, evaluations, latency and cost | KAN-9, KAN-24, KAN-94 |
| DevSecOps Engineer | role-devsecops | Secure CI/CD, repository controls, scanning, supply chain, evidence and release gates | KAN-11, KAN-28, KAN-29, KAN-90–92 |
| AI Security Engineer | role-ai-security | AI threats, adversarial evaluation, prompt injection, leakage and agent permissions | KAN-25, KAN-89, KAN-93 |
| Cloud Security Engineer | role-cloud-security | IAM, network, IaC, encryption, backup and infrastructure cost controls | KAN-10, KAN-26, KAN-27, KAN-98 |
| QA Engineer | role-qa | Acceptance criteria, independent-as-practical verification, regression and security evidence | KAN-19, KAN-31, KAN-95 |
| SecOps Engineer | role-secops | Monitoring design, alerts, vulnerability management, incident response and feedback | KAN-12, KAN-30, KAN-96, KAN-97 |
| GRC Lead | role-grc | Policies, privacy, governance, risk register, third-party review and evidence | KAN-84–87, KAN-100 |

### Accountability
One primary responsible role per ticket; identify accountable human and reviewers before implementation. Product Manager owns product requirements, CTO coordinates technical standards, Founder retains human authority for scope, material risk, spending, privileges and releases. QA and relevant security specialists verify evidence separately from implementation as far as practical. Formal RACI is pending KAN-83; these are not independent approval accounts.

### Lifecycle
Planning: Founder, Product, GRC, security specialists. Design: CTO, Architect, Cloud and AI Security. Build: Software, AI, DevSecOps. Verify: QA and security specialists. Deploy: DevSecOps and Cloud, authorised human approval. Operate and monitor: SecOps with engineering remediation. Feed findings into Jira continuously.

These are engineering and governance responsibilities, not application user roles. They are logical role labels, not extra employees, autonomous agents or verified Jira assignees.

## High-level design (HLD)

**Design status:** proposed full production architecture for review in KAN-14/15, after scope and requirement decisions. Develop the same modular application locally first; design for production from the outset and deploy on demand for an approved demonstration only. Use draw.io to formalise the approved system diagram and trust boundaries. The existing logical diagram below represents the production system's application and data flows, not a deployed environment.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#e8f0fe","primaryTextColor":"#172033","primaryBorderColor":"#64748b","lineColor":"#64748b","textColor":"#334155","secondaryColor":"#e0f2fe","tertiaryColor":"#f1f5f9","clusterBkg":"#f8fafc","clusterBorder":"#b91c1c","titleColor":"#334155","edgeLabelBackground":"#f8fafc","fontFamily":"Arial","fontSize":"14px","actorBkg":"#e8f0fe","actorBorder":"#64748b","actorTextColor":"#172033","actorLineColor":"#64748b","signalColor":"#475569","signalTextColor":"#172033","labelBoxBkgColor":"#e2e8f0","labelBoxBorderColor":"#64748b","labelTextColor":"#172033","loopTextColor":"#172033","noteBkgColor":"#fef3c7","noteTextColor":"#172033","noteBorderColor":"#b45309"}}}%%
flowchart TD
    U["Customer tenants A / B"] --> EDGE["Public HTTPS / ALB + ACM"]
    STAFF["Authorised staff"] --> EDGE
    CLI["Authorised API client"] --> EDGE
    EDGE --> WEB["React site / workspace / staff portal"]
    WEB --> ID["Identity provider + MFA"]
    WEB --> API
    EDGE --> API
    ID --> API
    subgraph APP["Application trust boundary"]
        API["FastAPI: verify token, role, tenant"] --> SVC["Invoices, flags, human approvals"]
        SVC --> Q["SQS: jobs + DLQ"]
        Q --> L["Lambda: validate / process"]
    end
    subgraph DATA["Data trust boundary"]
        DB[("RDS PostgreSQL: tenant records")]
        S3[("Private S3: validated documents")]
        KB[("PostgreSQL / pgvector: tenant knowledge")]
    end
    SVC --> DB
    SVC --> S3
    L --> DB
    L --> S3
    L --> KB
    subgraph AI["AI trust boundary — read only"]
        CHAT["Chat service: verified caller context"] --> IN["Input guardrails"]
        IN --> RET["Authorised retrieval / tools"]
        RET --> MODEL["Bedrock models"]
        MODEL --> OUT["Output checks / guardrails"]
        OUT --> CHAT
    end
    API --> CHAT
    RET --> KB
    RET --> DB
    CHAT --> AUD
    API --> AUD
    SVC --> AUD
    L --> AUD
    subgraph OPS["Security operations trust boundary"]
        AUD["Redacted audit events"]
        AUD --> MON["CloudWatch / security findings"]
    end
    style APP fill:#f8fafc,stroke:#b91c1c,stroke-width:2px,stroke-dasharray:6 4,color:#172033
    style DATA fill:#f8fafc,stroke:#b91c1c,stroke-width:2px,stroke-dasharray:6 4,color:#172033
    style AI fill:#eff6ff,stroke:#b91c1c,stroke-width:2px,stroke-dasharray:6 4,color:#172033
    style OPS fill:#f8fafc,stroke:#b91c1c,stroke-width:2px,stroke-dasharray:6 4,color:#172033
```

Trust boundaries: public internet to authenticated API; identity and tenant-policy enforcement to application services; tenant partitions in data and retrieval; application-to-cloud storage and managed model; operational access to monitoring. Tenant IDs must derive from verified identity and membership, never from an untrusted request alone.

### Production deployment view (proposed, not deployed)

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#e8f0fe","primaryTextColor":"#172033","primaryBorderColor":"#64748b","lineColor":"#64748b","textColor":"#334155","secondaryColor":"#e0f2fe","tertiaryColor":"#f1f5f9","clusterBkg":"#f8fafc","clusterBorder":"#b91c1c","titleColor":"#334155","edgeLabelBackground":"#f8fafc","fontFamily":"Arial","fontSize":"14px","actorBkg":"#e8f0fe","actorBorder":"#64748b","actorTextColor":"#172033","actorLineColor":"#64748b","signalColor":"#475569","signalTextColor":"#172033","labelBoxBkgColor":"#e2e8f0","labelBoxBorderColor":"#64748b","labelTextColor":"#172033","loopTextColor":"#172033","noteBkgColor":"#fef3c7","noteTextColor":"#172033","noteBorderColor":"#b45309"}}}%%
flowchart TD
    USERS["Customers, staff, API clients"] --> ENTRY["HTTPS ALB / ACM"]
    subgraph WORKLOAD["Production workload account"]
        ENTRY --> AUTH["Verified identity + MFA + RBAC"]
        ECR["ECR approved images"] --> ECS1
        ECR --> ECS2
        subgraph PRIVATE["Private application network"]
            AUTH --> ECS1["ECS Fargate — zone A"]
            AUTH --> ECS2["ECS Fargate — zone B"]
            ECS1 --> Q["SQS + DLQ"]
            ECS2 --> Q
            Q --> L["Lambda event jobs"]
        end
        subgraph DATA["Private data boundary"]
            DB[("RDS PostgreSQL / pgvector")]
            STORE[("Private encrypted S3")]
            BK["Encrypted backup / recovery"]
            DB --> BK
            STORE --> BK
        end
        ECS1 --> DB
        ECS2 --> DB
        ECS1 --> STORE
        ECS2 --> STORE
        L --> DB
        L --> STORE
        subgraph AI["AI zone"]
            CHAT["Chat service on ECS"] --> GUARD["Input guardrails"]
            GUARD --> RET["Tenant retrieval / tools"]
            RET --> MODEL["Bedrock foundation model"]
            MODEL --> OUT["Output guardrails"]
        end
        ECS1 --> CHAT
        ECS2 --> CHAT
        RET --> DB
        L --> KB["Authorised embedding pipeline"]
        KB --> DB
        KMS["KMS / Secrets Manager / IAM"] -.-> ECS1
        KMS -.-> ECS2
        KMS -.-> L
    end
    subgraph OPS["Security and operations boundary"]
        AUD["Redacted logs / alerts"]
        AUD --> SEC["GuardDuty / Security Hub"]
        REST["Controlled restore verification"]
    end
    AUTH --> AUD
    ECS1 --> AUD
    ECS2 --> AUD
    L --> AUD
    CHAT --> AUD
    BK --> REST
    style WORKLOAD fill:#f8fafc,stroke:#b91c1c,stroke-dasharray:6 4,color:#172033
    style PRIVATE fill:#eff6ff,stroke:#b91c1c,stroke-dasharray:6 4,color:#172033
    style DATA fill:#f8fafc,stroke:#b91c1c,stroke-dasharray:6 4,color:#172033
    style AI fill:#eff6ff,stroke:#b91c1c,stroke-dasharray:6 4,color:#172033
    style OPS fill:#f8fafc,stroke:#b91c1c,stroke-dasharray:6 4,color:#172033
```

Production requires private application and data resources, TLS at approved boundaries, least-privilege service identities, encrypted storage and backups, central security monitoring, controlled network egress and a resilient multi-zone design. Detailed network, capacity, availability, account and disaster-recovery decisions remain open; ingress and compute design choices are recorded in ADR-022/029/030; this diagram expresses the full production target, not selected service SKUs or verified infrastructure. The demo uses the same cloud modules and application artefacts with capacity and account settings adjusted, not a separate architecture. RTO/RPO and capacity targets remain subject to KAN-98/99; availability differences and residual account-level risk must be accepted for the specific demo run.

### Proposed technology choices

| Layer | Candidate | Rationale / constraint |
|---|---|---|
| Frontend | React / TypeScript | Public site, customer workspace and separately routed staff portal |
| Ingress / TLS | Application Load Balancer / AWS Certificate Manager | Public HTTPS termination and routing to the private workload; ADR-029/030 |
| Container workload | Amazon ECS on AWS Fargate | One container orchestrator for long-lived APIs and chat service; ADR-022 |
| Image registry | Amazon ECR | Scan and deploy approved immutable image artefacts; ADR-023 |
| Event-driven processing | AWS Lambda | Bounded document-validation and indexing work triggered by events, not a second API platform; ADR-024 |
| Asynchronous work | Amazon SQS | Decoupled jobs, retry handling, idempotency and dead-letter queue; ADR-025 |
| Streaming | Kinesis deferred | No justified high-volume streaming requirement; ADR-026 |
| Backend | Python / FastAPI | Modular REST service with validation, authorisation and typed contracts |
| Identity | Amazon Cognito or approved established authentication library | Validate identity design and MFA requirements; no custom cryptographic protocols |
| Structured data | PostgreSQL; Amazon RDS for PostgreSQL design choice | Relational integrity, tenant-aware queries and defence-in-depth row policies; sizing/version pending |
| Knowledge base | PostgreSQL with pgvector | Application-managed tenant-scoped retrieval; no separate vector platform; ADR-027 |
| Unstructured data | Private S3; local compatible storage for development | Scoped object access, metadata validation and lifecycle policies |
| AI | Amazon Bedrock / Bedrock Guardrails | Foundation and embedding models, input/output assessment; model, region, provider assessment and cost approval outstanding; ADR-007/028 |
| Local development | Docker Compose | Reproducible synthetic-data environment before cloud deployment |
| Infrastructure | Terraform | Versioned IaC, least privilege, isolated environments and cost controls |
| Delivery | GitHub Actions; CodeQL, Trivy, Gitleaks and dependency checks | Proposed shift-left CI/CD checks with evidence and release gates |
| Operations | CloudWatch; GuardDuty / Security Hub candidates | Proposed audit, monitoring and cloud security visibility |

Owner-approved workload-led design decisions are recorded in ADR-022–030. Previously open decisions (including identity, exact model, region, versions, sizing, cost and data terms) stay open; no service is implemented. No redundant platform: ECS/Fargate is the sole cloud container orchestrator, Lambda handles bounded events, SQS handles queues and PostgreSQL handles relational and vector data with separate roles/schemas. Kinesis is intentionally excluded pending measured need. Scope and acceptance remain subject to KAN-79/80, KAN-82 and KAN-100. No paid infrastructure before founder approval.

## Deployment profiles

| Configuration | Production | Demo | Showcase | Local |
|---|---|---|---|---|
| Purpose | Full commercial target design | Live technical demonstration | Persistent portfolio walkthrough | Development and verification |
| Lifecycle | Documented; not provisioned | Create before an authorised run; destroy afterwards with separate authorisation | Always available once published | Start and stop as needed |
| Application | Shared production codebase | Same build, configuration only | Static public frontend from shared source and recorded walkthrough | Same application code and contracts |
| Infrastructure | Full resilient architecture, approved production account structure | Same Terraform modules, single dedicated account, small sizes | No application backend or database | Docker Compose; no AWS required by default |
| Data | Future authorised customer data only after commercial readiness | Synthetic organisations and invoices only | Public synthetic content only | Synthetic fixtures only |
| AI | AWS Bedrock, model/region pending | Same intended Bedrock integration and controls, bounded usage | Clearly labelled recording; no live AI service | Offline fixtures in test harness only; live Bedrock exercised in authorised demo |
| Security | Mandatory baseline | Same mandatory baseline | Public content only, no protected functionality, credentials or customer data; HTTPS and secure publishing | Same applicable baseline with real authentication/MFA and local equivalents; managed AWS controls not proven locally |
| Accepted limitations | Production design not yet implemented or verified | Lower throughput, resilience and account-level separation — see below | No interactive secure application or live verification | Cannot validate cloud-managed protections or real model behaviour offline |

### Demo configuration differences and accepted risk

| Change from production | Reason | Residual risk / required safeguard |
|---|---|---|
| Single dedicated AWS account instead of full production account topology | Lower setup overhead and on-demand provisioning | Reduced account-level blast-radius separation; retain separate least-privilege roles, tenant boundaries, controlled audit access and distinct state; approve residual risk for the run |
| Smaller compute and database capacity, reduced replica/standby count where supported | Short-lived, low-concurrency synthetic workload | Lower capacity, availability and recovery performance; keep encryption, private networking, monitoring, backup/restore controls and tenant isolation; document untested production resilience |
| Bounded storage, concurrency, AI consumption and runtime | Predictable demonstration scope and spending | Lower performance and duration; do not relax MFA, authorisation, audit, encryption, data protection or alerting |
| Destroy demo estate following explicit authorisation | Avoid ongoing demo infrastructure costs | Preserve approved redacted verification evidence and logs per retention policy; separate teardown approval and residual-resource checks required |

Only configuration differences are permitted; no profile-specific code path may weaken security. If a demo cannot maintain a required security control, it must not be deployed. Production is never created as a side effect of demo operations. Showcase and local are not alternate production architectures: the former publishes only public content from the common frontend; the latter runs the common application with local service equivalents. No fake authentication or simulated success on a live route. Local fixture model responses belong in the test harness and must not be represented as real Bedrock results.

## Reusable infrastructure and cost management

### Shared infrastructure plan

Future implementation, subject to the existing KAN-14/15, KAN-26/27, KAN-79/80 and relevant ADR gates. This is a proposed directory layout, not a claim that these files or resources exist. Do not create infrastructure or scripts as part of this documentation update.

```text
infra/
├── main.tf
├── variables.tf
├── outputs.tf
├── modules/
│   ├── networking/
│   ├── compute/
│   ├── database/
│   ├── identity/
│   ├── storage/
│   ├── security/
│   └── monitoring/
└── environments/
    ├── production.tfvars
    └── demo.tfvars
```

| Configuration boundary | Proposed behaviour |
|---|---|
| Root and modules | Both AWS profiles use the same Terraform root/module contracts and version-pinned references; production-oriented secure defaults. No duplicate infrastructure or demo-specific application branches. |
| Per-profile settings | Only non-sensitive capacity, availability, account/region, naming, usage and runtime settings vary; validate profile/account/region explicitly. Security invariant flags cannot be switched off. |
| State and credentials | Separate protected, encrypted and access-controlled state per deployment/profile; lock state and restrict credentials to the intended account and role. Never reuse production state or credentials for a demo. Do not create a state backend or account without authorisation. |
| Version control | Existing .gitignore excludes all tfvars; a future narrow exception for the two reviewed non-sensitive profile files is required. Keep actual secrets, state, override files and sensitive plan artefacts out of Git. Do not store credentials in profile files; use approved secret handling and least-privilege credentials. |
| Local | Docker Compose starts the shared application with equivalent local services and synthetics; real MFA and security enforcement remain required; no cloud spend by default. |
| Showcase | Build only the public frontend and approved static assets from the same source, without protected routes or credentials. Use a separately authorised static publication process; never expose the private API or present fixtures as live functionality. |

### Cost by profile (planning targets, not current prices)

| Profile | Budget / cost position | Estimation basis |
|---|---|---|
| Production | £0 for unprovisioned production infrastructure; projected monthly running cost TBD before any deployment decision | Model full resilient design for 730 hours/month, compute and database replicas, storage/backups, ingress/egress, identity, key and secret use, security monitoring, logs and expected Bedrock tokens |
| Demo | Target no more than £15 per approved run and £30 per month; actual costs not quoted or approved | Same cloud modules at minimal sizes, time from provisioning through confirmed teardown, bounded AI requests, storage/net transfer/logging, billing minima and any retained resources |
| Showcase | Target £0/month; optional hosting, video bandwidth or domain costs require separate approval | Static public portfolio hosting and redacted recorded walkthrough; no application backend |
| Local | Target £0 additional cloud spend | Laptop and local software; no default AWS access or paid model calls; hardware/electricity not included |

The proposed spending targets are planning controls, not guaranteed caps or permission to purchase. Before each demo, obtain a dated line-item estimate in GBP (record original currency, exchange-rate assumption, applicable tax, region, model, sizes, runtime, storage, data transfer and logging), including residual charges after teardown. Use the [AWS Pricing Calculator](https://calculator.aws/) and approved provider pricing. Do not assume credits or temporary free tiers. Production sizing and model are unresolved, so no invented production monthly price. If the demo estimate exceeds the agreed budget, reduce only non-security capacity or duration, seek approval or use the recorded fallback; never disable controls to save money.

### Budget controls and tagging — KAN-27

- Set account/profile and, where available, activated cost-allocation-tag budgets and alerts at 50%, 80% and 100% of the agreed budget before an approved demo. Confirm billing-access permission, delivery recipient and an alert test; alerts may arrive after costs accrue and are not hard spending caps ([AWS Budgets documentation](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)).
- Apply inherited tags to taggable resources: `Project=SecureFlow-AI`, `Environment=production|demo`, `Owner=<approved-owner>`, `ManagedBy=Terraform`, `DemoRunId=<unique-run-id>` and `Expiry=<UTC-time>` where applicable. Use approved non-sensitive owner identifiers; expiry is a review reminder, not unattended deletion authority. Activate the chosen cost-allocation tag keys with approved billing access and verify tagging coverage.
- Bound billable runtime, concurrency, AI requests/tokens, document sizes and data-transfer usage. Record provisioning and destruction timestamps. Audit unexpected resources and charges; if spend rises, stop new activity and request any necessary run-specific action. Do not automatically delete resources.
- Costs may persist for retained backups, logs, keys, state backends, domains, security services or other billing artefacts; track each deliberately and obtain approval for its retention or disposal. No resources are created or cost controls activated by this documentation.

## Demonstration runbook

**Design-only runbook** — KAN-27/31/95/101. No cloud action is authorised by this file; the owner must approve each specific deployment and each separate teardown. Production remains unprovisioned. The public portfolio describes the finished implementation as intended, not as a currently deployed service.

| Phase | Procedure | Verification / gate |
|---|---|---|
| Pre-flight | Identify demo run ID, duration, Git commit, intended AWS account/region, dedicated role, state, configuration, service quotas/model access, cost estimate and budget alerts; review version-pinned artefacts, CI/test/scan reports and Terraform plan | Plan only the demo estate; current scoped credentials; synthetic fixtures; no blocking findings; no production resources in plan |
| Owner approval | Present intended runtime, estimated cost, profile differences and residual risks and exact apply plan; obtain explicit go for this run | Recorded owner approval for the deployment, not blanket cloud or teardown permission |
| Provision | Apply the reviewed demo plan using the same production modules and build; seed two synthetic organisations and test users with separate roles | Record resource IDs/tags and outputs; no sensitive output in public repo; verify private storage/data paths and security policy |
| Smoke test | Check HTTPS and service health, valid MFA and rejection without MFA, authorised roles, rejected self-approval, cross-tenant API/object/retrieval denial, database persistence, private document access, actual Bedrock answer and redacted audit/alert visibility | Record pass/fail with test evidence; any failed security or live functionality check blocks demonstration |
| Live walkthrough | Show public site, secure login and customer workspace; upload synthetic invoice, duplicate/changed supplier flags, tenant-scoped Bedrock explanation, independent approver's simulated decision; show organisation B denied access to A, separate staff portal and actual CI/CD/security gates and audit trail | Verify no actual payment, sensitive data or unapproved privilege; distinguish actual behaviour from design slides |
| Fallback | If pre-flight or smoke test fails, do not bypass controls; use a clearly labelled recorded successful walkthrough and design diagrams, or show design-only material until a successful recording exists | Redact accounts, tokens, personal details and identifying invoice data; include recorded date/build and label not live; no recording claimed before actual evidence |
| Teardown approval | Stop demo traffic, save approved redacted verification evidence and identify any retention obligations; review destruction plan, scoped run/state/account/region, retained resources and projected residual charges | Obtain separate explicit owner approval for this exact destruction run |
| Teardown | Use the reviewed one-command wrapper below only after approval; restrict to that run's resources and isolated state | Reconcile inventory, failed operations, persistent logs/backups/security services/state and expected charges. Preserve approved evidence and records; report anything not removed. |

### Live script (target 8–10 minutes)

1. **Architecture and security (1 minute):** explain the full production HLD and the smaller demo configuration; shared code and controls.
2. **Customer workflow (2 minutes):** log in with MFA as organisation A's finance member and create a synthetic invoice; display duplicate and suspicious supplier-detail signals.
3. **AI and approval (2 minutes):** obtain a real scoped Bedrock explanation; switch to an authorised independent approver for a simulated approval or rejection; show self-approval denied.
4. **Isolation and operations (2 minutes):** show organisation B denied access to A's invoice, document, API and AI retrieval; verify separate staff portal and redacted audit event.
5. **DevSecOps evidence (1–3 minutes):** show actual GitHub Actions gate results, IaC/scan evidence and monitoring, ending with the cost and controlled-teardown plan.

Demo-ready recording is a future deliverable: capture this script only after a successful authorised demo with verified controls. The always-on showcase may use GitHub Pages as a candidate for a non-commercial static project portfolio, subject to its usage policy; it is not for hosting the commercial SaaS or login. No publication is authorised by this documentation.

### One-command controlled demo teardown (future PowerShell interface)

Proposed entry point, **not yet created or runnable**:

```powershell
.\scripts\Destroy-Demo.ps1 -RunId <approved-demo-run-id>
```

The future wrapper must refuse production state, wrong account/region/profile, mismatched run IDs/tags, out-of-scope resources, missing approval or changed plans. Verify the caller, isolated state and exact reviewed destroy plan; require explicit operator confirmation of the approved run without auto-approve. Apply only the reviewed plan, not an account-wide deletion. Treat retention exclusions and non-Terraform resources separately; never silently delete logs, shared infrastructure or backups beyond the authorised scope. Export approved redacted evidence, confirm resource inventory against the plan and check billing after refresh. Report all survivors and any recurring charges. No unattended expiry-triggered destruction.

## Detailed-level designs (DLDs)

Each DLD is a proposed component contract, not an implementation claim. Refine it into acceptance criteria, data flows, error handling and tests before development.

| Design ID | Component / Jira trace | Proposed design and behaviour | Verification |
|---|---|---|---|
| DLD-001 | Authentication — KAN-16 | Managed identity or approved library; validate token signature, issuer, audience and expiry; recover securely; rate-limit failed logins; redact logs | Invalid/expired tokens denied, login and recovery tests, enforced MFA and invalid/missing-factor tests |
| DLD-002 | RBAC — KAN-17, KAN-21 | Default-deny role/permission map; staff routes require explicit staff permission; check object and action at service boundary; deny privilege escalation | Role matrix and forbidden action tests |
| DLD-003 | Tenant isolation — KAN-18, KAN-19 | Resolve tenant from trusted membership; scope every query/cache/job/document/retrieval operation; tenant-aware unique/FK constraints and row policies where applicable; reject unknown tenant | Two-tenant negative tests at every boundary; no cross-tenant results |
| DLD-004 | Invoice and fraud management — KAN-22, FR-006/019/020 | Validate supplier, currency, amount and invoice reference; check duplicates within a tenant; compare against approved supplier details; flag with reason; maintain status and history | Synthetic normal/duplicate/changed-bank cases; no cross-tenant matching |
| DLD-005 | Human approval — FR-019, NFR-005 | Explicit state machine; authorize approver; prohibit submitter from self-approval; transactionally record decision and audit event; reject stale transitions or retries safely | State, self-approval, concurrency and replay tests |
| DLD-006 | Document storage — KAN-22 | Private bucket; server-generated tenant-scoped object keys; validate size/type, quarantine until checks complete; authorise short-lived access; fail closed | Malicious/invalid uploads, guessed keys and cross-tenant download tests |
| DLD-007 | REST API — KAN-23 | Versioned endpoints; schemas, auth and scopes; enforce tenant filtering; bounded pagination, rate limits, idempotency and non-revealing errors | Contract tests, broken object-level authorisation and abuse tests |
| DLD-008 | AI assistant — KAN-24, KAN-25 | Authorise before retrieval; only tenant-scoped minimum context; treat documents as untrusted; redact sensitive fields; validate output; answer with evidence/uncertainty; no payment/write tools | Injection, fabricated answers, tenant leakage and model timeout tests |
| DLD-009 | Cloud and IaC — KAN-26, KAN-27 | Shared production/demo modules with isolated accounts/state as applicable and profile-specific configuration; private resources, TLS, KMS, least-privilege IAM, secret manager, budget and teardown; no live deployment or destruction without separate run-specific approval | IaC scans, policy review, budget/restore/failure tests |
| DLD-010 | CI/CD — KAN-28, KAN-29 | Scoped PRs, protected branches, least-privilege workflows, pinned dependencies/actions, automated tests/scans, SBOM and evidence; block policy violations | Known test finding blocks release; rollback proof |
| DLD-011 | Monitoring — KAN-30 | Structured audit events with timestamp, action, result, correlation ID and appropriate pseudonymous actor/tenant IDs; avoid invoice bodies, tokens and bank details; alert on denied access and anomalies | Event schema, log redaction and alert simulation |
| DLD-012 | QA and recovery — KAN-19, KAN-31, KAN-95, KAN-98 | Trace tests to FR/NFR; synthetic fixtures; negative paths and regression; validate backup/recovery and rollback; document residual risks | Reproducible evidence, relevant specialist review and human release gate |
| DLD-013 | Deployment profiles and security parity — KAN-14, KAN-26–29, KAN-95; NFR-001/002/012/017/021/022/024 | One production design/codebase and common cloud modules; capacity and account configuration only; static project showcase; local equivalents; enforce identical applicable security requirements and record capacity/resilience limitations | Profile policy checks; cross-tenant and MFA tests; isolated state and plan review; document cloud-only tests and absence of unauthorised resources |
| DLD-014 | Event-driven document processing — FR-026, KAN-22/26, ADR-024/025 | Authorised upload creates a tenant-bound job; private quarantine and SQS queue; bounded Lambda validation/processing; verify trusted job/document association, scan/approve before ingestion; transactional idempotency, bounded retries and DLQ; status visible only to permitted tenant | Reject forged job/tenant metadata and unvalidated file; duplicate delivery has no duplicate effect; simulate failure and authorised retry |
| DLD-015 | AI chat service and knowledge ingestion — FR-024/025, KAN-24/25, ADR-027/028 | Chat UI and service on ECS; resolve tenant from verified token and trusted membership; embed only authorised validated documents into PostgreSQL/pgvector using server-assigned tenant and document metadata; scoped conversation and retrieval; fixed read-only tools and Bedrock model | Two-tenant chat history and vectors, document provenance, deletion/index freshness, tool and timeout tests; only after secure core verification |
| DLD-016 | AI trust boundary, guardrails and authorisation — NFR-025–034, KAN-25/93/94/95 | Token/membership and object checks before context retrieval; guardrail input and final answer; independently assess retrieved text; validated allowlisted read-only tool requests with caller context, no model-controlled scope or write tools; treat output as untrusted, redact conversation logs, quotas and fail closed | Direct/indirect injection, cross-tenant retrieval, tool abuse, false claims, unavailable guardrails, log redaction and quota tests; record evidence before any authorised demo |

### AI assistant delivery gate — Option B (approved)

Design the assistant now. Implement it only after the secure core has been independently verified as far as practical: real authentication/MFA, token-derived tenant membership, server-side RBAC/object authorisation, tenant-separated database/document access, redacted audit logging and negative tests across two synthetic tenants. Product and security reviewers must accept the evidence and the owner authorises the next implementation activity. No real Bedrock invocation before explicit approved cloud action. A deferred AI service is not a missing control: do not expose a fake or insecure chat endpoint.

The AI zone is a distinct trust boundary: model proposals and retrieved documents are untrusted data, never authority. Server-side tenant filters and policy checks are mandatory even if prompts or guardrails allow a request. The knowledge base is application-managed PostgreSQL/pgvector with separate roles/schemas, not a global search; no provider-managed KB or second vector platform selected. Bedrock Guardrails assess input and output; retrieved content is separately validated, never treated as instruction. See [AI threat model](AI-THREAT-MODEL.md) for ten OWASP categories, ATLAS scenarios, requirement IDs and evidence gates.

### Proposed structured and unstructured data model

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#e8f0fe","primaryTextColor":"#172033","primaryBorderColor":"#64748b","lineColor":"#64748b","textColor":"#334155","secondaryColor":"#e0f2fe","tertiaryColor":"#f1f5f9","clusterBkg":"#f8fafc","clusterBorder":"#b91c1c","titleColor":"#334155","edgeLabelBackground":"#f8fafc","fontFamily":"Arial","fontSize":"14px","actorBkg":"#e8f0fe","actorBorder":"#64748b","actorTextColor":"#172033","actorLineColor":"#64748b","signalColor":"#475569","signalTextColor":"#172033","labelBoxBkgColor":"#e2e8f0","labelBoxBorderColor":"#64748b","labelTextColor":"#172033","loopTextColor":"#172033","noteBkgColor":"#fef3c7","noteTextColor":"#172033","noteBorderColor":"#b45309"}}}%%
erDiagram
    ORGANISATION ||--o{ MEMBERSHIP : has
    USER ||--o{ MEMBERSHIP : belongs
    ORGANISATION ||--o{ SUPPLIER : owns
    ORGANISATION ||--o{ INVOICE : owns
    SUPPLIER ||--o{ INVOICE : issues
    INVOICE ||--o{ DOCUMENT : contains
    INVOICE ||--o{ FRAUD_FLAG : receives
    INVOICE ||--o{ APPROVAL : reviewed
    ORGANISATION ||--o{ AUDIT_EVENT : records
```

Every tenant-owned entity stores an organisation identifier. Composite constraints prevent linking invoice, supplier, documents and decisions across organisations. Documents store private object references, not publicly accessible links. Approved supplier bank details are sensitive; minimise, encrypt and mask them. Membership determines roles. Audit events record actions, outcomes and references without financial payloads.

### Invoice lifecycle

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#e8f0fe","primaryTextColor":"#172033","primaryBorderColor":"#64748b","lineColor":"#64748b","textColor":"#334155","secondaryColor":"#e0f2fe","tertiaryColor":"#f1f5f9","clusterBkg":"#f8fafc","clusterBorder":"#b91c1c","titleColor":"#334155","edgeLabelBackground":"#f8fafc","fontFamily":"Arial","fontSize":"14px","actorBkg":"#e8f0fe","actorBorder":"#64748b","actorTextColor":"#172033","actorLineColor":"#64748b","signalColor":"#475569","signalTextColor":"#172033","labelBoxBkgColor":"#e2e8f0","labelBoxBorderColor":"#64748b","labelTextColor":"#172033","loopTextColor":"#172033","noteBkgColor":"#fef3c7","noteTextColor":"#172033","noteBorderColor":"#b45309"}}}%%
flowchart TD
    U["Authorised member uploads invoice"] --> V{"Validated and tenant-scoped?"}
    V -- No --> X["Reject or quarantine and audit"]
    V -- Yes --> S["Store record and verified document"]
    S --> F{"Duplicate or suspicious supplier change?"}
    F -- Yes --> FLAG["Flag for investigation"]
    F -- No --> R["Ready for human review"]
    FLAG --> R
    FLAG --> Q["Optional AI explanation"]
    Q --> R
    R --> G{"Authorised approver, not submitter?"}
    G -- No --> D["Deny and audit"]
    G -- Yes --> H{"Human decision"}
    H -- Reject --> J["Rejected"]
    H -- Needs review --> FLAG
    H -- Approve --> K["Simulated approval recorded"]
    J --> AUD["Audit event"]
    K --> AUD
```

### API contract (draft)

All protected endpoints require server-verified identity and tenant/object permission; the API must not expose cross-tenant existence or raw sensitive errors. Final schemas and scopes are pending KAN-23.

| Method and route | Intent | Allowed actor |
|---|---|---|
| GET /api/v1/invoices | List permitted invoices | Member, approver, authorised tenant admin |
| POST /api/v1/invoices | Create tenant invoice and metadata | Member with create permission |
| GET /api/v1/invoices/{id} | Retrieve authorised invoice | Permitted tenant user |
| POST /api/v1/invoices/{id}/documents | Upload document for validation | Member with upload permission |
| POST /api/v1/invoices/{id}/submit | Submit eligible invoice for review | Authorised member |
| POST /api/v1/invoices/{id}/decision | Review or approve/reject invoice | Independent approver |
| GET /api/v1/invoices/{id}/flags | Retrieve fraud flags | Permitted tenant user |
| POST /api/v1/assistant/query | Ask for scoped read-only explanations (Option B, deferred) | Permitted tenant user |
| GET /api/v1/invoices/{id}/processing-status | Retrieve authorised document-processing status | Permitted tenant user |

External API clients must have explicitly scoped credentials and rate limits; staff administration endpoints require separate permissions. No anonymous access to records.

## Requirements register

All entries below are proposed pending KAN-79/80 scope and acceptance criteria review. Jira is the live register; this is a versioned baseline. The original 23 functional and 24 non-functional requirements and role references are retained; 3 functional and 10 AI-specific non-functional requirements are appended (26 FR, 34 NFR, 60 total). New local requirement IDs are proposed for acceptance review; existing Jira keys below are related records, not new tickets or claimed assignments. No generic feature is automatically in MVP. Tenant isolation is mandatory. No customer data or production deployment until approved.

<details>
<summary><strong>Functional requirements (26)</strong></summary>

| ID | Requirement | Responsible role | Jira record |
|---|---|---|---|
| FR-001 | User registration and authentication | role-software-engineer | KAN-32 |
| FR-002 | Role-based access control | role-software-engineer | KAN-33 |
| FR-003 | User dashboard | role-software-engineer | KAN-34 |
| FR-004 | AI-powered application functionality | role-ai-engineer | KAN-35 |
| FR-005 | Input and output validation | role-software-engineer | KAN-36 |
| FR-006 | Security risk identification | role-ai-security | KAN-37 |
| FR-007 | Vulnerability reporting | role-software-engineer | KAN-38 |
| FR-008 | Security notifications and alerts | role-software-engineer | KAN-39 |
| FR-009 | User activity and audit logging | role-software-engineer | KAN-40 |
| FR-010 | Administrative controls | role-software-engineer | KAN-41 |
| FR-011 | Secure data management | role-software-engineer | KAN-42 |
| FR-012 | Security report generation | role-software-engineer | KAN-43 |
| FR-013 | External API integrations | role-software-engineer | KAN-44 |
| FR-014 | Security incident reporting | role-secops | KAN-45 |
| FR-015 | User data deletion and management | role-software-engineer | KAN-46 |
| FR-016 | Public company website | role-software-engineer | KAN-47 |
| FR-017 | Customer organisation management | role-software-engineer | KAN-48 |
| FR-018 | Multi-tenant customer workspaces | role-software-engineer | KAN-49 |
| FR-019 | Structured workflow data management | role-software-engineer | KAN-50 |
| FR-020 | Document upload, storage and retrieval | role-software-engineer | KAN-51 |
| FR-021 | AI-assisted document retrieval | role-ai-engineer | KAN-52 |
| FR-022 | Versioned REST API | role-software-engineer | KAN-53 |
| FR-023 | Account recovery | role-software-engineer | KAN-54 |
| FR-024 | Authenticated tenant-scoped conversation UI and history after verified secure core | role-ai-engineer | Related KAN-24/25; new Jira record not created |
| FR-025 | Caller-scoped allowlisted read-only AI tools for invoices, flags and approval status | role-ai-engineer | Related KAN-24/25; new Jira record not created |
| FR-026 | Tenant-scoped asynchronous processing status and controlled retries | role-software-engineer | Related KAN-22/26; new Jira record not created |

</details>

<details>
<summary><strong>Non-functional requirements (34)</strong></summary>

| ID | Requirement | Responsible role | Jira record |
|---|---|---|---|
| NFR-001 | Encryption in transit and at rest | role-cloud-security | KAN-55 |
| NFR-002 | Least privilege and secure access | role-cloud-security | KAN-56 |
| NFR-003 | Prompt injection protection | role-ai-security | KAN-57 |
| NFR-004 | Sensitive data leakage prevention | role-ai-security | KAN-58 |
| NFR-005 | Human oversight of high-risk AI actions | role-grc | KAN-59 |
| NFR-006 | Acceptable application response times | role-solutions-architect | KAN-60 |
| NFR-007 | Support increasing user demand | role-solutions-architect | KAN-61 |
| NFR-008 | Service availability targets | role-cloud-security | KAN-62 |
| NFR-009 | Graceful handling of system failures | role-software-engineer | KAN-63 |
| NFR-010 | Applicable regulatory and privacy obligations | role-grc | KAN-64 |
| NFR-011 | Modular, documented and testable code | role-cto | KAN-65 |
| NFR-012 | Centralised logging, metrics and monitoring | role-secops | KAN-66 |
| NFR-013 | Backup and disaster recovery | role-cloud-security | KAN-67 |
| NFR-014 | Dependency and software integrity verification | role-devsecops | KAN-68 |
| NFR-015 | Accessible and intuitive user experience | role-product-manager | KAN-69 |
| NFR-016 | Traceability of engineering and security decisions | role-grc | KAN-70 |
| NFR-017 | Mandatory security verification before releases | role-devsecops | KAN-71 |
| NFR-018 | Ongoing vulnerability detection and remediation | role-secops | KAN-72 |
| NFR-019 | AI accuracy and output reliability | role-ai-engineer | KAN-73 |
| NFR-020 | Secure use of Codex and AI-generated code | role-devsecops | KAN-74 |
| NFR-021 | Infrastructure and AI consumption cost efficiency | role-cto | KAN-75 |
| NFR-022 | Mandatory multi-tenant data isolation | role-solutions-architect | KAN-76 |
| NFR-023 | Incident detection and response targets | role-secops | KAN-77 |
| NFR-024 | Security verification against threat scenarios | role-qa | KAN-78 |
| NFR-025 | Assess direct/indirect prompt injection at input and retrieved context; fail closed on unsafe or unavailable checks | role-ai-security | Related KAN-25/93; new Jira record not created |
| NFR-026 | Minimise sensitive context and enforce verified tenant/caller scope for chat history | role-ai-security | Related KAN-25/93; new Jira record not created |
| NFR-027 | Verify AI dependencies, model and embedding provenance and approved versions | role-devsecops | Related KAN-29/94; new Jira record not created |
| NFR-028 | Validate source provenance, quarantine untrusted uploads and control vector ingestion and updates | role-ai-security | Related KAN-22/93; new Jira record not created |
| NFR-029 | Guardrail and validate model replies; render safely, no code execution, raw HTML or untrusted tool authority | role-ai-security | Related KAN-25/93; new Jira record not created |
| NFR-030 | Allow only explicit read-only tools with server-side caller/tenant/object checks; no payment or write tools | role-ai-security | Related KAN-25/93; new Jira record not created |
| NFR-031 | Keep secrets out of prompts and stored conversation/audit logs; redact content, limit access and retention | role-ai-security | Related KAN-25/30/86; new Jira record not created |
| NFR-032 | Require server-enforced tenant filtering, trusted tenant metadata and independently validated retrieved results; no global fallback | role-solutions-architect | Related KAN-18/25/93; new Jira record not created |
| NFR-033 | Evidence-grounded explanations with authorised source references or explicit insufficient evidence; no autonomous financial decisions | role-ai-engineer | Related KAN-94; new Jira record not created |
| NFR-034 | Bound requests, tokens, concurrency, processing time, usage and cost by caller/tenant; graceful refusal | role-ai-engineer | Related KAN-27/94/99; new Jira record not created |

</details>

### Traceability

Existing engineering tasks KAN-4–31 carry role and requirement labels where applicable. Requirement descriptions reference related engineering tasks or gaps. KAN-79–101 track governance and additional engineering gaps; refine dependencies and acceptance criteria before execution. Labels are not actual account assignments or native links. QA verifies measurable criteria, security specialists review relevant risks, and the Founder approves scope and material risks.

## Jira delivery plan

Jira is the live backlog and workflow system. The tables below are a documentation baseline of existing records, **not new tickets, assignments or status transitions**. Dependencies/gates are suggested planning relationships to validate before execution, not verified Jira issue links. Titles are concise descriptions; refer to Jira for exact wording and current status. Do not treat the first three placeholder records as completed deliverables.

<details>
<summary><strong>Epics (9)</strong></summary>

| Jira | Deliverable | Primary responsible role | Depends on / gate |
|---|---|---|---|
| KAN-4 | Product foundation and requirements | Product Manager | 79, 80 |
| KAN-5 | Authentication and RBAC | Software Engineer | 14, 15 |
| KAN-6 | Multi-tenant isolation | Solutions Architect | 79, 80; 14, 15 |
| KAN-7 | Public website, customer workspace and admin portal | Software Engineer | 5, 6 |
| KAN-8 | Structured data, documents and API | Software Engineer | 6 |
| KAN-9 | AI assistant integration | AI Engineer | 8, 25, 100 |
| KAN-10 | Cloud infrastructure and IaC | Cloud Security Engineer | 14, 15, 27 |
| KAN-11 | DevSecOps and supply chain | DevSecOps Engineer | 81, 88 |
| KAN-12 | Monitoring and operational readiness | SecOps Engineer | 11, 30, 31 |

</details>

<details>
<summary><strong>Engineering tasks (19)</strong></summary>

| Jira | Deliverable | Primary responsible role | Depends on / gate |
|---|---|---|---|
| KAN-13 | Define MVP, personas and acceptance criteria | Product Manager | 79, 80 |
| KAN-14 | HLD, architecture and data-flow diagram | Solutions Architect | 13 |
| KAN-15 | STRIDE threat model and trust boundaries | Solutions Architect | 14 |
| KAN-16 | Registration, login and account recovery | Software Engineer | 14, 15 |
| KAN-17 | Product roles and server-side authorisation | Software Engineer | 16 |
| KAN-18 | Tenant model and access policies | Software Engineer | 14, 17 |
| KAN-19 | Cross-tenant negative tests | QA Engineer | 17, 18, 22, 23, 25 |
| KAN-20 | Public site and customer workspace | Software Engineer | 16, 17 |
| KAN-21 | Separate staff admin portal | Software Engineer | 17, 18 |
| KAN-22 | Relational schema and private document storage | Software Engineer | 18 |
| KAN-23 | Versioned REST API | Software Engineer | 17, 18, 22 |
| KAN-24 | Managed AI assistant integration | AI Engineer | 22, 25, 100 |
| KAN-25 | Secure prompts, retrieval and output handling | AI Security Engineer | 15, 18, 89 |
| KAN-26 | Terraform and least-privilege cloud environment | Cloud Security Engineer | 14, 15, 27 |
| KAN-27 | Budgets, alerts and teardown plan | Cloud Security Engineer | Founder spending approval |
| KAN-28 | GitHub Actions quality and security pipeline | DevSecOps Engineer | 81, 88, 90 |
| KAN-29 | Security gates and SBOM | DevSecOps Engineer | 28 |
| KAN-30 | Audit logs, monitoring and alerts | SecOps Engineer | 15, 26 |
| KAN-31 | Release validation and incident exercise | QA Engineer | 19, 29, 30, 95, 97 |

</details>

<details>
<summary><strong>Governance and additional engineering tasks (23)</strong></summary>

| Jira | Deliverable | Primary responsible role | Depends on / gate |
|---|---|---|---|
| KAN-79 | Approve product vision and MVP scope | Founder / CEO | Human approval |
| KAN-80 | Approve FR/NFR and measurable acceptance criteria | Founder / CEO | 79 |
| KAN-81 | Technical standards | CTO | 79 |
| KAN-82 | Architecture decision process | CTO | 81 |
| KAN-83 | Formal RACI | Product Manager | 79 |
| KAN-84 | Information security policies | GRC Lead | 79 |
| KAN-85 | Risk register | GRC Lead | 15, 84 |
| KAN-86 | Privacy and data protection | GRC Lead | 79, 84 |
| KAN-87 | AI governance | GRC Lead | 79, 86 |
| KAN-88 | Codex permissions and boundaries | CTO | 81, 84 |
| KAN-89 | Secure AI development standards | AI Security Engineer | 87, 88 |
| KAN-90 | GitHub branch protection | DevSecOps Engineer | 81, 88 |
| KAN-91 | Secret scanning | DevSecOps Engineer | 28 |
| KAN-92 | DAST in authorised environments | DevSecOps Engineer | 28, deployed test environment |
| KAN-93 | AI threat model | AI Security Engineer | 15, 89 |
| KAN-94 | AI accuracy and safety evaluation | AI Engineer | 24, 25, 93 |
| KAN-95 | FR/NFR verification plan | QA Engineer | 80, 15 |
| KAN-96 | Vulnerability management | SecOps Engineer | 29, 30 |
| KAN-97 | Incident response playbook | SecOps Engineer | 85, 30 |
| KAN-98 | Backup/restore and recovery objectives | Cloud Security Engineer | 80, 26 |
| KAN-99 | Measurable performance and availability targets | Solutions Architect | 80 |
| KAN-100 | Third-party/provider evaluation | GRC Lead | 79, 86, 87 |
| KAN-101 | Production readiness approval pack | CTO | 31, 94–99; human approval |

</details>

### Delivery sequence

1. Approve scope and reconciled FR/NFR (KAN-79/80).
2. Confirm product roles, RACI, measurable acceptance criteria and technical/Codex boundaries (KAN-81–83, KAN-88, KAN-95).
3. Refine architecture, DLDs, data flows and threat models (KAN-14/15, KAN-93).
4. Establish local synthetic test fixtures, secure CI/CD and tenant/auth foundations.
5. Implement the core invoice workflow, API and document processing incrementally, verifying tenant isolation at each boundary. Under Option B, integrate the AI assistant only after MFA, authorisation, tenant isolation, secure retrieval foundations and audit tests are evidenced and the owner approves proceeding.
6. Release only after documented verification, risk decisions and run-specific human approval. Keep production documented and unprovisioned; demo only on demand.

## Security, testing and quality gates

Security is continuous from discovery through operation, not a final-stage add-on.

### Mandatory security parity

| Control | Production | Demo | Local / applicable application behaviour |
|---|---|---|---|
| Authentication and MFA | Required | Required | Required; real identity/MFA, no bypass |
| Authorisation and independent approval | Required | Required | Required |
| Tenant separation across data, files, caches and AI | Required | Required | Required |
| Encryption in transit and at rest | Required | Required | Required; local equivalents, encrypted persistent storage and trusted TLS |
| Least privilege and secrets management | Required | Required | Required; scoped runtime access, no committed secrets |
| Redacted audit events and security monitoring | Required | Required | Required; verify equivalent event and alert behaviour where applicable |
| Read-only authorised AI retrieval and output validation | Required | Required | Required when exercised; offline fixture tests are not managed-model assurance |
| Automated security gates | Required | Required | Required for applicable tests |

Showcase publishes only public static content and a redacted recording, uses secure publication/HTTPS and never collects credentials, exposes protected APIs or stores private records. It is not an exemption for a running protected application. The actual local identity provider and encryption/monitoring equivalents must be approved and verified before calling local ready; no new technology selection is implied. Compare cloud plans against the same invariant policies, run positive/negative MFA and object authorisation tests with both synthetic tenants and reject any weakened configuration. Evidence for local tests must be distinguished from the live demo's AWS evidence. No “if demo: skip security”, test tokens on protected endpoints, trust of caller-supplied tenant IDs, disabled logging, public storage, or hard-coded secrets.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#e8f0fe","primaryTextColor":"#172033","primaryBorderColor":"#64748b","lineColor":"#64748b","textColor":"#334155","secondaryColor":"#e0f2fe","tertiaryColor":"#f1f5f9","clusterBkg":"#f8fafc","clusterBorder":"#b91c1c","titleColor":"#334155","edgeLabelBackground":"#f8fafc","fontFamily":"Arial","fontSize":"14px","actorBkg":"#e8f0fe","actorBorder":"#64748b","actorTextColor":"#172033","actorLineColor":"#64748b","signalColor":"#475569","signalTextColor":"#172033","labelBoxBkgColor":"#e2e8f0","labelBoxBorderColor":"#64748b","labelTextColor":"#172033","loopTextColor":"#172033","noteBkgColor":"#fef3c7","noteTextColor":"#172033","noteBorderColor":"#b45309"}}}%%
flowchart LR
    P["Plan and threat model"] --> C["Code on scoped branch"]
    C --> PR["Pull request and peer review"]
    PR --> T["Tests: unit, integration, tenancy"]
    T --> S["SAST, SCA, secrets, IaC, container scans"]
    S --> G{"Policy and evidence pass?"}
    G -- No --> C
    G -- Yes --> A["Authorised release approval"]
    A --> D["Deploy to approved environment"]
    D --> M["DAST, monitoring and incident response"]
    M --> P
```

| Security concern | Proposed control | Required evidence before release |
|---|---|---|
| Cross-tenant data exposure | Server-side membership and object authorisation, tenant-scoped DB/storage/retrieval/cache, deny by default | Negative tests using two synthetic tenants; zero unauthorised disclosure in tested scenarios |
| Broken access control | Explicit permissions, independent approver, separate staff portal, enforced MFA | Role/action matrix, access denied and MFA enforcement tests, no self-approval |
| Fraud and false positives | Tenant-specific duplicate and supplier-change flags with evidence, human decision | Synthetic fraud and benign test cases; accuracy criteria approved |
| Prompt injection and data leakage | Untrusted document handling, scoped retrieval, read-only tools, minimal redacted context, output validation | Adversarial prompts and documents; no unauthorised retrieval or write action |
| File handling | Private storage, validation, scanning/quarantine and bounded access | Invalid files rejected; no unauthorised object access |
| Supply chain | Pinned dependencies/actions, scans, SBOM, protected PRs and least privilege | Actual scan/CI reports; no release with unresolved blocking findings |
| Cloud and secrets | IAM least privilege, encryption, managed secrets, isolated environments and budget controls | IaC and policy checks, secrets scans, approved cost plan |
| Availability and recovery | Rate limits, graceful failure, backups, documented rollback | Approved targets, load/failure and restore tests |
| Monitoring and privacy | Redacted structured logging, alerts, data retention and reviewed incident response | Sample events, alert exercise, privacy review |

Test types: unit, integration, API contract, tenant isolation, RBAC, document security, AI adversarial/evaluation, SAST, dependency scanning, secret scanning, IaC/container scanning, authorised DAST, and recovery/incident exercises. Exact quantitative latency, availability, RTO/RPO, AI quality and vulnerability severity thresholds are pending acceptance criteria (KAN-80, 94, 95, 98, 99). Security tooling listed here is planned; no scans or controls have been attested by this documentation update.

## Development roadmap

| Stage | Project 1 status | Exit deliverable |
|---|---|---|
| 1 — Discovery and requirements | In progress | Approved problem, scope, personas, FR/NFR and acceptance criteria |
| 2 — Product definition and architecture | In progress (draft design) | Approved architecture, user roles, constraints and design decisions |
| 3 — Technical design and infrastructure | Proposed / awaiting prior gates | Approved DLDs, threat model, local environment and infrastructure design |
| 4 — Development and implementation | Not verified as started | Tenant/auth foundations and incremental MVP features |
| 5 — Integration and automation | Not verified as started | API and verified CI/CD; managed AI only after the secure-core verification gate (Option B) |
| 6 — Testing, security and QA | Not verified as started | Traceable tests, scan evidence, tenant/AI validation and remediation |
| 7 — Deployment and operational readiness | Not started / not verified | Approved release, runbooks, monitoring, restore and rollback |
| 8 — Commercialisation, scaling and continuous improvement | Not started / not verified | Validated market, cost and growth plan; continuous security improvements |

Project 2 has separate stages; all are unverified pending its source materials. Do not infer completion from Project 1.

## Decisions, risks and next actions

### Decision register (open)

| Decision | Current position | Approval / reference |
|---|---|---|
| Domain scope | FinTech invoice-fraud concept; reconcile generic Jira workflow requirements | Founder — KAN-79/80 |
| Product RBAC | Four proposed roles, separation of duties | Product/CTO/Founder — KAN-17, 80 |
| Architecture | Production-first modular design; local development and authorised on-demand demo; shared architecture, code and security baseline | CTO/Architect recommendation; approved decision process — KAN-14, 82 |
| AI provider | AWS Bedrock in initial brief; model/region/cost/data terms not approved | KAN-100 and Founder |
| Data retention and compliance | Synthetic data only during development; privacy and retention policy unresolved | GRC — KAN-86 |
| Release and engineering policy | Proposed controls; branch rules and quantitative release criteria not verified | CTO/DevSecOps — KAN-81, 88, 90, 101 |
| Second project | Independent scope unknown | Retrieve original materials before planning |

### Architecture Decision Records (ADRs)

The original decision register above remains; these numbered records add individual rationale, alternatives, implications and status under KAN-82. ADR-001 records the owner-approved operating rule; all technology/provider decisions retain their prior candidate status. No technology swaps or service provisioning are authorised. Add future service decisions at the end without renumbering; an unselected service cannot be provisioned without its own ADR and the relevant approval.

| ADR | Decision / service | Rationale | Alternatives and trade-offs | Status / trace |
|---|---|---|---|---|
| ADR-001 | Design for production, deploy on demand | Full production design and realistic evidence without permanent demo estate | Always-on application costs more; demo-specific architecture diverges and reduces assurance; on-demand setup and teardown require discipline | Operating rule approved; KAN-14/26/27/82 |
| ADR-002 | React / TypeScript | Typed, maintainable shared public/customer/staff UI | Alternate frontend frameworks; separate frontend build and secure API integration required | Proposed; KAN-14/20/21 |
| ADR-003 | Python / FastAPI | Typed API contracts, modular backend and AI ecosystem | Other application frameworks; requires careful schema, auth and worker management | Proposed; KAN-14/23 |
| ADR-004 | Amazon Cognito or approved established authentication library | Managed or established secure identity and MFA, avoiding custom cryptography | Local compatibility, provider terms and managed features require verification; no insecure local bypass | Open; KAN-16/17/100 |
| ADR-005 | PostgreSQL / managed Amazon RDS candidate | Relational constraints and tenant-aware structured data | Self-managed database versus managed availability and backup costs; tenant policies still application responsibility | Proposed; KAN-18/22/98 |
| ADR-006 | Amazon S3 (private) | Scalable encrypted unstructured document storage and scoped access | Database blobs/local compatible storage; object lifecycle and private access require controls | Proposed; KAN-22 |
| ADR-007 | AWS Bedrock | Managed model integration matches original product brief | Other providers only if explicitly authorised; model, region, token cost, privacy and evaluation unresolved | Proposed; KAN-24/25/94/100 |
| ADR-008 | Terraform | Repeatable shared modules and profile configuration | Manual provisioning or other IaC; protects state and requires plan review | Proposed; KAN-26/27 |
| ADR-009 | Docker Compose | Reproducible local development without default AWS costs | Manual setup; cannot prove cloud-managed controls locally | Proposed; KAN-26 |
| ADR-010 | GitHub Actions | Repository-native CI/CD, traceable gates | Alternative CI platforms; secure permissions, pinned actions and workflow costs require review | Proposed; KAN-28/29/90 |
| ADR-011 | Amazon CloudWatch | Centralised logs, metrics and alerts | Alternate monitoring; retention, redaction and ingestion cost require planning | Proposed; KAN-30 |
| ADR-012 | Amazon GuardDuty | Cloud threat detection candidate | Manual or third-party detection; coverage, account and cost assessment needed | Proposed; KAN-30/96 |
| ADR-013 | AWS Security Hub | Consolidated security findings candidate | Independent findings review; aggregation and service costs require assessment | Proposed; KAN-30/96 |
| ADR-014 | AWS KMS | Managed encryption key control and policy separation | Service-managed keys or other approved key handling; permissions, lifecycle and costs require review | Proposed; KAN-26, NFR-001 |
| ADR-015 | AWS Secrets Manager | Scoped runtime credential management | Other approved secret store; rotation, access and cost require review | Proposed; KAN-26/91 |
| ADR-016 | CodeQL | Static analysis integrated with GitHub | Other SAST engines; languages, rule coverage and policy gate calibration matter | Proposed; KAN-28/29 |
| ADR-017 | Trivy | Container and IaC vulnerability scanning | Separate scanning tools; tune coverage, maintain current vulnerability database and evidence | Proposed; KAN-28/29 |
| ADR-018 | Gitleaks | Detect credentials before merge | Other secret scanners; false positives and rotation response need handling | Proposed; KAN-91 |
| ADR-019 | Dependency checks and SBOM | Verify dependency integrity and record software supply-chain inventory | Tool selection remains open; no new dependency scanner selected; validate coverage and policy gates | Open; KAN-28/29, NFR-014 |
| ADR-020 | Static portfolio hosting (GitHub Pages candidate) | Always-on public showcase without running the private application | Other approved static host; hosting policy, public assets and sanitised video; no production SaaS or live credentials | Open; separate publication approval |
| ADR-021 | Production ingress, compute and networking | Resilient public TLS entry, private workload and database boundaries, controlled egress | Service decisions refined by ADR-022/029/030; detailed network boundaries, egress and availability sizing remain open | Partially resolved by appended ADRs; KAN-14/15/26/99 |
| ADR-022 | ECS on Fargate | Long-running FastAPI and chat workloads need container scheduling and elastic capacity, not Kubernetes-specific interfaces | Choose ECS/Fargate over EKS or self-managed compute; fewer orchestration duties, AWS coupling and task sizing/cost constraints; no parallel EKS. | Design approved; KAN-14/26; NFR-007/008/021 |
| ADR-023 | Amazon ECR | Registry for verified immutable container images | Choose ECR over public registries for scoped push/pull and artifact provenance; registry access and vulnerability evidence must be managed. | Design approved; KAN-28/29; NFR-014/017 |
| ADR-024 | AWS Lambda | Short-lived document event processing should not occupy synchronous API capacity | Choose Lambda over a permanently running worker for bounded jobs; execution limits, idempotency, retries and scoped IAM required; escalate jobs exceeding limits through an ADR. | Design approved; KAN-22/26; FR-020, NFR-009 |
| ADR-025 | Amazon SQS | Burst uploads and external dependency failures need asynchronous decoupling | Choose SQS over synchronous blocking or a stream; at-least-once delivery requires idempotent consumers, bounded retries and DLQ review. | Design approved; KAN-22/26; FR-020, NFR-007/009 |
| ADR-026 | Defer Amazon Kinesis | No measured high-volume ordered ingestion or replay demand exists | Use SQS for asynchronous tasks now; reconsider a stream only when throughput/replay/fan-out requirements and cost justify a new decision; no Kinesis resource. | Deferral approved; NFR-007/021 |
| ADR-027 | Application-managed PostgreSQL/pgvector knowledge base | Existing structured store can hold separately permissioned embeddings and tenant metadata for controlled retrieval | Choose PostgreSQL/pgvector over a separate vector database or managed KB requiring extra infrastructure; application owns ingestion, filtered retrieval, indexing and performance; exact extension/database versions and latency validation pending. | Design approved; KAN-22/24/25; FR-021, NFR-022 |
| ADR-028 | Amazon Bedrock Guardrails | Assess user prompts and model replies for policy/sensitive content | Choose managed guardrails over custom-only filtering; must still validate untrusted retrieved content and enforce authorisation outside model. Fail closed on unavailable checks; false positives and cost to evaluate. | Design approved; KAN-25/93; NFR-003/004 |
| ADR-029 | Application Load Balancer | HTTPS traffic routing to private API/container workloads | Choose ALB over exposing tasks or additional API gateway platform; restrict routing, health checks, TLS and private workload access; domain and costs pending. | Design approved; KAN-14/26; FR-022, NFR-008 |
| ADR-030 | AWS Certificate Manager | Manage certificates for HTTPS ingress | Choose ACM over manual certificate handling; domain validation, renewal and end-to-end TLS design require verification. | Design approved; KAN-26; NFR-001 |

### Initial risk register

| Risk | Proposed mitigation | Responsible role |
|---|---|---|
| Cross-tenant disclosure (highest) | Mandatory isolation tests and layered authorisation | Solutions Architect |
| AI hallucinations or injection | Scoped read-only retrieval, evidence-based explanation, adversarial tests | AI Security Engineer |
| AI boundary or vector leakage | Enforced trusted tenant filters, independent result checks and read-only tool authorisation | AI Security Engineer / Solutions Architect |
| Poisoned document or AI dependency | Quarantine, source provenance, version pinning and evaluation | AI Security Engineer / DevSecOps |
| Unbounded AI usage | Tenant quotas, token/concurrency limits, budget checks and graceful refusal | AI Engineer |
| Fraud flag errors or inappropriate approvals | Human review, verified supplier changes, independent approval | Product Manager / Software Engineer |
| Sensitive data in logs or repo | Synthetic data, redaction, secret scanning and private storage | GRC / DevSecOps |
| Scope creep or duplicated work | Reconcile existing Jira baseline before implementation | Product Manager |
| Unexpected cloud/model costs | Free local development, on-demand demo, budget alerts, run-specific approval and teardown | Cloud Security Engineer |
| Unverified controls / premature claims | Evidence-based gates and human release decision | QA / CTO |
| Reduced demo availability and account separation | Explicit per-run risk review; shared security controls; never claim production resilience from demo evidence | Solutions Architect / Cloud Security Engineer |
| Incomplete teardown and residual charges | Isolated state, per-run tags, reviewed destroy plan, owner approval and post-teardown inventory/billing checks | Cloud Security Engineer |

### Next milestone

**Approve the Project 1 MVP and requirement baseline, then formally review the HLD/DLDs and threat model.** The documentation baseline is established; KAN-79 and KAN-80 are the next decision gates. Architecture, acceptance criteria, RACI, cost limits and implementation plans remain pending. No product features or real infrastructure are represented as completed.

## Working with OpenAI Codex

- [AGENTS.md](../AGENTS.md) contains repository-specific operating instructions for OpenAI Codex / ChatGPT.
- Read this handbook, the README and any authorised Jira ticket before working; make scoped changes with traceability, tests, security evidence and an explicit handover.
- Jira remains the live source of task statuses; GitHub records code and versioned documentation. Confluence and draw.io can hold approved business and diagram artefacts; their current state must be independently verified.
- Do not assume a separate ChatGPT/Codex session shares conversation state. Use the repository baseline and actual ticket evidence to continue from the current point.
- No real financial data, tokens, secrets or private training materials in this public repository.
