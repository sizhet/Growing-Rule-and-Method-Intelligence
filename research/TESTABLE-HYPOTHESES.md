# GRMI — Testable Hypotheses

**Growing Rule and Method Intelligence (GRMI)**  
**DOI repository series:** 101 | **Version:** v0.1.0  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0  
**Status:** Proposed research protocols; no empirical results are asserted.

## 1. Purpose

GRMI investigates whether intelligence can become useful before it becomes mature, and whether confidence-governed utilization can contribute to its maturation. This document converts that proposition and its extensions into falsifiable research hypotheses. It complements [CLAIMS-AND-EVIDENCE.md](CLAIMS-AND-EVIDENCE.md), rather than replacing its evidence ledger.

The unit of investigation may be a rule, transfer operation, method, evaluation method, or structural composition. Each must have an explicit identity, version, scope, evidence references, unresolved residuals, and validation contract. A successful demonstration of an interface is not evidence that the interface improves real-world performance.

## 2. Common experimental discipline

- Separate discovery, development, calibration, and held-out evaluation data by episode or independence group. Use temporal or domain holdouts where drift or transfer is central.
- Freeze the baseline, outcome definitions, resource budget, minimum meaningful effect, and stopping policy before evaluation. Report deviations explicitly.
- Match information access, execution opportunities, compute, model calls, and human effort where feasible. Report unavoidable differences rather than hiding them.
- Use paired comparisons on shared fixtures or randomized assignment of independent episodes. Estimate uncertainty at the independence-group level; do not treat repeated graph edges as independent samples.
- Record failures, abstentions, unknown outcomes, exclusions, latency, and cost. Report coverage alongside conditional accuracy.
- Keep exploratory findings distinct from confirmatory tests. Account for multiple comparisons when making confirmatory statistical claims.
- Treat a failed hard safety or authorization gate as a conformance failure regardless of aggregate utility.

A hypothesis is supported only within the tested scope. An inconclusive result is not a confirmation or a falsification. Negative results remain addressable research assets.

## 3. H-001 — Shared digital inference and transfer kernel

**Claims:** CL-001, CL-002. **Assets:** GRMI-002, SPEC-001, EX-001.

**Hypothesis:** A typed State–Operation–State kernel can represent both strict syllogistic inheritance and approximate transfer while preserving their distinct validity conditions and reducing duplicated implementation logic.

**Design:** Compare separate inference and transfer implementations with a shared kernel on matched fixtures: strict subsumption, instance membership, default rules with exceptions, partial similarity, and invalid scope inheritance. Include ambiguous family-tree edges and missing premises.

**Measures:** semantic conformance, false entailment rate, interface duplication, implementation effort, and runtime overhead. Require zero false strict entailments on the declared finite conformance suite.

**Falsifier:** The shared representation loses necessary semantic distinctions, introduces false entailments, or fails to reduce duplication under the agreed engineering metric. Shared syntax alone does not establish shared intelligence.

## 4. H-002 — Transfer SOS and Rule SOS require different evidence governance

**Claim:** CL-003. **Assets:** GRMI-003, SPEC-002, EX-002.

**Hypothesis:** Separating controlled transfer outcomes from observational rule evidence reduces invalid rule promotion compared with treating all SOS transitions as interchangeable votes.

**Design:** Construct matched datasets containing controlled trials, observational transitions, reverse transitions, unresolved outcomes, and duplicated episodes. Compare pooled voting with typed evidence, provenance, and separate exposure accounting. Evaluate on independently labeled rule scopes.

**Measures:** false promotion, missed valid candidates, evidence duplication, coverage, and governance overhead.

**Falsifier:** Typed governance provides no meaningful improvement in false promotion or produces unacceptable loss of valid candidates at matched resources. Controlled transfer itself may remain confounded; the hypothesis does not assume every transfer result is clean.

## 5. H-003 — Directional flow as a rule discovery operator

**Claims:** CL-004, CL-005. **Assets:** GRMI-005, SPEC-003, EX-003.

