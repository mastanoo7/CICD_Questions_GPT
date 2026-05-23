# Jenkins Kubernetes Agents — Advanced Scenario Questions

1. Agent Pods provisioned by the Jenkins Kubernetes plugin remain in Pending state intermittently—list diagnostic steps to determine scheduler, node, PVC, or image issues and remediation.
2. Agent Pods sometimes never terminate leaving many orphaned resources; propose lifecycle management and garbage collection strategies to prevent node saturation.
3. Kubernetes nodes hosting agents experience noisy-neighbor effects from heavy CI jobs—design node tainting, dedicated node pools, and resource quota strategies to isolate CI workloads.
4. You observed image pull throttling causing agent startup failures—describe mitigation such as pulling from internal registries, image caching, and node-level pre-pulling strategies.
5. Agent Pods require restricted network access but occasionally need external services for tests; design secure egress controls and ephemeral bastion patterns to support tests safely.
6. A CI job requires privileged container access for a hardware test but must be constrained—describe how to safely run privileged workloads on Kubernetes agents with minimal blast radius.
7. Agents rely on PVCs for cache but PVC latency causes test flakiness; propose storage architecture changes or caching alternatives to reduce latency and improve reliability.
8. Scaling agents up caused cluster autoscaler thrashing—explain how to tune autoscaler parameters, use bin-packing strategies, and pre-warm capacity to stabilize provisioning.
9. A rogue pipeline created many Jobs and CRDs, exhausting Kubernetes API server—describe quotas, admission controls, and rate-limiting patterns to protect the control plane.
10. Agent Pods fail intermittent DNS resolution leading to flaky network calls; propose debugging steps and DNS resilience configurations for clusters used by CI.
11. Agent pools span multiple clusters; deployments show inconsistent agent behavior—explain cross-cluster topology considerations and how to achieve consistent agent runtime environments.
12. A Kubernetes upgrade changed CNI behavior and broke agent networking—describe a safe plan to validate CNI changes before upgrading agent clusters.
13. Secrets mounted into agent Pods are being cached in local files leading to potential leakage—explain secure secret handling and ephemeral credential injection alternatives.
14. A build that runs fuzz testing consumes node memory and OOMKills other agent Pods—propose isolation and QoS adjustments to protect cluster stability.
15. Agent startup uses an initContainer that downloads heavy dependencies causing long cold-starts—describe alternative dependency caching and sidecar strategies.
16. CI agents need GPU access in a Kubernetes cluster but scheduling fails under load—design a GPU allocation and fair-share strategy for CI workloads.
17. You must ensure agent Pods run with minimal privileges and pass security scans; describe PodSecurity and OPA/Gatekeeper policies you would implement for agent clusters.
18. Agent Pods sometimes pick up stale node-local caches causing inconsistent build outputs—explain cache invalidation and ephemeral workspace patterns to ensure determinism.
19. A mass agent eviction occurred during node maintenance causing pipeline failures—create an agent resilience plan including graceful eviction, checkpointing, and retries.
20. Agent images need frequent updates for toolchain patches; propose an automated build-and-rollout strategy for agent images that minimizes disruption.
21. Agents occasionally cannot reach external artifact repositories due to egress NAT exhaustion—diagnose NAT bottlenecks and propose scalable egress solutions (egress gateways, SNAT pools).
22. A compliance requirement mandates tamper-evident agent images; describe a build pipeline that produces signed, reproducible agent images and verification during provisioning.
23. CI workloads generate high cardinality metrics which overload Prometheus—propose metrics aggregation, relabeling, and monitoring strategies for agent clusters.
24. Agent Pod logs are missing crucial debug lines after log rotation; design a reliable log collection and retention pipeline for ephemeral agent logs.
25. A developer needs to debug a failing agent job live; propose a secure ephemeral debugging workflow that preserves security and does not compromise other jobs.
