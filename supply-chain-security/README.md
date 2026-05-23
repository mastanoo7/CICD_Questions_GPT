# Supply Chain Security — Advanced Scenario Questions

1. A malicious NPM package made it into your build and was promoted to production; describe detection, containment, and org-wide remediation for dependency poisoning.
2. SBOM generation failed intermittently, and downstream verifiers accepted unsigned artifacts—propose hardened SBOM signing and verification workflows integrated into CI.
3. A container image scanner missed a critical vulnerability; explain how to harden scanning, triage false negatives, and add defense-in-depth for image distribution.
4. A CI pipeline relied on a public builder that was compromised—design a migration plan to trusted builders and attestation mechanisms for build provenance.
5. A developer installed a local patched dependency bypassing checks and caused a supply-chain incident—describe controls to detect and prevent unauthorized local binary usage in CI.
6. Artifact registries accepted unverified uploads—design registry-side policies to enforce signing, provenance, and vulnerability gates before promoting artifacts to production.
7. A third-party plugin used in many pipelines introduced telemetry exfiltration; propose detection and containment approaches and how to sanitize impacted pipelines.
8. Your compliance team requires multi-signer attestations for production artifacts—design signing workflows and verification steps across CI platforms.
9. A transitive dependency in a widely used library was poisoned; explain incident remediation and vendor coordination to prevent recurrence.
10. An image build pipeline used cached base layers with known vulnerabilities—propose base image management, rotation, and rebuild policies to remove vulnerable layers.
11. A compromised CI account pushed a malicious build; describe how to revoke trust, rebuild artifacts, and ensure new artifacts are trusted.
12. A CI toolchain component was tainted in transit—design integrity checks and reproducible build practices to detect tampering in toolchain components.
13. A supply-chain policy caused too many false positives halting releases—propose triage and policy tuning approaches to balance security and throughput.
14. A signed artifact could not be verified in the deployment cluster due to missing CA roots—design trust bootstrapping and key distribution for verification across environments.
15. A dependency mirror was hijacked and served malicious packages; explain mitigations and how to detect mirror poisoning early.
16. A vendor's SBOM format changed breaking verification tooling—describe how to build resilient verification that tolerates format evolution.
17. The build environment allowed remote code execution during builds; propose hardening and isolation measures to prevent build-stage compromise.
18. Image provenance metadata was stripped during artifact mirroring—design an end-to-end propagation strategy to keep provenance intact.
19. A vulnerability scanner insertion point is too late in the pipeline—redesign pipeline placement for earlier detection while preserving developer flow.
20. A CI orchestrator accepted unsigned action/workflow templates—propose repository-level enforcement to require signed and reviewed templates.
21. You need to implement emergency unpublish of artifacts discovered to be malicious—describe orchestration to block, revoke, and replace artifacts across registries.
22. A secret used to sign artifacts was compromised—outline processes to re-sign and re-verify artifacts and to inform downstream consumers.
23. A component in the supply chain introduced licensing violations—explain how to detect licensing issues and block artifacts until resolved.
24. A scanned vulnerability had no available patch but is exploitable in production—design compensating controls and mitigation steps to minimize risk.
25. You must build a cross-platform attestation model that integrates Jenkins, Actions, and Azure DevOps—describe data points to capture and a unified verification flow.
