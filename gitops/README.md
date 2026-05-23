# GitOps — Advanced Scenario Questions

1. An ArgoCD sync failed silently for multiple apps due to rate limiting on the Git server; outline detection, remediation, and throttling-safe reconciliation strategies.
2. GitOps reconciliation applied an unintended manifest causing production outages—describe how you'd perform an emergency rollback and prevent accidental pushes from triggering destructive changes.
3. FluxCD drifted from cluster state under transient network partitions—explain how to design reconciliation backoff and conflict resolution for safe convergence.
4. A large number of GitOps changes caused Git history bloat and performance issues—propose repository strategies and tooling to scale GitOps for hundreds of apps.
5. A misconfigured automated promotion pipeline pushed an image without SBOM to production—suggest gating and policy checks to enforce SBOM and signature presence.
6. GitOps syncs secret manifests from Git and caused secret leakage via Git history—design a secure secret handling model that preserves auditability without storing secrets in Git.
7. ArgoCD's health assessments reported healthy but services were degraded—describe how to improve health checks and add canary-aware assessments.
8. GitOps automation applied manifests to multiple clusters and accidentally deleted shared resources—explain scoping, ownership, and multi-cluster resource management models.
9. A large cluster experienced slow reconciliation due to too many CRs—propose scaling and sharding strategies for controllers and rate limiting.
10. GitOps-driven Terraform apply caused drift between declared state and cluster resources—outline a coordinated plan to reconcile and prevent double-writes.
11. A Git provider outage prevented config updates during an incident—design a failover approach for critical config changes when Git is unreachable.
12. A pre-deploy automated test harness used by GitOps changed infra in PR validation causing unexpected side effects—describe safe validation patterns for GitOps workflows.
13. GitOps workflows require cryptographic attestations for manifests; design an attestation flow that ties commits to cluster apply decisions.
14. A malicious commit made it into a GitOps repo and was reconciled across clusters—outline containment, rollback, and hardening to prevent arbitrary commit application.
15. GitOps sync caused resource quota violations after a team increased resource requests—propose preflight checks and admission policies to prevent quota blowouts.
16. GitOps reconciliation lagged due to large diffs in generated manifests; propose strategies to minimize generated-output churn and improve diff efficiency.
17. A multi-tenant cluster used GitOps and teams interfered with each other's manifests—design namespace and RBAC isolation patterns for GitOps-managed clusters.
18. GitOps-based production promotion failed due to incorrect imageTag→digest resolution—describe robust image resolution and promotion mechanics.
19. The GitOps operator's service account was abused to apply changes; describe hardening and least-privilege for operators to reduce blast radius.
20. GitOps reconciler crashed due to malformed CRs being applied—design validation layers and pre-commit checks to prevent invalid manifests from reaching Git.
21. A migration from imperative provisioning to GitOps must preserve stateful resources—explain stepwise migration strategies to import live resources into Git repos safely.
22. GitOps sync conflicts with manual human changes in cluster—propose reconciliation policies and human-in-the-loop patterns that respect emergency changes.
23. GitOps in multi-cloud targets different API shapes—explain how to design platform abstraction layers to maintain portability while using GitOps.
24. GitOps reconciliations triggered by automated bots caused a feedback loop—detail ways to avoid automated-change-recursion and safe bot workflows.
25. ArgoCD/Flux metrics are insufficient to detect bad rollouts; propose additional telemetry and pre/post-deploy checks to catch infra-level regressions early.
