# Cost Optimization — Advanced Scenario Questions

1. CI costs doubled after teams increased parallelism; design cost controls and prioritization to balance velocity and budget.
2. Self-hosted runner fleet underutilization wastes resources; propose autoscaling policies and pooling strategies to improve utilization.
3. Artifact storage costs balloon due to long retention; design tiered retention and archival policies that satisfy compliance and reduce cost.
4. A migration to managed CI increased recurring spend; propose a cost/benefit analysis and hybrid architecture to optimize recurring costs.
5. Spot instance preemptions reduce cost but increase flakiness; explain a cost-risk model and strategies to safely use preemptible capacity.
6. An organization needs to implement FinOps for CI; propose tagging, chargeback, and reporting mechanisms to attribute CI costs to teams.
7. Caching strategies reduced build time but increased storage costs—design a cost-effective cache retention and eviction strategy.
8. CI runs are creating many ephemeral environments with high cost—propose lifecycle policies and on-demand pooling to reduce spend.
9. A monorepo build duplicates work causing unnecessary compute spend—design incremental builds and artifact reuse to avoid duplicate work.
10. Third-party scanning as-a-service costs scale linearly with builds—propose staged scanning and sampling to reduce costs while maintaining security.
11. The CI platform needs to control costs across multiple cloud providers—design multi-cloud cost tracking and runner placement optimization.
12. A centralized build cluster uses expensive instance types for general workloads—recommend instance right-sizing and node tiering for cost efficiency.
13. CI-related egress charges spiked due to artifact downloads; propose caching and replication strategies to reduce egress fees.
14. A large number of idle long-running runners drive costs; design idle detection and reclamation policies to reclaim unused capacity.
15. Cost optimization caused an increase in build latency; propose SLO-based cost reductions balancing performance and budget.
16. An enterprise requires automated cost caps per team; design enforcement mechanisms and emergency allowances for critical work.
17. A change in image size increased transfer costs; propose minimal image build practices and layer reuse to reduce transfer volume.
18. CI audit and retention policies create storage overhead—propose deduplication and compressed archival strategies to lower storage costs.
19. A scheduled large-scale test run should be deferred to off-peak cheaper periods—design scheduling policies and incentives to shift workloads.
20. A sudden licensing cost increase for a scanning tool requires rapid mitigation—outline temporary and permanent measures to reduce licensing exposure.
21. Multi-region artifact replication is expensive—design selective replication policies and on-demand replication for critical artifacts.
22. Unmonitored third-party dependencies caused additional license fees—explain how to detect and control license-related costs in CI pipelines.
23. The CI platform's logging retention is costly; propose an approach to keep critical logs while thinning volume via summarization and sampling.
24. Implementing a chargeback model caused teams to avoid necessary tests—design incentives and protected budgets for essential reliability work.
25. A cost-saving initiative consolidated runner types but increased complexity—recommend governance to balance operational complexity and cost savings.
