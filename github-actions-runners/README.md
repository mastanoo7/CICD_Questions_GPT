# GitHub Actions Runners — Advanced Scenario Questions

1. Self-hosted runner images drifted and introduced inconsistent build failures—describe how to create reproducible runner images and rolling upgrade strategies.
2. Runner autoscaling created many ephemeral VMs that did not terminate, exhausting cloud quotas—diagnose causes and propose autoscaler safeguards and termination reconciliation.
3. A fleet of runners was compromised via a vulnerable dependency in the runner image—outline incident response and long-term hardening for runner images.
4. Runner registration tokens were leaked; explain how you'd revoke, rotate, and re-provision runner registrations at scale without major disruption.
5. A region's runners become unavailable due to cloud provider incident—design a runner placement and failover strategy to maintain CI capacity across regions.
6. Self-hosted runners experience filesystem corruption causing build artifacts to be lost—propose filesystem choices, backup/restore patterns, and ephemeral workspace recommendations.
7. Implementing per-repo runners created maintenance overhead—design multi-tenant runner management patterns that balance isolation and operational cost.
8. Runners are creating excessive outbound connections to artifact registries causing egress cost spikes—propose caching and egress optimization techniques.
9. A maintenance script mistakenly deregistered many runners during a patch window—describe safety checks and orchestration patterns to prevent accidental mass deregistration.
10. Runners use Kubernetes-backed ephemeral pods but sometimes fail to mount secrets—investigate RBAC and CSI driver interactions and propose robust secret injection.
11. A runner misconfiguration allowed escalation to host privileges—design runtime hardening and least-privilege controls for self-hosted runner hosts.
12. Runners intermittently time out contacting GitHub API causing job cancellations—explain mitigation including local queuing, exponential backoff, and health checks.
13. Running heterogenous workloads on the same runner type caused resource contention—propose labeling, scheduling, and dynamic provisioning to optimize utilization.
14. A run displayed non-deterministic environment variables on different runners—outline debugging and policies to enforce environment invariants across runner fleets.
15. Runners that use spot/preemptible instances cause job interruptions—design a resilience model to handle preemption gracefully and resume builds without corruption.
16. The organization requires audited runner configuration changes—propose a GitOps-based runner config pipeline and audit trail for runner lifecycle operations.
17. Runners placed in a VPC could not reach external dependency services intermittently—diagnose NAT, route, and proxy failures and propose high-availability egress designs.
18. A gradual performance regression in runners coincided with kernel security updates—describe how to correlate telemetry, pin kernel versions, and test patches safely.
19. A developer attempted to debug a failing runner by SSHing into host and left credentials—design policies and ephemeral privileged access workflows for debugging.
20. Runner metrics are noisy and high-cardinality; Prometheus alerted with many false positives—propose metric curation, relabeling, and alert tuning strategies.
21. A process inside runner containers spawned workloads on the host, bypassing isolation—describe containment strategies and runtime policy enforcement (seccomp, AppArmor).
22. Runners need to access internal credential stores but should not expose them to untrusted jobs—design credential plumbing and ephemeral injection mechanisms for secrets.
23. A locked-down network prevents runners from reaching GitHub; design a proxy and NAT approach that preserves security while enabling runner operations.
24. Runner host OS patches need to be rolled out with minimal disruption—create a blue/green or rolling patch strategy with health checks and rollback capability.
25. You must scale runner fleet globally while keeping images small and boot fast—propose image layering, CDN-backed artifacts, and fast start strategies.
