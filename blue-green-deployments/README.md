# Blue-Green Deployments — Advanced Scenario Questions

1. Blue-green switch-over caused session loss for users with sticky sessions—describe how to design session-safe blue-green cutovers.
2. Blue-green deployments required double capacity and cost skyrocketed—propose hybrid approaches to achieve similar safety with lower cost.
3. A DNS-based blue-green cutover was delayed due to TTLs—explain strategies to manage DNS and caching for reliable cutovers.
4. Blue-green rollback failed because of database drift between the environments—design data synchronization and migration patterns to enable safe rollback.
5. Load balancer misconfiguration caused both environments to be active simultaneously—explain detection and rollback steps to avoid split-brain traffic.
6. Blue-green deploys to stateful services caused inconsistent read/write paths—propose design patterns that preserve state integrity across environments.
7. Switching to the green environment triggered untested jobs in downstream pipelines—describe orchestration to ensure downstream systems can handle cutover.
8. A/B test experiments were accidentally exposed during a blue-green deploy—explain how to separate experiment traffic from operational cutovers.
9. Blue-green deploys left behind ephemeral resources causing billing issues—design cleanup and lifecycle policies to reclaim resources post-cutover.
10. Blue/green requires feature flag toggles that drifted—propose synchronization practices to keep flags and deployments aligned.
11. Blue-green strategy inadvertently broke integration tests dependent on environment naming—design stable naming and aliasing to maintain test compatibility.
12. A blue-green approach caused certificate mismatches between environments—outline certificate management to avoid TLS failures during cutover.
13. Blue-green cutover caused cache inconsistency—explain how to coordinate cache invalidation and warming during cutover.
14. The orchestration tool failed to decommission the old blue environment leading to traffic split—design automated safety checks to prevent partial cutovers.
15. Blue-green deployments must pass through compliance checkpoints—describe how to embed audit and approval gates without delaying cutovers unnecessarily.
16. Traffic mirroring to green caused performance degradation—design a safe mirroring approach that avoids performance impact while testing green.
17. A blue-green cutover relied on DNS-based split and some ISPs cached old IPs—explain fallback and verification strategies for such global inconsistencies.
18. Blue-green deployments for microservices caused dependency ordering problems—propose orchestration to ensure consumers are compatible during transition.
19. Blue-green cutover introduced latency spikes due to cold caches—design cache prewarming and traffic ramp strategies to minimize latency impact.
20. Rolling back from green to blue was slow due to long-lived websocket connections—describe connection migration strategies for low-latency rollback.
21. Blue-green cutover caused authentication failures due to cookie domain mismatch—explain validation steps and safeguards for cookie-based auth.
22. Blue-green deployment with stateful DB replicas caused replication lag—propose strategies to ensure data parity before cutover.
23. A blue-green process broke observability dashboards expecting single active environment—design dashboards and tagging to handle active environment shifts.
24. Blue-green deploys triggered CI jobs in other pipelines causing cascading deploys—describe isolation patterns to prevent unintended downstream triggers.
25. Blue-green deployments must be coordinated across multiple clusters—design cross-cluster orchestration and verification to ensure consistent global cutover.
