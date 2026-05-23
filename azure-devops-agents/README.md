# Azure DevOps Agents — Advanced Scenario Questions

1. Self-hosted Azure Pipelines agents experience intermittent `work folder` corruption after VM snapshot restores—explain causes and agent provisioning practices to avoid corruption.
2. Agent pool scale-up fails due to imbalanced VM image availability in regions—design a multi-region agent image distribution and failover plan.
3. An agent crashed during a critical build leaving partial artifacts; propose strategies for atomic artifact publishing and build resumption.
4. Agent connectivity to Azure DevOps service is flaky behind a corporate proxy—describe proxy validation, persistent connections, and health-check improvements.
5. Agent pools have mixed OS images leading to inconsistent task behavior—design an agent pool governance model to ensure capability alignment and reproducibility.
6. Using ephemeral agents in cloud caused unexpected IP whitelisting issues for downstream services; propose a solution that provides stable egress endpoints for agents.
7. Agents running on spot instances are preempted during critical builds—design fallback and checkpointing strategies to maintain build integrity during preemption.
8. Agents reporting clock skew cause certificate validation failures—explain detection and correction methods and how to enforce time sync across agent fleets.
9. Logging from agents is insufficient for debugging intermittent failures—propose enhanced structured logging and correlation IDs for agent operations.
10. Agent health probes show flapping due to overloaded hosts—design capacity planning and isolation to ensure agent stability.
11. An agent pool lost access to keyvault secrets after a key rotation—outline recovery steps and rotation-safe secret injection patterns for agents.
12. Agents cannot mount network file shares due to SMB version changes—design portable artifact and cache strategies that do not rely on fragile network mounts.
13. Agent maintenance scripts inadvertently changed file permissions and broke builds—propose safe rollout and verification for agent maintenance changes.
14. Agents occasionally report transient DNS failures that break dependency resolution—diagnose DNS configuration and propose resilient DNS strategies for agents.
15. An agent pool exceeded concurrency limits causing fair-share failures—design quota enforcement and priority reservation for critical pipelines.
16. Agent images need frequent security patching; propose a minimal disruption patching strategy with fast rollback and verification.
17. Agents running in private subnets cannot reach external package registries—outline secure egress patterns, caching, and proxy usage for agents.
18. Agent diagnostic data is not preserved for long enough—recommend retention and automated upload for agent crash artifacts critical to RCA.
19. Agents sometimes apply unexpected environment variables from host profile—design environment sanitization to ensure isolation and reproducibility.
20. A sudden surge of builds caused agent provisioning timeouts—recommend pre-warming and burst capacity strategies for predictable CI performance.
21. Agent lifecycle orchestration lacks visibility causing orphaned VMs—design observability and reconciliation loops for agent fleet lifecycle management.
22. Agents cannot access container registries due to expired service connections—describe proactive validation and renewal automation for service connections.
23. An agent process is being exploited via a vulnerable task—explain runtime mitigations and blacklisting tasks while a patch is created.
24. Agents display degraded I/O performance due to noisy neighbors on VM hosts—propose IOPS-limited storage classes or dedicated hosts to protect agent performance.
25. Agent pools have inconsistent tagging and billing metadata—design governance to enforce tagging and enable FinOps reporting for agent usage.