**Hypothesis:** Bidirectional maximum-flow features improve the retrieval or prioritization of useful rule candidates in suitable relational graphs when used alongside direct evidence and path integrity checks.

For a fixed perspective and snapshot, define F+ as maximum flow A to B and F- as maximum flow B to A. The proposed directional features are:

- D1 = (F+ - F-) / F+, defined only for F+ > 0.
- D2 = (F+ - F-) / (F+ + F-), defined only for positive total flow.

Neither feature is a calibrated probability. Reverse flow is not a counterexample to A implies B. D1 can be negative without a finite lower bound; D2 lies in [-1, 1].

**Baselines:** direct conditional frequency with exposure accounting; smoothed frequency; bounded path counts; simple graph reachability; combined scoring without flow.

**Design:** Vary graph density, shared evidence, cycles, confounding, missing exposures, and perspective mixtures. Include the counterexample of 100 positive outcomes, 900 negative outcomes, and zero reverse flow: D1 = 1 despite a resolved success fraction of 0.1. Use provenance-compatible paths and report ordinary flow's limitations with shared evidence capacities.

**Measures:** precision and recall at fixed candidate budget, ranking quality, discovery latency, downstream validation yield, and false promotion.

**Falsifier:** Flow adds no held-out discovery value at matched cost, or its apparent advantage disappears after controlling for direct frequency, graph density, or duplicated evidence. Retain flow as an optional plugin rather than a mandatory rule criterion.

## 6. H-004 — Multi-perspective rule refinement

**Claim:** CL-006. **Assets:** GRMI-006, SPEC-004, EX-004.

**Hypothesis:** Residual-driven discovery of hidden conditions improves held-out rule quality relative to a fixed-perspective scoring model, without unacceptable loss of scope or excessive complexity.

**Design:** Compare a fixed rule A -> B, random predicate expansion, conventional rule induction, and residual-guided refinement A AND C -> B. Hold out entire contexts and prohibit outcome-derived predictors from entering pre-action rules.

**Measures:** held-out precision, recall, coverage, calibration where applicable, predicate complexity, localization accuracy, and search cost. Report the quality–coverage frontier rather than rewarding a narrow rule solely for high precision.

**Falsifier:** Gains vanish on held-out contexts, arise from leakage or selective exclusion, or require disproportionate complexity. A refined rule may be rejected even when its training score increases.

## 7. H-005 — Competitive value of provisional utilization

**Claim:** CL-007. **Assets:** GRMI-004, EX-006, EXT-007.

**Hypothesis:** In reversible, bounded-loss environments with informative feedback and time-sensitive opportunities, governed early utilization can outperform mature-only utilization and ungoverned early utilization in cumulative net value.

**Policies:** mature-only; ungoverned early action in simulation; confidence-governed pilot; probe-first; active waiting. Give each policy comparable access to learning opportunities and account for waiting costs.

**Design:** Vary feedback delay, opportunity duration, initial uncertainty, repair cost, failure severity, and environmental drift. Use a fixed horizon and identical exogenous scenario sequences. Never run ungoverned policies in unsafe real environments.

**Measures:** realized net utility, time to useful action, cumulative loss, tail loss, budget violations, learning progress, and time to validated maturity. Count learning value separately unless realized future benefits are measured without double counting.

**Falsifier:** Governed pilots fail to improve net value over mature-only or violate hard constraints; or benefits disappear when feedback and governance costs are included. High-risk, irreversible settings may favor waiting or exit.

## 8. H-006 — Growing provisional transfer

**Claim:** CL-008. **Assets:** GRMI-007, SPEC-005, EX-002, EX-005.

**Hypothesis:** A provisional transfer contract with explicit target residuals enables more efficient adaptation than either exact-match-only reuse or unrestricted analogy.

**Design:** Transfer a source method M to target contexts using M + Delta. Compare exact reuse, training from scratch, unrestricted LLM proposals, and residual-guided adaptation. Vary source–target mismatch and feedback quality.

