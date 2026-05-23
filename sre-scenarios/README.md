# SRE Scenarios — Advanced Interview Questions

1. A CI/CD platform suffers a cascading failure that impacts build and deploy pipelines across teams; describe the incident triage, containment, and long-term mitigations you'd implement.
2. CI pipelines cause repeated service incidents due to noisy deploys during peak traffic—explain how you'd coordinate deploy windows and implement guardrails to reduce production risk.
3. An SLO for pipeline availability is missed repeatedly; propose reliability engineering initiatives to improve availability and ensure SLAs are met.
4. The platform's on-call rotation lacks necessary runbooks; design prioritized runbooks and playbooks for common CI/CD incidents to lower response time.
5. During a degraded network event, some agents could not reach artifact stores causing failovers to trigger incorrectly—outline failover logic and better resiliency designs.
6. Incident follow-up shows RCA lacked objective data—design telemetry and tracing to ensure comprehensive incident evidence for later analysis.
7. An automated remediation script went awry and deleted critical resources—describe safe automation patterns and approval/guardrails for remediation automation.
8. Build agent fleet health metrics diverge across regions—explain how you'd detect, diagnose, and synchronize health checks for region parity.
9. Flaky integration tests cause false incident escalations; propose an SRE-aligned testing strategy that reduces false positives and focuses on meaningful failures.
10. A long-term performance regression in pipeline latency went unnoticed—design performance SLIs and alerting thresholds to catch slow degradation early.
11. The CI/CD monitoring has coverage gaps for critical components; describe a plan to fill gaps and validate monitoring completeness.
12. A major incident required running a manual release process; propose improvements to automate the manual steps and make the manual path auditable.
13. The SRE team must support disaster recovery exercises for CI platforms; design a DR runbook and measurable exercises to validate RTO/RPO.
14. An SRE-run chaos experiment caused unexpected data corruption—explain safe experiment design, blast radius control, and postmortem practices.
15. CI/CD platform cost surged due to runaway pipelines; propose detection and automatic throttling policies to manage cost while investigating root causes.
16. The platform needs a capacity forecast for upcoming promotions; design forecasting models and data inputs to predict agent and artifact storage needs.
17. A critical monitoring pipeline itself failed and missed upstream alerts—describe how to add monitoring redundancy and self-healing for monitoring systems.
18. SRE must validate that pipeline rollbacks are safe against DB migrations—design tests and gating to ensure rollback compatibility.
19. A vulnerability requires emergency patching of agent images across thousands of runners—describe rollout, validation, and rollback steps under time pressure.
20. The incident command found poor cross-team communication during outages; propose communications protocols and escalation matrices for multi-team incidents.
21. A global outage caused inconsistent job queues across regions; design reconciliation to ensure no duplicate or lost pipeline runs post-recovery.
22. SRE is asked to audit pipeline resilience for regulatory compliance—outline an audit checklist and evidence to provide regulators.
23. A monitoring alert fatigue was caused by noisy CI alerts—propose de-noising strategies and alert lifecycle management to restore signal-to-noise.
24. A pipeline that provisions infra effected negative billing surprises in downstream accounts—design guardrails and pre-deploy cost estimation to prevent surprise costs.
25. SRE is asked to implement a runbook and automation for safe mass rollback of a hazardous pipeline change across all CI systems—describe steps, verification, and rollback testing.
