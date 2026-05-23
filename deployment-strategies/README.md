# Deployment Strategies — Advanced Scenario Questions

1. A blue-green deployment failed to route traffic correctly due to misconfigured load balancer rules—outline rollback and long-term fixes to routing orchestration.
2. A canary deployment failed to detect a latency regression because metrics lacked necessary percentiles—describe how to improve canary metrics and automated decisioning.
3. Rolling updates caused cascading restarts and temporary capacity drops—design pacing and readiness probe strategies to prevent cascading failures.
4. Database schema migration during deployment blocked reads for a critical service—propose deployment and migration strategies that avoid blocking operations.
5. A progressive delivery system misapplied feature flags resulting in inconsistent user experience—explain how to enforce feature flag change controls in deployment pipelines.
6. A multi-service deployment must maintain transactional integrity across services—design orchestration patterns that reduce risk and support compensating actions.
7. Zero-downtime deployments fail under heavy connection draining; describe load balancer and connection-handling adjustments to achieve truly zero downtime.
8. A/B testing rollout accidentally routed traffic without proper user segmentation—design safer segmentation and verification steps during experiment deployments.
9. A canary rollback didn't fully revert database schema changes—outline safe migration strategies that are rollback-capable and non-destructive.
10. Canary analysis produced false negatives because of insufficient traffic; propose synthetic traffic generation and load amplification techniques to validate canaries.
11. Multi-region deployments require coordinated cutovers; design orchestration and safety checks to ensure global consistency and minimize downtime.
12. Blue/green deploys failed due to session stickiness and stateful services—explain strategies to handle sticky sessions and state transfer during cutover.
13. A deployment pipeline uses sidecar proxies but a misconfiguration caused routing loops—explain detection, mitigation, and guardrails to avoid proxy misconfigurations.
14. Feature flag backfills are needed post-deploy and created inconsistent states—design safe backfill patterns and idempotent tasks integrated with deployment pipelines.
15. Canary thresholds are too sensitive, causing noisy rollbacks—describe how to tune thresholds, use statistical tests, and combine signals for robust decisions.
16. A deployment depends on third-party API versions that are incompatible across regions—design compatibility and fallback strategies for external dependencies.
17. A heavy-traffic deployment encountered DNS TTL issues delaying cutover—explain DNS-aware deployment strategies and pre-warming techniques.
18. Deployments to Kubernetes failed due to resource quota exhaustion—propose quota management, preflight checks, and admission controls to prevent deployment failures.
19. A short-lived microservice is frequently redeployed causing instability—design deployment lifecycle and backoff policies for rapidly changing services.
20. A release process requires simultaneous infra and app changes—outline coordination and testing patterns to safely orchestrate combined changes.
21. Deployments must comply with GDPR and regional controls; propose an enforcement model that prevents prohibited deployment actions across regulated regions.
22. Canary rollouts require multiple health-check signals but some signals are noisy—design signal prioritization and composite health scoring to reduce false decisions.
23. A deployment pipeline must ensure that secrets remain secure during rollout; describe secret delivery and access revocation patterns during deployment transitions.
24. Blue-green deployments consume double the capacity; propose cost-optimized deployment strategies that still achieve low-risk cutovers.
25. Progressive deployments rely on external traffic shaping that occasionally fails—design internal traffic shaping and fallback methods embedded in the deployment pipeline.
