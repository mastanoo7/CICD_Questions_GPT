# Scalability Scenarios — Advanced Interview Questions

1. CI pipeline throughput must increase ten-fold during peak product launches—design capacity, autoscaling, and pre-warm strategies to meet demand.
2. The artifact registry cannot handle concurrent downloads causing throttling; propose distributed caching and CDN strategies to scale artifact distribution.
3. A shared build cache heatmap shows hotspots causing contention—describe sharding or tiering approaches to scale caching and reduce contention.
4. Build orchestration control plane becomes a single-threaded bottleneck—design a horizontally scalable control plane architecture with sharding and leader election.
5. A monorepo at enterprise scale causes many unnecessary rebuilds; propose change detection and incremental build strategies to reduce build load.
6. The CI system needs to scale across thousands of concurrent PRs without sacrificing latency—design queueing, priorities, and backpressure mechanisms for fairness.
7. Account-level quota enforcement is required to avoid noisy tenants—design quota enforcement, reservation, and burst handling for multi-tenant CI.
8. Scaling test infrastructure for large integration suites is expensive—propose cost-efficient pooling and on-demand test environments to optimize cost and throughput.
9. The number of plugin integrations grows and control plane API calls increase—recommend strategies to batch, cache, and rate-limit integration calls for scale.
10. The CI/CD monitoring pipeline couldn't ingest high-cardinality metrics—design metric aggregation and downsampling to preserve observability at scale.
11. Scaling ephemeral environment provisioning caused DNS and IP exhaustion—design multi-cluster or ephemeral subnet allocation strategies to avoid exhaustion.
12. Shared services like artifact signing became a throughput choke—design distributed signing or delegated signing approaches to scale signing operations.
13. A cross-team parallel deployment caused orchestration congestion—explain coordination patterns and global scheduler designs to prevent congestion.
14. The organization wants to support multiple clouds and scale runners across them—design federated scheduling and capacity balancing across clouds.
15. Scaling security scans for all builds is costly—propose selective scanning strategies that preserve safety while reducing scan volume.
16. A centralized job scheduler prevented teams from achieving low-latency CI—design a hybrid local/global scheduling model to reduce latency for critical teams.
17. The CI metadata store cannot handle write volume—explain scalable storage alternatives and partitioning strategies for pipeline metadata at scale.
18. Build artifact replication between regions is slow at scale—design an efficient replication pipeline with chunked transfer and parallel replication.
19. The platform must support bursty seasonal workloads—propose capacity planning and contractual cloud reserve models to handle known bursts.
20. A distributed lock used by pipelines does not scale—propose alternative distributed coordination patterns suitable for high-concurrency CI workloads.
21. Scaling approval workflows when thousands of releases need approval—design delegation, automated approval, and evidence collection to scale approvals.
22. The number of distinct agent images exploded causing storage bloat—design image deduplication and shared layer strategies to reduce storage growth.
23. A spike in build failures during peak load required fast triage—describe automated failure triage and classification to accelerate root cause identification at scale.
24. Scaling runner boot times became critical—propose image layering and lazy-loading techniques to reduce effective boot time at scale.
25. The organization needs to add rate limiting across many pipeline producers—design producer-side and consumer-side throttling to maintain platform health.
