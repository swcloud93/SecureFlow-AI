# SecureFlow AI — Roles and accountability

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

## Accountability
One primary responsible role per ticket; identify accountable human and reviewers before implementation. Product Manager owns product requirements, CTO coordinates technical standards, Founder retains human authority for scope, material risk, spending, privileges and releases. QA and relevant security specialists verify evidence separately from implementation as far as practical. Formal RACI is pending KAN-83; these are not independent approval accounts.

## Lifecycle
Planning: Founder, Product, GRC, security specialists. Design: CTO, Architect, Cloud and AI Security. Build: Software, AI, DevSecOps. Verify: QA and security specialists. Deploy: DevSecOps and Cloud, authorised human approval. Operate and monitor: SecOps with engineering remediation. Feed findings into Jira continuously.
