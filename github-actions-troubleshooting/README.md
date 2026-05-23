# GitHub Actions Troubleshooting — Advanced Scenario Questions

1. Workflows fail with `resource not found` when accessing artifact storage only from certain runners—describe how to trace network, credential, and storage permission boundaries.
2. A workflow intermittently times out during checkout due to SCM latency—propose retries, shallow clone strategies, and alternate fetch patterns to improve reliability.
3. Large workflow logs are truncated in the Actions UI making debugging impossible—design a log export and indexing strategy to preserve full run logs for incident analysis.
4. Self-hosted runners report `EPERM` when writing to workspace on certain hosts—outline filesystem permission checks and safe remediation in large fleets.
5. A multi-step workflow fails only when steps run on different runners—explain causes related to ephemeral state, serialization, and workspace transfer strategies.
6. Runners report inconsistent timezone and locale leading to test failures—propose standardization and detection mechanisms for environment locale drift.
7. Actions using matrix jobs see unpredictable ordering causing test race conditions—design test orchestration or ordering constraints to ensure deterministic behavior.
8. Webhook-driven workflow dispatch duplicates events causing multiple runs—explain deduplication strategies and idempotent dispatch designs.
9. A workflow relies on external API rate limits and began failing during traffic spikes—design backoff and token rotation strategies within Actions to handle rate limiting.
10. Artifact upload intermittently fails with checksum mismatch—describe validation steps and network/storage diagnostics to find the root cause.
11. A distributed test harness started hanging only on hosted runners during peak times—outline capacity, ephemeral environment, and throttling checks to debug the problem.
12. Workflow steps that mount secrets are failing due to expiring tokens—design a renewal and short-lived credential strategy to avoid mid-run expiry issues.
13. A scheduled maintenance window caused many workflows to back up and then flood after recovery—describe queuing and smoothing strategies to prevent post-maintenance storms.
14. An action's binary dependency started returning corrupt data—design artifact verification and fallback strategies for critical third-party binaries used in workflows.
15. Runners behind a proxy intermittently fail TLS verification—list debugging steps and proxy configuration checks required in large enterprise proxies.
16. A workflow that clones many submodules hits URL rate limits—propose SCM-side and CI-side mitigations to avoid hitting provider limits under scale.
17. Actions UI shows `workflow run in progress` but no runner logs are produced; explain how to access runner host logs and reconstruct what happened.
18. A workflow failed after a GitHub API schema change in a third-party action—describe how to detect and insulate workflows from third-party API changes.
19. Job artifacts are missing for runs older than a retention threshold though storage shows objects—investigate retention policy drift and reclaim processes.
20. A workflow step that builds containers occasionally produces images that fail validation on deployment clusters—design end-to-end build validation and test harness to catch these issues earlier.
21. A cross-repo workflow trigger fails due to insufficient permission propagation—explain permission models and changes required to enable safe cross-repo workflows.
22. The Actions billing unexpectedly increased for a team; identify investigative steps to find the cost drivers and propose guardrails to prevent future surprises.
23. A flaky runner produced nondeterministic permissions on created files—explain how to enforce consistent umask and file ownership across runner families.
24. Workflow runs sometimes stall indefinitely in `queued` state despite apparent capacity—debug queue system, runner heartbeats, and dispatching logic to identify stuck runs.
25. A corporate proxy certificate rotation caused many runs to fail silently; outline a recovery plan and tooling to detect and pre-warn on cert rotations.
