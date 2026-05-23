# Azure DevOps Troubleshooting — Advanced Scenario Questions

1. Pipelines intermittently fail with `unauthorized` when accessing secured feeds; explain how you'd trace service connection, token expiry, and scope issues.
2. A pipeline that previously succeeded now fails due to upstream artifact format change—outline a compatibility strategy and rollback for artifact consumers.
3. Hosted agent outages caused many pipelines to queue—design a hybrid recovery plan that quickly shifts critical workloads to self-hosted agents.
4. A deployment group reported inconsistent application versions across targets—describe investigative steps to reconcile versions and correct deployment orchestration.
5. Agent update broke certain tasks due to breaking changes—explain rollout testing and canary strategies for agent updates.
6. Artifact retention policy misconfiguration deleted important test data—propose validation, safe-default policies, and automated retention audits.
7. A pipeline's YAML templates stopped resolving across projects after a refactor—diagnose cross-project resource resolution and permission requirements for templates.
8. A sudden surge in parallel pipelines exposed race conditions in environment provisioning tasks—explain how to reproduce and patch race conditions.
9. A scheduled pipeline ran at the wrong cadence due to timezone mismatch—describe correct timezone handling for scheduled pipelines across global teams.
10. A pipeline that orchestrates release gates failed to send notifications to external systems—troubleshoot connectivity and retry semantics for gate callbacks.
11. Resource locking failures caused deadlocks in deployment pipelines—design lock acquisition and timeout strategies to prevent deadlocks across projects.
12. A pipeline fails only on Microsoft-hosted agents but not on self-hosted—explain diagnostic differences and resolution approaches for hosted vs self-hosted behaviors.
13. A pipeline job fails to authenticate to Azure Key Vault due to policy changes—outline steps to restore access and design resilient key access for pipelines.
14. The build pipeline experiences intermittent high CPU during certain tasks—detail how you'd profile tasks and propose mitigations for CPU-heavy operations.
15. Releases started failing after a Git provider migration—list troubleshooting steps for SCM integration, webhooks, and token mapping issues.
16. A pipeline run became stuck in a `Cancelling` state leading to resource leaks—describe steps to detect, force-cancel, and prevent stuck cancellation states.
17. A secret variable was used in a script and leaked into telemetry—design detection and redaction plus pipeline-enforced secret usage patterns.
18. Pipeline performance degraded when the number of parallel PRs increased—propose scaling and prioritization strategies to maintain PR throughput.
19. A deployment pipeline attempted to deploy to a deleted environment causing failures—explain how to validate environment existence and add safe guards to pipelines.
20. Diagnostics show intermittent network packet loss between agents and the service—describe how to measure, mitigate, and route around network instability.
21. A retained artifact failed checksum validation during restore—outline steps to validate storage integrity and recover usable artifacts.
22. Pipeline artifacts become orphaned when project deletion occurs—suggest recoverability mechanisms and enforced archival before destructive operations.
23. A complex pipeline involving multiple service connections failed due to a cross-tenant permission change—detail remediation and least-privilege service connection design.
24. A build completed but deployment stage could not find the artifact due to naming changes—explain manifesting artifact IDs and making artifact resolution robust.
25. A critical pipeline intermittently fails with `Agent.JobMonitoring` errors—describe investigation steps into agent telemetry, connectivity, and task execution.
