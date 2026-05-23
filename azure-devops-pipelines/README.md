# Azure DevOps Pipelines — Advanced Scenario Questions

1. A complex pipeline with multiple stages fails during parallel deployments—describe how you'd trace stage interdependencies, ensure idempotency, and recover partial failures.
2. Pipeline runs sporadically report inconsistent task versions across agents—explain how to enforce task versioning and reproducible execution across agent pools.
3. A release pipeline that runs database migrations causes deadlocks in production; propose pipeline sequencing changes, migration patterns, and rollback strategies.
4. YAML pipelines using templates show subtle variable scoping bugs—detail diagnostic approaches and template refactoring to reduce scope-related failures.
5. A build pipeline that produces large artifacts times out during upload—design chunked upload, resumable transfer, and retry patterns to ensure successful artifact publishing.
6. Pipelines that rely on caching across runs start reading stale caches—propose guarantees and verification to ensure correctness of cache usage in pipelines.
7. A gated check-in pipeline blocked trunk development due to false-positive policy checks—explain how to tune policies and create fast-fail local checks to maintain velocity.
8. Pipeline-level secrets were accidentally exposed through telemetry; propose telemetry scrubbing and secure telemetry pipelines for sensitive CI metrics.
9. A monorepo pipeline runs many independent builds; propose orchestration strategies to parallelize safely and minimize redundant work.
10. An external dependency outage caused many pipelines to fail; design fallback, retry, and degraded-mode builds to keep core CI functional.
11. Long-running acceptance tests need to be scheduled without blocking PR feedback—design a phased pipeline model that separates fast gating from slow validations.
12. A pipeline's agent requirements caused it to run on expensive hosts unnecessarily—propose labeling and capability-based agent selection to optimize cost.
13. A cross-team pipeline consumes all available concurrency slots due to misconfigured parallelism—design quota and reservation mechanisms to protect high-priority workloads.
14. A pipeline detected mis-signed artifacts during promotion—describe steps to quarantine, verify origin, and remediate supply-chain compromise.
15. Deployments triggered by pipeline succeeded but health checks post-deploy failed intermittently—propose deployment sequencing and health-check-driven rollback mechanisms.
16. A pipeline that runs SAST tools started failing due to license exhaustion—outline license-aware scheduling and prioritized scanning approaches.
17. A pipeline's integration tests require access to internal feature flags that differ per environment—describe how to inject environment-specific configurations safely into pipeline runs.
18. A pipeline that orchestrates multi-region rollouts failed halfway; design a resume-and-reconcile mechanism that ensures eventual consistency across regions.
19. Pipelines that call Azure Resource Manager templates caused partial resources to be left in inconsistent states—explain transaction-like patterns and idempotent template design.
20. A pipeline trigger flood from external webhooks caused throttling—design backpressure and deduplication strategies to protect pipeline execution.
21. A scheduled pipeline must run within a narrow maintenance window across multiple projects—propose scheduling and resource reservation strategies to meet the window.
22. The team wants to adopt ephemeral test environments created by pipelines; describe environment provisioning, DNS, and teardown patterns that are safe and auditable.
23. Pipeline diagnostics lack correlation IDs across tasks—recommend tracing and propagation changes to enable end-to-end troubleshooting of runs.
24. A pipeline upgrade introduced a subtle change in the artifact manifest format causing downstream jobs to fail—describe compatibility handling and rollout strategies.
25. A pipeline attempts to concurrently publish to multiple registries and occasionally leaves half-published artifacts; propose transactional promotion or compensating actions.
