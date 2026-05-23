# Production Outages — Advanced Scenario Questions

1. During a major release, a misconfigured pipeline caused a production outage across multiple services—explain containment, rollback, and post-incident preventive measures.
2. An artifact repository outage prevented deployments causing SLA breaches—design short-term and long-term mitigations to restore deployment capacity and prevent recurrence.
3. A regional network partition left a subset of deployments in an inconsistent state—describe reconciliation and eventual consistency strategies to restore global parity.
4. A pipeline accidentally deleted a critical config map in production; explain emergency recovery and controls to prevent destructive pipeline actions.
5. A third-party dependency caused runtime failures post-deploy—describe mitigation steps, canary strategies to prevent wide blast radius, and vendor coordination.
6. A CI provider outage required manual releases for critical patches; outline a validated manual runbook and automation to reduce manual steps over time.
7. A mass rollout triggered by an automated promotion resulted in high error rates; propose progressive rollout and safety checks to prevent uncontrolled promotions.
8. A time-sensitive patch failed to deploy due to approval bottlenecks—design emergency approval paths that are auditable and secure.
9. An outage exposed insufficient observability in staging versus production—describe improvements to ensure parity and reduce blind spots in incidents.
10. A rollback failed leaving half the cluster on the new version—explain how to reconcile partial rollbacks and prevent partial state during rollbacks.
11. A regional data center power event caused inconsistent state in persistent stores—outline recovery plans for stateful systems managed by CI/CD pipelines.
12. An outage revealed that ephemeral environment teardown left orphaned dependencies causing resource exhaustion—design cleanup and billing reclamation strategies.
13. A sudden surge in traffic after a feature launch caused pipeline-enabled autoscaling to fail—investigate metric gaps and autoscaling failure modes.
14. A pipeline secret misconfiguration during deploy exposed credentials leading to compromise—detail containment, rotation, and auditing steps post-outage.
15. The incident required coordination with external vendors and regulators—describe stakeholder communication and evidence collection practices during an outage.
16. An outage investigation found missing run-level metadata for released artifacts—propose enrichment of pipeline metadata to improve traceability.
17. A CI/CD pipeline acted on stale environment metadata causing destructive operations—design caching and validation patterns to ensure fresh metadata before actions.
18. A production outage was triggered by a flaky test not caught in pre-release; propose test reliability measures and pre-release test amplification.
19. A distributed cache invalidation during deploy caused cache storms—explain safe cache invalidation strategies during releases.
20. An outage exposed insufficient RBAC on deployment tools—recommend RBAC changes and emergency rights revocation procedures.
21. A fatal outage resulted from a misapplied Terraform change—describe how to detect, revert, and recover from infra-as-code mistakes executed via CI.
22. The outage revealed a lack of canary guardrails for critical services—design a canary safety platform integrated into CI/CD pipelines.
23. A pipeline that coordinates cross-team releases accidentally skipped a critical dependency—explain orchestration validation and dependency checks to enforce ordering.
24. An outage caused due to certificate expiry affected CI communication—design certificate lifecycle management and monitoring to avoid expiries.
25. After an outage, teams need to demonstrate improved reliability—propose measurable KPIs and change-control policies to prevent regression.
