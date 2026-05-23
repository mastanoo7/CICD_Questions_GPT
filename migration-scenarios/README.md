# Migration Scenarios — Advanced Interview Questions

1. Your company plans to migrate from Jenkins to GitHub Actions for hundreds of pipelines; describe the discovery, migration sequencing, and validation steps to minimize risk.
2. A lift-and-shift migration of CI agents to cloud caused unexpected network egress cost spikes—explain cost-aware migration patterns and pre-migration analysis.
3. Migrating artifact storage from on-prem Nexus to Artifactory SaaS involves access and retention differences—outline data migration, consistency checks, and cutover validation.
4. Moving to GitOps from imperative deployments requires importing live resources—design a safe import strategy that avoids destroying live resources.
5. Consolidating multiple Azure DevOps orgs into one caused pipeline naming collisions—propose a namespace mapping and validation plan to reconcile pipelines.
6. A migration to centralized secrets store caused credential access failures—detail migration sequencing and testing for secret backends to avoid mass outages.
7. Migrating from VM-based runners to Kubernetes agents introduced tooling incompatibilities—describe compatibility validation and phased migration strategies.
8. A migration to a managed CI vendor must meet data residency and compliance—explain approaches to partition data and demonstrate compliance during migration.
9. Migrating monorepo pipelines to a new orchestration model caused build duplication—propose strategies to avoid redundancy and preserve artifact provenance.
10. A migration plan requires keeping both systems in sync for a transition period—design sync mechanics for artifacts, logs, and pipeline metadata.
11. Migrating from classic release pipelines to YAML caused process drift—describe governance and training to ensure consistency after migration.
12. A refactor to split large shared libraries into smaller packages broke dependency consumers—outline compatibility shims and migration paths.
13. Migrating to a different container registry caused image tag collisions—design tag resolution and canonicalization to avoid ambiguity during migration.
14. A migration introduced a period where both old and new systems could deploy; propose safeguards to prevent dual deployments and conflicts.
15. Migrating SAST/DAST integrations to a new scanner caused inconsistent findings—explain validation and tuning to preserve historical triage context.
16. A large-scale migration must preserve pipeline execution history for audits—propose an archive and queryable migration for historical pipeline data.
17. Migration to a new CI platform changed artifact formats—design compatibility layers and adapters to allow gradual cutover.
18. Migration revealed gaps in test coverage for infra provisioning; propose retrofitting tests and pre-migration smoke tests to validate infra behavior.
19. A migration requires re-certifying pipelines under compliance—describe audit evidence and validation to satisfy compliance owners during migration.
20. Coexistence of two CI systems created confusion for developers—design a migration communications and enforcement plan to route developers to the new system.
21. A migration must ensure reproducible builds post-cutover—explain steps to validate reproducibility across environments and platforms.
22. Rolling back a partial migration is needed due to regression—outline rollback plan and how to ensure consistent state after rollback.
23. Migrating secrets store required re-encrypting secrets with a new KMS causing mid-run failures—explain strategies for staged re-encryption and validation.
24. Migration to managed SCM changed webhook semantics causing missed triggers—design verification tests and fallback trigger paths during migration.
25. Post-migration, monitoring and alerting must be consolidated—describe how to rewire observability and establish new SLOs for the migrated platform.
