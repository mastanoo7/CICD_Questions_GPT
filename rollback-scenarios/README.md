# Rollback Scenarios — Advanced Interview Questions

1. A rollback partially reverted application code but not DB migrations, leaving system inconsistent—design a rollback-safe migration strategy.
2. Automated rollback triggered but failed due to missing artifact in the old registry—describe artifact retention and guarantee strategies for safe rollbacks.
3. A rollback was executed manually and missed revoking feature flags, causing user-visible issues—design rollback playbooks that include config and flags.
4. The rollback path depended on a deprecated API causing failures—outline strategies to keep rollback paths supported and testable.
5. Rollbacks across microservices require coordination; propose an orchestration model that ensures dependency order and avoids deadlocks.
6. A rollback to a previous version reintroduced a security vulnerability—explain how to handle vulnerability-aware rollbacks and mitigations.
7. A rollback created data divergence between services—design reconciliation and compensating transaction mechanisms to restore consistency.
8. A rollback was too slow, exacerbating outage; propose faster rollback primitives and precomputed revert artifacts to speed recovery.
9. Rollback automation was accidentally triggered on the wrong environment—design safeguards and verification checks before automated rollback execution.
10. A partial rollback left behind orphaned cloud resources causing extra cost—describe cleanup and reclamation strategies post-rollback.
11. The rollback process lacks observability and auditing—propose telemetry and audit trails to validate rollback effects and support compliance.
12. A rollback is blocked by undeleted CRD resources in Kubernetes—explain rollback strategies and ordering to safely revert CRD-backed resources.
13. A rollback attempted to revert infra changes made by Terraform but left state inconsistent—design state-safe rollback and apply compensating actions.
14. The rollback mechanism didn't consider secret rotations and broke authentication—design secret-aware rollback procedures.
15. Rollbacks for database schema changes are non-trivial; propose backward-compatible migration patterns that make rollbacks feasible.
16. A rollback must be coordinated across regions to avoid partial exposure—design cross-region rollback orchestration and verification.
17. Rollback automation lacked RBAC checks and was abused—describe RBAC and approval controls required for rollback actions.
18. Rollbacks caused long-running job reprocessing duplicating effects—propose idempotency and deduplication measures to avoid duplicate side effects.
19. A rollback failed because the previous release artifacts were pruned—explain retention policies and artifact pinning to support rollbackability.
20. A rollback invoked a pipeline that lacked test coverage for the old version—suggest measures to ensure historical release testability.
21. Rollback caused client incompatibility due to API version mismatch—design API versioning and client compatibility strategies to ease rollbacks.
22. A rollback caused telemetry misattribution making RCA hard—explain telemetry labeling and correlation to maintain clear signal during rollbacks.
23. Rollback action triggered downstream automation unintentionally—propose isolation or gating to prevent rollback-induced cascades.
24. A large-scale rollback must be audited for compliance; design an auditable rollback process that records intent, approval, and outcome.
25. Rollback operations need to be safe during partial network partitions—describe techniques to ensure rollback correctness when some regions are unreachable.
