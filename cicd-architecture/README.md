# CI/CD Architecture — Advanced Scenario Questions

1. Design a CI/CD control plane for an enterprise that must support 2000 repositories, multiple teams, and strict isolation—describe component placement, multi-tenancy, and failure domains.
2. A single-region CI control plane must be converted to active-active multi-region for lower latency and DR—explain data synchronization, jobs, and artifact storage challenges.
3. Your architecture must guarantee eventual consistency for pipeline state across controller replicas—discuss data models and reconciliation strategies to avoid duplicate or lost pipeline runs.
4. How would you design a CI/CD control plane that enforces policies (security, compliance) across Jenkins, GitHub Actions, and Azure DevOps uniformly?
5. A proposed architecture uses a shared artifact store that became a reliability bottleneck—design a highly available, geo-distributed artifact strategy that avoids single points of failure.
6. Design a service mesh-aware deployment workflow that integrates with progressive delivery tools while ensuring safe canary traffic routing and rollback capability.
7. An enterprise needs to centralize observability for CI platforms; propose an architecture that aggregates builds, runner metrics, and deployment traces with minimal overhead.
8. How would you architect secrets management across CI platforms to meet separation-of-duty and auditability requirements while enabling automated pipelines?
9. Discuss tradeoffs between a single multi-tenant CI system and multiple tenant-dedicated CI clusters in terms of operational cost, isolation, and governance.
10. Architect a pipeline execution model that supports both quick PR feedback and slow heavy integration tests without duplicating builds or artifacts.
11. You need to ensure artifact immutability and provenance—describe how to design a metadata model that ties SCM commits, build logs, and artifacts for forensic audits.
12. Design a CI/CD platform that integrates SAST/DAST and artifact signing but minimizes developer impact—explain pipeline stages and gating policies.
13. A global enterprise requires compliance with multiple regional data residency laws; design a CI/CD architecture that respects regional constraints while enabling central governance.
14. How would you design agent placement and scheduling across cloud providers and on-prem clusters for optimal cost and latency?
15. Outline an HA/DR plan for critical CI controllers that includes backup, failover, and recovery time objectives for enterprise SLAs.
16. Design observability and tracing for a multi-platform CI/CD ecosystem to support cross-platform RCA and end-to-end tracing of releases.
17. Describe an architecture that supports GitOps workflows at scale, including reconciliation controllers, rate limits, and progressive rollouts.
18. Propose a governance model that integrates policy-as-code for pipelines and enforces it across heterogeneous CI systems.
19. How would you model capacity planning and autoscaling for build agents across thousands of concurrent jobs with predictable SLAs?
20. Design a cost-allocation and chargeback mechanism for CI usage that integrates with cloud billing tools and enforces FinOps controls.
21. Architect a migration strategy to split a monolithic CI system into smaller domain-specific CI clusters with minimal disruption.
22. Your architecture must detect and mitigate supply-chain risks automatically; design components to scan, attest, and quarantine suspect artifacts.
23. Describe the control plane and data plane separation in CI architecture and the benefits for scalability and security.
24. How would you design blue/green and canary orchestration primitives as reusable pipeline building blocks for multiple teams?
25. Design a resilient artifact promotion and rollback mechanism that ensures consistency across multiple registries and regions.
