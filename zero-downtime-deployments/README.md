# Zero Downtime Deployments — Advanced Scenario Questions

1. A zero-downtime deployment failed due to long-lived TCP connections; describe connection draining and listener strategies to avoid service disruption.
2. A schema migration took longer than expected and blocked cutover—design non-blocking migration patterns and safe deployment sequencing.
3. State synchronization across blue/green deployments caused user-visible inconsistencies—explain approaches to synchronize state or avoid state during cutovers.
4. Rolling deployments caused brief spikes in error rates due to pod churn—propose readiness and graceful shutdown tuning to maintain availability.
5. A deployment that used session affinity failed during cutover; design a session migration or stickiness-agnostic approach to preserve zero downtime.
6. Canary rollback didn't roll back stateful changes; explain how to design stateful services for reversible deployments.
7. A zero-downtime strategy depended on a shared cache invalidation which failed—design robust cache invalidation for live deployments.
8. Connection draining with load balancers timed out causing 502s—describe tuning and graceful handling to avoid downtime during drain.
9. A service mesh integration caused sidecar restart storms during deploys—outline safe sidecar upgrade processes and health-check integration.
10. Rolling updates of a stateful set caused data loss—describe safer upgrade patterns for stateful workloads to preserve data integrity.
11. A canary misconfiguration allowed partial traffic to hit an unsafe version; explain traffic-splitting safeguards and verification before increasing traffic.
12. A release with feature toggles caused inconsistent behavior across instances—design flag rollout coordination to ensure consistent experiences during deployment.
13. A zero-downtime deploy requires database backfill; propose techniques to perform backfills without blocking production reads/writes.
14. A multiregion zero-downtime strategy failed to consider DNS propagation delay—explain DNS-aware deployment orchestration and pre-warming.
15. Deployments to mixed runtime environments caused compatibility failures; propose compatibility testing and graceful capability negotiation during deploys.
16. A streaming service couldn't gracefully migrate consumers during deploy—design consumer migration and backwards-compatible protocol upgrade patterns.
17. A zero-downtime upgrade of API contracts introduced subtle client breakage—explain versioning strategies and compatibility guarantees to avoid client failures.
18. Deploying changes to a service mesh config caused a mesh-wide outage—design safe rollouts for control-plane config changes.
19. A cache warmup step is required post-deploy and causes latency spikes—design cache warming and staged traffic ramping to minimize impact.
20. A dependency order between services required changes to deployment sequence—describe orchestration to satisfy inter-service dependencies with zero downtime.
21. A canary that relied on user sampling exposed skewed metrics; explain how to ensure representative sampling for canary analysis.
22. Feature flag rollback is too slow to prevent incidents—design fast rollback mechanisms and automated rollback triggers based on signal thresholds.
23. A deployment requires secret rotation which must occur without downtime—describe coordinated secret rotation and access strategies during rollout.
24. A service used sticky database connections that made graceful shutdown complex—propose connection pooling and draining strategies to enable zero downtime.
25. Your platform must guarantee zero-downtime for critical services during major infra changes—outline architecture and operational practices to meet that guarantee.
