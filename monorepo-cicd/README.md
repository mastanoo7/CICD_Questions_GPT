# Monorepo CI/CD — Advanced Scenario Questions

1. A monorepo change triggers hundreds of pipelines unnecessarily—design a change-detection and selective-build strategy to avoid waste.
2. Build caching across monorepo projects leads to cache invalidation storms—propose cache-keying and dependency tracking strategies to minimize unnecessary rebuilds.
3. Cross-project dependencies produce subtle ordering issues in deploys—explain how to manage dependency graphs and coordinate releases across many teams.
4. Your build agents are overloaded by monorepo builds—propose sharding and resource partitioning approaches to scale monorepo CI.
5. A monorepo migration to new pipeline tooling caused inconsistent behavior—describe compatibility testing and migration sequencing to avoid regressions.
6. Managing permissions and code ownership in monorepo pipelines becomes complex—design ownership and gating model that minimizes blast radius.
7. A monorepo caused long PR feedback loops due to large build times—propose incremental build and test strategies to speed feedback for PRs.
8. Artifact provenance in monorepo is hard to trace; design a manifest model that ties artifacts to specific change sets and build inputs.
9. A global refactor in monorepo caused mass failures—explain strategies to stage large-scale refactors and rollout compatibility shims.
10. Monorepo pipelines produce massive logs and metrics—propose observability strategies to focus on relevant signals for each project.
11. Release coordination across teams in a monorepo led to deployment deadlocks—design orchestration and dependency resolution to avoid deadlocks.
12. A monorepo's shared libraries cause semantic versioning challenges—explain versioning and compatibility approaches to manage shared code safely.
13. Implementing canary releases for a monorepo where components are tightly coupled—describe techniques to isolate canaries and measure impact.
14. A monorepo introduced circular build dependencies—propose refactor and build graph strategies to eliminate circular dependencies.
15. Monorepo branch hygiene issues cause pipeline explosions—design policies and tooling to enforce branch and pipeline hygiene.
16. A monorepo migration split into multiple repos while preserving history—outline strategies to extract modules and maintain CI continuity.
17. A centralized test environment for monorepo components becomes a bottleneck—design distributed test harnesses to parallelize integration testing.
18. Monorepo builds use heterogeneous toolchains across projects—propose containerized, reproducible build environments to standardize builds.
19. A monorepo introduced costly cross-team coupling via build-time code generation—recommend architectural changes to decouple and cache generated artifacts.
20. Monorepo observability lacks per-team scoping—design dashboards and alerts that map aggregated signals back to owning teams.
21. A monorepo's migration to CI-as-code broke legacy scripts—design compatibility layers to allow gradual migration and reduce disruption.
22. Managing secrets per subproject in monorepo is complex; design secret scoping and least-privilege access for monorepo pipelines.
23. Monorepo pipelines must satisfy different compliance regimes for subprojects—propose policy enforcement mechanisms that honor per-project constraints.
24. A single misconfigured pipeline in monorepo caused broad outages—design blast-radius containment patterns and per-project isolation to prevent such incidents.
25. A monorepo growth plan requires governance to prevent pipeline sprawl—recommend governance and lifecycle policies to manage pipeline growth.
