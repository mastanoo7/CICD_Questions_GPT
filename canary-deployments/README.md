# Canary Deployments — Advanced Scenario Questions

1. A canary rollout failed to catch a memory leak because the canary traffic was too small; design experiments and amplification strategies to surface resource regressions.
2. Canary analysis produced inconclusive results due to noisy telemetry—describe how to improve signal quality and statistical confidence for canary decisions.
3. A canary rollback failed to fully stop traffic to the bad version—explain orchestrated rollback steps to ensure all traffic is cut and state is reconciled.
4. Canary traffic routing caused session affinity issues—propose routing strategies that maintain session integrity while enabling canarying.
5. Canary deployments relied on a single metric which missed latency tail regressions—design a multi-signal canary evaluation and composite scoring approach.
6. Canary deployments to multi-region users exposed region-specific failures—explain region-aware canarying and rollback coordination.
7. A canary step invoked database migrations that altered schema incompatibly—describe safe canary practices when migrations are involved.
8. Canarying third-party APIs caused unexpected rate limit errors—design canary traffic shaping to avoid third-party throttling impacts.
9. Your canary tool misattributed failures to the canary due to traffic imbalance—describe traffic normalization and control techniques for fair comparison.
10. Canary analysis is slow and blocks deployment; propose asynchronous canary evaluation and safe decoupling of rollout decisioning.
11. A canary passed in staging but failed in production due to different traffic patterns—describe smoke validation and traffic replay techniques to improve canary fidelity.
12. Canary experiments create data divergence; propose methods to isolate canary-side effects and prevent impact on production datasets.
13. Canary rollouts need to be visible to business owners with minimal technical detail—design a reporting and approval flow that translates signals into actionable items.
14. Canary metrics are missing from some microservices leading to blind spots—propose instrumentation standards and enforcement to ensure canary readiness.
15. Canary gating incorrectly blocked safe releases due to misconfigured thresholds—explain threshold tuning and canary test calibration practices.
16. Canarying a stateful service introduced replication lag—design strategies to ensure stateful canary compatibility and data consistency checks.
17. Canarying across multiple services requires coordinated rollouts—design a choreography pattern to canary a release that spans many services.
18. Canary experiments must be reproducible for postmortem—describe how to capture runtime context and inputs for reproducible canary analysis.
19. A canary deployment elevated costs due to duplicated infra—propose cost-aware canary strategies that limit cost while preserving detection capability.
20. Canary traffic diversion failed because of CDN caching—explain CDN-aware canary routing and cache-control patterns to avoid stale responses.
21. Canary failure detection is delayed due to telemetry ingestion lag—design low-latency telemetry paths for canary-critical signals.
22. Canary processes are not integrated with pipeline automation leading to manual steps—describe how to automate canary analysis and rollback in CI/CD.
23. Canarying under feature flags caused inconsistent behavior across users—recommend flag targeting and verification best practices for canarying.
24. A canary rollback left behind orphaned resources—design cleanup and compensating actions to ensure complete rollback.
25. Canary experiments need to satisfy regulatory constraints for certain user cohorts—explain how to limit canaries to compliant user subsets and track compliance.