**Measures:** target success, negative transfer, adaptation trials, implementation cost, scope coverage, and independently validated residual resolution.

**Falsifier:** Residual-guided adaptation offers no cost-adjusted advantage or systematically hides negative transfer. Source success does not certify target applicability.

## 9. H-007 — Active Rule Maturation through Controlled Imitation and Transfer (ARM-CIT)

**Claim:** CL-009. **Assets:** GRMI-008, SPEC-005, EX-005, EXT-006.

**Hypothesis:** Selecting controlled imitation and transfer experiments to discriminate competing rule explanations accelerates rule maturation relative to random probing at equal experimental budget.

**Design:** Begin with observationally ambiguous rule candidates. Compare passive observation, random controlled probing, uncertainty sampling, and residual-driven experiment selection. Use positive replication, boundary tests, exception tests, and matched interventions. Compare passive observation on elapsed time as well as cost; do not pretend passive and active acquisition are identical.

**Measures:** trials to identify the correct boundary, information gain under a declared model, held-out rule quality, false promotion, cost, and external validity. Simulation and real-world evidence must remain separately labeled.

**Falsifier:** Targeted experiments do not outperform random or established active-learning baselines, or produce apparent maturation that fails independent validation. Experimentation may invalidate rather than mature a rule.

## 10. H-008 — Growing method learning through Brain Unit relay

**Claim:** CL-010. **Assets:** GRMI-009, SPEC-006, EX-008.

**Hypothesis:** Passing bounded provisional method proposals between the six DGML-IFL Brain Units improves time to validated methods compared with requiring complete upstream solutions.

**Design:** Compare mature-only handoff, unrestricted handoff, and confidence-contracted handoff across matched task sequences. Preserve the roles of repository, slicing, proposal, implementation, validation/archive, and falsification/iteration. Keep proposal and execution authorization distinct.

**Measures:** validated methods per resource unit, time to first valid method, rework, invalid handoffs, downstream burden, and reusable method yield.

**Falsifier:** Early handoffs merely transfer unresolved work downstream without reducing total cost or improving validated outcomes. Measure the entire loop, not proposal throughput alone.

## 11. H-009 — LLM-assisted structural evaluation

**Claim:** CL-011. **Assets:** GRMI-010, EXT-003.

**Hypothesis:** On-demand LLM co-evaluation identifies consequential missing perspectives and evaluation residuals beyond a fixed digital scoring tree.

**Design:** Compare SI-only, LLM-only, fixed hybrid scoring, and residual-driven LLM structural critique. Include ambiguous state identity, missing context, contradictory evidence, and plausible but incorrect model suggestions. Freeze model versions and prompts; record token and latency budgets.

**Measures:** independently confirmed residual discovery, false suggestions, held-out assessment quality, abstention coverage, and cost per useful correction.

**Falsifier:** LLM critique adds no validated value, increases false corrections, or its benefits are explained entirely by greater resource access. Model agreement is not independent validation.

## 12. H-010 — LLM-assisted in-situ delta governance

**Claim:** CL-012. **Assets:** SPEC-007, EX-007, EXT-004.

**Hypothesis:** Reviewing selected incoming deltas before structural admission reduces cumulative graph error exposure and repair cost relative to post-hoc review at comparable resources.

**Design:** Replay identical event streams through digital-only, post-hoc LLM review, in-situ LLM review, and hybrid asynchronous review. Include duplicates, conflicting observations, hidden contexts, stale snapshots, and incorrect LLM judgments. Use a separate reference adjudicator and preserve the raw observation ledger.

**Measures:** final graph error, time-integrated structural error exposure, downstream invalidations, false rejection of genuine counterevidence, pending queue age, and total cost. For event-indexed replay, define exposure as the sum of erroneous active structures after each event; use elapsed-time weighting for asynchronous systems.

**Falsifier:** In-situ review fails to reduce exposure or total cost, or suppresses valid evidence or introduces unacceptable latency. Identical final graph quality alone cannot establish equivalent operational performance.

