# Platform Engineering — Advanced Scenario Questions

1. Your platform team needs to provide self-service CI/CD capabilities while maintaining guardrails; design the platform APIs and enforcement points to enable this.
2. A platform upgrade inadvertently changed default quotas and broke critical pipelines—describe rollout validation, feature flags for infra changes, and safety nets.
3. Platform metrics show increasing MTTR for pipeline failures; propose platform-level observability improvements and targeted runbook automation to reduce MTTR.
4. Platform engineers must support tenant onboarding with different compliance needs—design templating and policy assignment for per-tenant platform customization.
5. A change in the platform orchestration caused slow agent provisioning times; outline telemetry to detect regressions and strategies to pre-warm resources.
6. Platform configuration drift was found between regions—explain detection, reconciliation, and GitOps-driven platform config management methods.
7. The platform must expose a catalog of curated images and actions; design publisher validation, signing, and deprecation lifecycle for catalog items.
8. Platform code that manages runner fleets is single-threaded and becomes a bottleneck—propose scaling and sharding for control plane services.
9. Platform engineers need to integrate policy checks (OPA/Gatekeeper) into pipelines—design enforcement points and developer feedback loops to minimize friction.
10. The platform's cost model is opaque leading to over-provisioning; propose FinOps tooling integration and automation to drive rightsizing.
11. Platform needs to provide ephemeral environments for feature branches; architect the environment lifecycle, DNS, credentials, and cleanup automation.
12. Platform upgrade rollback is painful due to stateful changes—describe migration patterns and feature gating to allow safe rollbacks.
13. Platform must support multiple CI backends; design an abstraction layer that allows switching or coexisting CI engines safely.
14. A platform security incident exposed operator credentials; describe immediate containment and long-term secret rotation and access auditing plans.
15. Platform engineers must enable cost-aware scheduling for agents—design signals and mechanisms to prefer cheaper capacity when acceptable.
16. Platform must enforce regulatory data handling in pipelines—explain how to model and enforce data residency and retention within the platform.
17. Platform telemetry suffers from high cardinality—recommend aggregation and sampling strategies that preserve useful signals while reducing noise.
18. Platform automation created resource islands with no owner; propose resource governance and reclamation policies to recover unused resources.
19. The platform needs to orchestrate multi-cloud runner fleets; design a federated control plane with consistent policy enforcement and local autonomy.
20. Platform engineers must be able to test upgrades in production safely—design canary and dark-launch testing strategies for platform changes.
21. Platform onboarding takes too long; propose developer experience improvements and self-service flows to reduce time-to-first-pipeline.
22. A platform-level change cascaded into incompatible library versions across pipelines—explain dependency compatibility testing and contract enforcement.
23. Platform must support secrets zero-trust model; design minimal-privilege secret access patterns and ephemeral credential issuance.
24. Platform telemetry retention is limited; explain a strategy to retain critical operational data for long-term compliance and trend analysis.
25. Platform provides curated build images but vulnerabilities are discovered frequently—design vulnerability update orchestration that minimizes disruption for consumers.
