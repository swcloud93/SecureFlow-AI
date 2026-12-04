# SecureFlow AI — Requirements register

All entries are proposed pending KAN-79/80 scope and acceptance criteria review. Jira is the live register; this is a versioned baseline. The README describes invoice fraud and suspicious payment detection; validate product-specific requirements before implementation. No generic feature is automatically in MVP. Tenant isolation is mandatory. No customer data or production deployment until approved.

| ID | Requirement | Responsible role | Jira record |
|---|---|---|---|
| FR-001 | User registration and authentication | role-software-engineer | [KAN-32](https://swcloud93.atlassian.net/browse/KAN-32) |
| FR-002 | Role-based access control | role-software-engineer | [KAN-33](https://swcloud93.atlassian.net/browse/KAN-33) |
| FR-003 | User dashboard | role-software-engineer | [KAN-34](https://swcloud93.atlassian.net/browse/KAN-34) |
| FR-004 | AI-powered application functionality | role-ai-engineer | [KAN-35](https://swcloud93.atlassian.net/browse/KAN-35) |
| FR-005 | Input and output validation | role-software-engineer | [KAN-36](https://swcloud93.atlassian.net/browse/KAN-36) |
| FR-006 | Security risk identification | role-ai-security | [KAN-37](https://swcloud93.atlassian.net/browse/KAN-37) |
| FR-007 | Vulnerability reporting | role-software-engineer | [KAN-38](https://swcloud93.atlassian.net/browse/KAN-38) |
| FR-008 | Security notifications and alerts | role-software-engineer | [KAN-39](https://swcloud93.atlassian.net/browse/KAN-39) |
| FR-009 | User activity and audit logging | role-software-engineer | [KAN-40](https://swcloud93.atlassian.net/browse/KAN-40) |
| FR-010 | Administrative controls | role-software-engineer | [KAN-41](https://swcloud93.atlassian.net/browse/KAN-41) |
| FR-011 | Secure data management | role-software-engineer | [KAN-42](https://swcloud93.atlassian.net/browse/KAN-42) |
| FR-012 | Security report generation | role-software-engineer | [KAN-43](https://swcloud93.atlassian.net/browse/KAN-43) |
| FR-013 | External API integrations | role-software-engineer | [KAN-44](https://swcloud93.atlassian.net/browse/KAN-44) |
| FR-014 | Security incident reporting | role-secops | [KAN-45](https://swcloud93.atlassian.net/browse/KAN-45) |
| FR-015 | User data deletion and management | role-software-engineer | [KAN-46](https://swcloud93.atlassian.net/browse/KAN-46) |
| FR-016 | Public company website | role-software-engineer | [KAN-47](https://swcloud93.atlassian.net/browse/KAN-47) |
| FR-017 | Customer organisation management | role-software-engineer | [KAN-48](https://swcloud93.atlassian.net/browse/KAN-48) |
| FR-018 | Multi-tenant customer workspaces | role-software-engineer | [KAN-49](https://swcloud93.atlassian.net/browse/KAN-49) |
| FR-019 | Structured workflow data management | role-software-engineer | [KAN-50](https://swcloud93.atlassian.net/browse/KAN-50) |
| FR-020 | Document upload, storage and retrieval | role-software-engineer | [KAN-51](https://swcloud93.atlassian.net/browse/KAN-51) |
| FR-021 | AI-assisted document retrieval | role-ai-engineer | [KAN-52](https://swcloud93.atlassian.net/browse/KAN-52) |
| FR-022 | Versioned REST API | role-software-engineer | [KAN-53](https://swcloud93.atlassian.net/browse/KAN-53) |
| FR-023 | Account recovery | role-software-engineer | [KAN-54](https://swcloud93.atlassian.net/browse/KAN-54) |
| NFR-001 | Encryption in transit and at rest | role-cloud-security | [KAN-55](https://swcloud93.atlassian.net/browse/KAN-55) |
| NFR-002 | Least privilege and secure access | role-cloud-security | [KAN-56](https://swcloud93.atlassian.net/browse/KAN-56) |
| NFR-003 | Prompt injection protection | role-ai-security | [KAN-57](https://swcloud93.atlassian.net/browse/KAN-57) |
| NFR-004 | Sensitive data leakage prevention | role-ai-security | [KAN-58](https://swcloud93.atlassian.net/browse/KAN-58) |
| NFR-005 | Human oversight of high-risk AI actions | role-grc | [KAN-59](https://swcloud93.atlassian.net/browse/KAN-59) |
| NFR-006 | Acceptable application response times | role-solutions-architect | [KAN-60](https://swcloud93.atlassian.net/browse/KAN-60) |
| NFR-007 | Support increasing user demand | role-solutions-architect | [KAN-61](https://swcloud93.atlassian.net/browse/KAN-61) |
| NFR-008 | Service availability targets | role-cloud-security | [KAN-62](https://swcloud93.atlassian.net/browse/KAN-62) |
| NFR-009 | Graceful handling of system failures | role-software-engineer | [KAN-63](https://swcloud93.atlassian.net/browse/KAN-63) |
| NFR-010 | Applicable regulatory and privacy obligations | role-grc | [KAN-64](https://swcloud93.atlassian.net/browse/KAN-64) |
| NFR-011 | Modular, documented and testable code | role-cto | [KAN-65](https://swcloud93.atlassian.net/browse/KAN-65) |
| NFR-012 | Centralised logging, metrics and monitoring | role-secops | [KAN-66](https://swcloud93.atlassian.net/browse/KAN-66) |
| NFR-013 | Backup and disaster recovery | role-cloud-security | [KAN-67](https://swcloud93.atlassian.net/browse/KAN-67) |
| NFR-014 | Dependency and software integrity verification | role-devsecops | [KAN-68](https://swcloud93.atlassian.net/browse/KAN-68) |
| NFR-015 | Accessible and intuitive user experience | role-product-manager | [KAN-69](https://swcloud93.atlassian.net/browse/KAN-69) |
| NFR-016 | Traceability of engineering and security decisions | role-grc | [KAN-70](https://swcloud93.atlassian.net/browse/KAN-70) |
| NFR-017 | Mandatory security verification before releases | role-devsecops | [KAN-71](https://swcloud93.atlassian.net/browse/KAN-71) |
| NFR-018 | Ongoing vulnerability detection and remediation | role-secops | [KAN-72](https://swcloud93.atlassian.net/browse/KAN-72) |
| NFR-019 | AI accuracy and output reliability | role-ai-engineer | [KAN-73](https://swcloud93.atlassian.net/browse/KAN-73) |
| NFR-020 | Secure use of Codex and AI-generated code | role-devsecops | [KAN-74](https://swcloud93.atlassian.net/browse/KAN-74) |
| NFR-021 | Infrastructure and AI consumption cost efficiency | role-cto | [KAN-75](https://swcloud93.atlassian.net/browse/KAN-75) |
| NFR-022 | Mandatory multi-tenant data isolation | role-solutions-architect | [KAN-76](https://swcloud93.atlassian.net/browse/KAN-76) |
| NFR-023 | Incident detection and response targets | role-secops | [KAN-77](https://swcloud93.atlassian.net/browse/KAN-77) |
| NFR-024 | Security verification against threat scenarios | role-qa | [KAN-78](https://swcloud93.atlassian.net/browse/KAN-78) |

## Traceability
Existing engineering tasks KAN-4–31 carry role and requirement labels where applicable. Requirement issue descriptions reference related engineering tasks or gaps. KAN-79–101 track governance and additional engineering gaps; refine their dependencies and acceptance criteria before execution. Labels are not actual account assignments or native issue links. QA verifies measurable criteria; security specialists review relevant risks; Founder approves scope and material risk. See AGENTS.md and docs/ROLES.md.
