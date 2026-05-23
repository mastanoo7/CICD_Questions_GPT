# Multi-Cloud CI/CD — Advanced Scenario Questions

1. A multi-cloud deployment suffered region-specific failures due to provider API differences—design an abstraction to handle provider quirks and ensure parity.
2. Artifact replication across clouds was inconsistent leading to failed rollouts—propose reliable cross-cloud replication with verification and retries.
3. Authentication and IAM cross-cloud caused access gaps for pipelines—design a federated identity and least-privilege model for multi-cloud pipelines.
4. A cloud provider outage requires immediate failover to another cloud; outline a practiced DR plan to switch CI/CD and deployment workloads across clouds.
5. Networking and egress differences across clouds caused intermittent failures in tests—explain strategies to normalize network behavior for CI workloads.
6. Multi-cloud runner placement must optimize cost and latency—design a scheduler that balances cost, latency, and regulatory constraints.
7. Secrets management across clouds caused inconsistent secret access—propose a synchronized secret model or per-cloud secret backends with consistent policies.
8. Multi-cloud observability shows divergent metrics schemas—design a normalized telemetry ingestion pipeline that reconciles cloud-specific metrics.
9. A provider-specific feature used by pipelines caused portability issues—explain how to detect and avoid provider lock-in during pipeline design.
10. Deploying to multiple clouds increases blast radius of misconfigurations—describe how to stage and validate configurations safely across clouds.
11. A multi-cloud CI/CD cost model is complex; propose cost attribution and optimization strategies that work across providers.
12. Compliance requirements differ across cloud regions; design pipeline gating to enforce region-specific compliance during deployments.
13. Container image signing and verification must work across registries from different clouds—describe a cross-registry verification workflow.
14. A global rollout must respect data residency; propose CI/CD strategies that ensure artifacts and logs are stored and processed in allowed regions.
15. Multi-cloud DNS and routing complexities caused rollout issues—design an abstracted traffic management approach to handle multi-cloud routing.
16. A multi-cloud Terraform state must be consistent—propose state management and locking patterns for multi-cloud infra provisioning.
17. Cross-cloud networking costs spiked due to artifact pulls—design strategies to minimize cross-cloud egress for CI/CD workloads.
18. A multi-cloud incident required coordinated rollback across providers—explain orchestration mechanisms to execute safe multi-cloud rollbacks.
19. Testing topology differences across clouds cause flakiness—design a test matrix and environment emulation to ensure cross-cloud reliability.
20. A provider-level image signing key compromise affects all clouds—design key management and key-rotation strategies to contain compromise.
21. Multi-cloud deployment ordering caused dependency violations—propose orchestration that respects cross-cloud dependencies and eventual consistency.
22. A migration from single cloud to multi-cloud introduced config duplication—design templating and DRY patterns to avoid duplication and drift.
23. Multi-cloud monitoring and alerting created noisy alerts; propose a consolidated alerting model to reduce noise and provide clear runbooks.
24. Multi-cloud service differences prevented using same deployment artifacts everywhere—suggest tooling and packaging approaches to maximize portability.
25. A multi-cloud rollout requires certifying network and security posture per-cloud—design an automated compliance validation pipeline to certify environments.
