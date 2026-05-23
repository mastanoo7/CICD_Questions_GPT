# GitHub Actions — Advanced Scenario Questions

1. Self-hosted GitHub runners intermittently fail to start jobs with TLS handshake errors after certificate rotation—explain how you'd diagnose and remediate the fleet-wide TLS rollout.
2. A spike in PR activity caused the GitHub Actions queue to back up and used up runner capacity; design autoscaling strategies and prioritization policies for enterprise workloads.
3. A workflow that deploys to production ran from a forked PR due to misconfigured permissions and caused an unauthorized deployment—detail immediate response and long-term process/permission fixes.
4. A large matrix build fails nondeterministically under high concurrency on self-hosted runners; describe how you'd capture environment diffs and isolate flaky tests.
5. The Actions API started returning 5xx errors causing workflow dispatch failures; outline incident response steps including fallback triggers and notification to teams.
6. Runners lose connectivity to the GitHub service intermittently causing job aborts—list network and runner-level checks to stabilize connectivity and avoid job corruption.
7. An org-wide secret was mistakenly overwritten in GitHub Actions and caused pipeline failures—describe recovery and controls to prevent accidental secret changes.
8. A lengthy workflow holds runner capacity for hours blocking other work; propose techniques to offload or chunk long tasks and implement ephemeral worker patterns.
9. Dependency caching across workflows became inconsistent leading to nondeterministic builds—design a cache key and validation strategy to ensure cache correctness.
10. An attacker compromised a self-hosted runner and used it to access internal networks—describe containment, evidence preservation, and runner hardening best practices.
11. A critical deployment workflow runs only in the default branch but was accidentally duplicated on a feature branch triggering production deploy—explain how to design branch protections and gating to avoid this.
12. Hosted runner capacity limits during peak windows forced teams to wait—propose a hybrid hosted/self-hosted strategy and cost-effective provisioning model.
13. A workflow step leaked secrets into build logs during errors—outline detection and pipeline patterns to guarantee redaction across steps and third-party actions.
14. Custom actions used by many repos introduced a breaking API change—design a deprecation and compatibility strategy for widely used reusable actions.
15. Large monorepo workflows execute many independent jobs and saturate API rate limits—propose coordination and retry strategies to avoid service throttling.
16. A workflow running Terraform lost state access due to concurrent runs—describe locking and orchestration strategies to ensure safe infra changes via Actions.
17. An organization needs provenance for artifact builds performed by Actions; design a signing and attestation flow that integrates with existing artifact storage.
18. A scheduled workflow created a surge of ephemeral environments that linger and accumulate costs—design lifecycle policies and automation to reclaim unused ephemeral resources.
19. GitHub Actions logs are not integrated into central logging and are hard to query during incidents—propose an aggregation and observability pipeline to centralize runner and workflow telemetry.
20. Runner image drift causes inconsistent toolchains across self-hosted runners—describe reproducible image pipelines and verification checks to ensure homogeneity.
21. A third-party action included vulnerable dependencies that were vendored into many workflows—explain detection, fast mitigation, and remediation across thousands of repos.
22. You must enforce organization-wide policy (e.g., disallow certain actions) but need flexibility for exceptions—design a policy enforcement and approval workflow for Actions.
23. A multi-region deployment job using Actions consistently fails in one region due to network MTU differences—outline debugging steps and deployment design to account for regional network variations.
24. GitHub Actions billing exploded after some repos started using large runners—describe governance, cost controls, and chargeback models for managing Actions spend.
25. A workflow used OIDC to get short-lived credentials but occasionally failed due to clock skew or token issuance errors—design robust OIDC usage patterns for Actions.