## 13. H-011 — Active Partner Intelligence Maturation (APIM)

**Claim:** CL-013. **Assets:** EXT-001, GRMI-011.

**Hypothesis:** A partner intelligence unit that proactively creates residual-targeted learning opportunities improves recipient maturation compared with passive feedback or requested assistance alone.

**Design:** Compare passive feedback, requested assistance, random proactive assistance, and residual-driven APIM. Match total resource budgets and recipient initial state. Permit recipient rejection; use independent outcome assessment rather than partner self-approval.

**Measures:** recipient held-out performance, residual resolution, retained improvement after assistance withdrawal, cost, and partner workload.

**Falsifier:** Gains disappear after assistance withdrawal, depend on circular evaluation, or simply shift costs between partners without improving collective outcomes.

## 14. H-012 — Boolean-compositional Two-Ways CCC

**Claim:** CL-014. **Assets:** EXT-002, EX-004.

**Hypothesis:** Typed Boolean compositions of opposing CCCs improve representation and localization of interacting conditions compared with a single opposing CCC or fixed additive scoring, when the target domain has compositional constraints.

**Design:** Compare single opposition, additive scoring, conventional Boolean rule induction, and CDE-governed CCC expressions. Include AND/OR interactions, exceptions, unknown predicates, and unaligned perspectives. Require explicit alignment and preserve unknown values; do not equate opposition with logical complement.

**Measures:** conformance, false acceptance/rejection, held-out scope, expression complexity, residual localization, and evaluation cost.

**Falsifier:** Composition yields no meaningful advantage over simpler alternatives, or introduces invalid negation, scope mixing, or excessive complexity. Both-sided compositional CCC remains a further hypothesis, not an established requirement.

## 15. H-013 — Learning the methods of evaluation

**Claim:** CL-015. **Assets:** EXT-005, EXT-003.

**Hypothesis:** Explicitly learning and validating evaluation methods improves future assessment quality and resource efficiency compared with fixed evaluators or repeated unstructured LLM judgment.

**Design:** Compare fixed rubric, parameter-only adaptation, LLM-only judgment, and Evaluation Method SOS with structural evolution. Separate evaluator development data from method assessment and final adjudication. Include drift and missing measurements.

**Measures:** held-out evaluator accuracy, calibration when meaningful, selective risk versus coverage, cost, latency, and successful reuse across contexts.

**Falsifier:** Learned evaluators overfit, amplify shared biases, or fail to improve cost-adjusted assessment. An evaluator must not certify its own maturation using only its own judgments.

## 16. H-014 — Multi-plane evidence and validation intelligence

**Claim:** CL-016. **Assets:** EXT-006, SPEC-002, SPEC-008.

**Hypothesis:** Separating observational, transfer, validation, and evaluation-method organization planes while sharing canonical evidence identity improves discovery and validation governance over a flat evidence organization.

**Design:** Compare flat pooled storage, typed single-store indexing, and multi-plane organization with cross-plane residual relay. Match underlying observations and query budgets. Include shared episodes, conflicting interpretations, and incompatible acquisition protocols.

**Measures:** duplicate evidence admission, retrieval latency, validation yield, mapping errors, provenance completeness, and maintenance cost.

**Falsifier:** Multi-plane organization adds no advantage over typed indexing or incurs greater mapping errors and maintenance costs than its benefits justify. Multiple plane references never create independent votes.

## 17. H-015 — Structural intelligence compositional scaling and discovery

**Claims:** CL-017, CL-018. **Assets:** EXT-008.

**Hypothesis:** As a repository of compatible, addressable intelligence assets grows, residual-guided discovery can improve validated useful compositions per unit of search resource relative to random or unguided search, within identifiable regimes.

The ordered pair count N(N-1) is a combinatorial identity for distinct assets, not a scaling law for intelligence. Compatibility, redundancy, search cost, validation capacity, and resource saturation determine realizable growth.

