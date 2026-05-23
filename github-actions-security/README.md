# GitHub Actions Security — Advanced Scenario Questions

1. A supply-chain compromise via a popular action was discovered after it was used in thousands of workflows; outline containment, remediation, and org-wide mitigation steps.
2. A malicious PR attempted to modify workflows to exfiltrate secrets—describe detection signals and preventative controls in repo and org policy to block such PRs.
3. OIDC trust between Actions and cloud provider intermittently fails causing deployments to fail—debug OIDC flow and recommend robust token verification and retry logic.
4. An external action uses network access to reach internal APIs from workflows; design network isolation and egress controls to prevent unauthorized network access.
5. Secrets rotation caused some workflows to fail because old tokens were cached—propose caching, TTL, and rotation-safe usage patterns for secrets in workflows.
6. An attacker gained write access to an action used in many repos—explain an emergency mitigation playbook and long-term measures such as action provenance verification.
7. You need to enforce that only audited actions run in production workflows—design an allowlist, attestation, and verification process integrated into the workflow runner.
8. A third-party action introduces dependency confusion risk; describe how you'd detect and prevent dependency poisoning when actions pull external packages.
9. Workflows require least-privilege cloud creds but some jobs request broad scopes—design an OIDC role-assumption model that grants narrowly scoped short-lived credentials.
10. A token leak occurred via logs archived to an external storage provider; propose secure logging and redaction policies for workflow artifacts.
11. A compromised runner used for lateral movement into internal systems—outline containment, incident response, and architectural changes to limit lateral attack surface.
12. You must provide cryptographic provenance of workflow runs for compliance—design a system of build attestations and verifiable logs for GitHub Actions.
13. An action triggers external side effects during PR validation causing accidental state changes—describe sandboxing, dry-run modes, and gating to prevent side effects.
14. Your org has to enforce branch protections and workflow approvals for critical repos—explain how to map org security policy to workflow enforcement in Actions.
15. Vulnerability scanning at build-time is slowing pipelines; suggest a staged scanning approach to surface critical findings early without blocking developer flow.
16. A rogue contributor introduced secrets into code; outline detection via SAST, remediation steps, and preventive policy for pre-commit and CI checks.
17. You need to ensure actions used by production pipelines are reproducible and auditable—describe build pipelines and attestation methods for reusable actions.
18. GitHub App permissions used by Actions are too broad; propose least-privilege policies and monitoring to detect irregular permission escalations.
19. Your compliance team requires complete provenance tying code, build, and deployed artifact—detail data points to capture and how to secure and query that provenance.
20. An enterprise requires isolation of untrusted third-party actions; design an execution sandboxing model that limits filesystem and network access for third-party code.
21. A bulk rollback of secrets is required after a breach—explain orchestration to rotate secrets across CI, runners, and deployed systems with minimal service impact.
22. An action was repackaged with malicious code and the registry accepted it; propose registry vetting and signing policies to prevent supply chain tampering.
23. A build environment variable was used to bypass policy checks in workflows—describe policy enforcement points and runtime verification to detect bypass attempts.
24. GitHub Actions audit logs are voluminous and hard to analyze for security incidents—recommend approaches to centralize, enrich, and query Actions audit events.
25. A security requirement mandates isolation of production deployment workflows into hardened runner pools—describe how you'd implement and enforce hardened runner pools.
