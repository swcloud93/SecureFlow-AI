# Architecture v2 - Deployment profiles

**Document version:** 2.0 (16 December 2026)

## Change history

- v2.0: ADR-037 supersedes the single-account demo assumption to preserve independent archive; ADR-031/032/036 refine workload and model settings, ADR-001 production-first rule remains.

**Status:** Owner-approved design baseline; not implemented, deployed or security-tested. Project 1 only.


Production is documented, not run. Demo is created only for a run-specific approval, using the same security controls, application and reusable Terraform modules. Only account/profile identity, capacity, quotas, availability and synthetic duration differ. Accounts, keys, state and permissions remain isolated. No environment skips any security check.

| Setting | Production | Demo | Why differs | Accepted risk / gate |
| --- | --- | --- | --- | --- |
| AWS region | London (eu-west-2) | Same region | No difference | No cross-region inference or stored data fallback |
| Accounts | Production workload account plus separate log-archive account; topology reviewed | One dedicated demo workload account plus separate archive account, independent prefix/key | Smaller workload topology, not fewer archive boundaries | Production organisational blast radius/scale not demonstrated; same account separation control |
| Code and IaC | Versioned build and shared Terraform modules | Same version and modules; isolated state and settings | Capacity and scope only | No drift accepted; plan policy checks |
| VPC and ingress | Two AZs, public ALB/ACM, private workloads, isolated data, scoped endpoints | Same tier isolation, HTTPS, endpoint/role policies; reduced non-security availability resources only after review | Short synthetic workload | Lower redundancy/availability, never public DB or tasks |
| ECS Fargate | Multiple tasks sized to approved demand | Smaller task count and sizes; same image, roles and controls | Cost and short run | Lower capacity and resilience; no production performance claim |
| Lambda/SQS/DLQ | Bounded concurrency, retries and queue limits sized to production | Reduced concurrency and usage; same validation, idempotency, redrive policy and DLQ controls | Bounded synthetic jobs | Lower throughput; failures block demo |
| SSE | Multiple private service tasks, bounded sessions and event cursor | Smaller task count and concurrent sessions; same authorisation/revocation | Low synthetic traffic | Production fan-out not proven; polling fallback same auth |
| RDS PostgreSQL | Multi-AZ target, backups/restore, scoped roles, isolated subnet group | Smaller size/redundancy where reviewed; same encryption, private access, tenant policy, backups and restore checks | Reduce capacity and standby cost only | DB failover/RTO at production scale unverified |
| S3 and knowledge/history | Encrypted private quarantine, approved source, scoped data, backups and retention policy | Same bucket policies, validation and deletion; synthetic capacity only | Lower storage | No real tenant or production durability/load evidence |
| Bedrock | Same approved direct regional models and guardrails after Option B | Same direct model IDs/guardrails; lower usage quotas after same gate | Bound consumption | Lower concurrent throughput, no alternate model or region |
| Authentication and authorisation | Mandatory verified MFA, RBAC, tenant/object permissions | Identical | None | None accepted |
| Encryption and key roles | TLS, at-rest KMS, separate archive key and role policy | Identical applicable controls; isolated profile keys | Separate profile identity | None accepted |
| Secrets and least privilege | Scoped service/task roles, no secrets in prompt/logs/repos | Identical | None | None accepted |
| Audit and archive | Redacted telemetry, CloudTrail, scoped log writer, separate archive account and independent reader | Identical redaction, delivery, independent roles and separate account; distinct prefix/key | Synthetic run namespace | No weakening; retention and archive costs pending |
| Monitoring and threat controls | Required signals, tests and security gates | Identical applicable security control configuration; same synthetic negative tests | Scale/alert thresholds calibrated only with owner review | No unverified managed controls claimed |
| Retention | Approved policy, source revocation, backup expiry and legal holds | Same applicable policy on synthetic records and approved evidence; teardown separately authorised | Demo lifecycle only | No ad hoc deletion/retention; unresolved retained costs |
| Budget, tags, lifecycle | Approved estimate, budget alert and tags; no production provisioning | Dated line-item GBP estimate incl endpoints, archive and residual costs; tags/run ID; separate deployment/destruction go | Short on-demand use | Budget alarms not guaranteed caps; explicit approval |
| Release verification | Policy and evidence gate, threat tests, restore, human release | Same gate and applicable security requirements before authorised demo | Synthetic dataset only | No production operational readiness claim |

Local uses same app with free service equivalents; cannot attest AWS-managed controls. Static showcase is public synthetic content and recording only, no protected live app, tokens or real records. Follow [v1 cost, tagging, demonstration and teardown runbook](../../PROJECT.md#reusable-infrastructure-and-cost-management), except account topology is superseded by ADR-037. Before demo create a dated service-by-service GBP estimate, budget alert, approved isolated state/plan/profile/account/region, tags, run script, smoke and fallback recording. Destroy only the separately approved reviewed plan; retain archive/backup/evidence only under explicit agreed retention and disposal terms. Track residual costs and never delete a shared archive during demo teardown. Production-plus-demo archive policy must prevent cross-profile and cross-tenant disclosure.