**Design:** Vary repository size, compatibility density, asset quality, duplication, and search budget independently. Compare random search, typed retrieval, LLM proposal, and residual-guided multi-plane discovery. Evaluate both fixed and growing budgets; use independently specified utility tests and report novel compositions separately from renamed duplicates.

**Measures:** validated unique compositions, useful discoveries per cost, search recall, false novelty, validation backlog, and marginal utility of added assets.

**Falsifier:** Guided discovery fails to improve resource-normalized yield, or growth is explained by duplication or increased budgets. Saturation or decline is a legitimate result; no universal exponent is asserted.

## 18. MVP execution sequence

| MVP | Hypotheses | Minimum deliverable |
|---|---|---|
| A — Rule discovery | H-001–004 | Typed fixtures, flow and direct-evidence baselines, held-out refinement |
| B — Active maturation | H-006–007, H-011 | Matched controlled experiments and recipient outcome records |
| C — Delta governance | H-009–010 | Replayed streams, independent adjudication, cost/exposure logs |
| D — Competitive utilization | H-005, H-008 | Bounded simulation, policy comparison, full-loop accounting |
| E — Evaluation learning | H-012–014 | Typed evaluator and cross-plane fixtures, held-out assessment |
| F — Discovery scaling | H-015 | Repository-size and budget sweeps, validated composition registry |

Prioritize A, B, and C. Other experiments can remain explicit Relay opportunities. Start with deterministic fixtures for conformance, then controlled experiments, then external replication where appropriate. Do not treat fixture success as empirical confirmation.

## 19. Hypothesis execution record

```yaml
hypothesis_id: H-007
protocol_version: 0.1.0
status: PROPOSED
claim_refs: [CL-009]
primary_metric: trials_to_validated_boundary
comparison: residual_driven_vs_random_probe
minimum_meaningful_effect: null  # set before execution
budget:
  max_trials: null
  max_cost: null
  max_elapsed_time: null
independence_unit: experiment_episode
holdout_manifest: null
baseline_versions: []
randomization_seed_manifest: null
hard_gates: [authorization, bounded_loss, independent_validation]
results_ref: null
counterevidence_refs: []
residual_refs: []
conclusion: NOT_TESTED
```

Null fields are unresolved protocol decisions, not zero values. No confirmatory run should begin until required design fields are fixed. Archive data manifests, executable versions, raw outcomes, exclusions, uncertainty estimates, and deviations with each result. A conformance test record must identify what was actually executed.

## 20. Claim evolution and Relay

Use the following outcome vocabulary: NOT_TESTED, INCONCLUSIVE, SUPPORTED_IN_SCOPE, CONTRADICTED_IN_SCOPE, and SUPERSEDED. Record conformance failures separately from empirical hypothesis outcomes. Changes to scope, metrics, or thresholds after observing results create a new protocol version; retain the original result.

Relay unresolved questions to the relevant research assets: IBMT for controlled transfer, DGML-IFL and MET for method learning, SIF for scoring and CCC composition, CDE for structural evolution, AQSI for question generation, MES-SI for multi-plane discovery, SP-READTI for active waiting, UIERU for partner maturation, and ISGFTR for compositional discovery. These are proposed research connections, not claims of completed integration.

Companion documents: [OPEN-QUESTIONS.md](OPEN-QUESTIONS.md), [BASELINES-AND-RELATED-WORK.md](BASELINES-AND-RELATED-WORK.md), [STRUCTURAL-CLAIMS-REGISTRY.md](STRUCTURAL-CLAIMS-REGISTRY.md), [VALIDATION-ROADMAP.md](VALIDATION-ROADMAP.md), and [OPEN-RESIDUALS-AND-RELAY.md](OPEN-RESIDUALS-AND-RELAY.md). Companion links are planned repository paths and require release-time verification.

> Do not merely demonstrate that growing intelligence can work. Discover where it works, where it fails, what it costs, and what evidence would change our judgment.

**From using mature intelligence to cultivating growing intelligence — through testable hypotheses and independent validation.**
