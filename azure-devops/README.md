# Azure DevOps — Advanced Scenario Questions

1. Azure DevOps organization-level pipelines started failing after an agent pool misconfiguration—describe how you'd isolate pool-level issues versus pipeline-specific faults and remediate without losing capacity.
2. A release pipeline deployed inconsistent versions across slots due to race conditions in artifact promotion—propose atomic promotion strategies and verification steps to ensure consistent releases.
3. Agent pool autoscaling created many VMs that exhausted subscription quotas—design autoscaling safeguards and quota-aware provisioning to prevent subscription exhaustion.
4. A pipeline using classic release tasks failed only in one project due to permission boundaries—explain how to audit and reconcile cross-project permission differences.
5. A YAML pipeline that uses resources: repositories started failing due to token expiration—outline how to secure and refresh pipeline tokens for long-running jobs.
6. Artifact retention policies removed critical build artifacts before a rollback was needed—design retention and archival policies that meet compliance and restore SLAs.
7. An Azure DevOps pipeline that runs Terraform started causing intermittent lock contention; design robust state locking and pipeline orchestration to prevent concurrent applies.
8. A deployment authorizations failure prevented automated promotion to production—describe how to build a resilient approval and emergency bypass process that remains auditable.
9. A sudden increase in pipeline failures correlated with a Microsoft-hosted agent image change—design a validation and canary testing process for hosted agent image changes.
10. Your organization requires enforced container image scanning before deployment; propose an Azure DevOps integration pattern that scales without blocking critical releases.
11. A pipeline executed a destructive script due to an accidental variable interpolation; explain how you'd design variable handling and template safety to avoid command injection.
12. Agent diagnostic logs are insufficient to debug flaky tasks—design logging and telemetry enhancements for Azure Pipelines agents across self-hosted and hosted pools.
13. Cross-project release orchestration started to miss events due to webhook throttling—design a robust event delivery model and retries for cross-project releases.
14. A pipeline's approval step stalled because approvers were out-of-band—propose automation and escalation to maintain SLA for emergency patches.
15. The Azure DevOps audit logs are incomplete for a compliance review—describe how to augment auditability and retain required events for long-term compliance.
16. A migration to YAML pipelines introduced inconsistent behavior compared to classic builds—outline compatibility pitfalls and validation steps for large-scale YAML migration.
17. A private agent pool cannot access external registries behind corporate firewall—propose secure egress solutions and token injection strategies for agent pools.
18. The agent plugin ecosystem caused task deprecation and breaking changes—design a governance process to manage third-party tasks and custom extensions.
19. A pipeline that creates ephemeral environments left DNS records orphaned causing collisions—describe cleanup, DNS ttl management, and idempotent environment naming.
20. A provisioning pipeline accidentally modified subscription-level resources due to mis-scoped service connection—explain how to enforce least privilege service connections and guardrails.
21. Your team needs to scale pipelines across many teams while maintaining cost controls—design a FinOps approach to Azure Pipelines usage and chargeback.
22. A build pipeline intermittently fails with `Agent.OS` mismatch after agent pool changes—diagnose agent capabilities, demand/task compatibility, and resolve agent selection issues.
23. Artifact download performance degrades for large teams—propose CDN, caching, or distributed artifact strategies to reduce latency for Azure DevOps artifacts.
24. Automated tests begin failing after a Microsoft-hosted agent kernel patch—detail how to triage, pin images, and work with vendor support to resolve regressions.
25. An incident required restoring pipelines from a corrupted project—outline steps to recover pipelines, history, and artifacts while maintaining auditability.
