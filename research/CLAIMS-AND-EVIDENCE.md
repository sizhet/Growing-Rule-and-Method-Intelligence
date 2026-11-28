# GRMI — Claims and Evidence

**Growing Rule and Method Intelligence (GRMI)**  
*Digital Inference, Provisional Transfer, and Confidence-Governed Evolution*

- Authors: Sizhe Tan & GPT-Obot
- Version: v0.1.0
- License: Apache-2.0
- Status: Research claims and evidence registry; not an empirical validation report

## 1. Purpose

GRMI investigates whether intelligence can become useful before it becomes mature, and whether governed utilization can itself contribute to maturation. This document records the claims, their current support, their boundaries, and the evidence required to advance them. It is a companion to the structural claims registry, testable hypotheses, validation roadmap, and open residuals.

A coherent architecture is not evidence of effectiveness. A specification is not an implementation. A constructed example is not a representative sample. A successful pilot is not proof of general applicability. These distinctions are fundamental to confidence-governed evolution.

## 2. Evidence taxonomy

| Code | Evidence class | What it establishes |
|---|---|---|
| D | Deductive or mathematical derivation | A conclusion under explicitly stated premises |
| C | Constructed example or counterexample | Possibility, mechanism illustration, or failure of a universal claim |
| S | Specification or architecture | An explicit, inspectable proposed contract |
| T | Executed conformance test | Behavior of a particular implementation on recorded fixtures |
| X | Controlled experiment | Performance under a specified experimental design |
| O | Observational evidence | Recorded associations within a specified population and context |
| R | Independent replication | Reproduction under a separately governed evaluation |
| H | Hypothesis or design rationale | A research proposition awaiting appropriate evidence |

These codes are not an ordinal confidence scale. A deductive proof and an observational study answer different questions. A constructed counterexample can decisively refute a universal assertion without establishing the frequency of the failure.

This release registry conservatively treats the examples as constructed assets unless an execution log, implementation version, fixture digest, and outcome record are attached. No empirical performance or independent replication is asserted here. Reference calculations are distinguished from full runtime validation.

## 3. Central claims ledger

| ID | Claim | Present support | Status / boundary | Next evidence |
|---|---|---|---|---|
| CL-001 | Transfer and syllogistic inference can share a typed State–Operation–State representation. | S, C | Candidate representational kernel; not semantic equivalence | Typed conformance and cross-domain tests |
| CL-002 | Strict inheritance is valid under subsumption and applicable premises. | D | Conditional deductive result | Exception and scope fixtures |
| CL-003 | Observational Rule SOS and tested Transfer SOS require distinct evidence semantics. | S, C | Architectural distinction; transfer tests can also be confounded | Comparative provenance audit |
| CL-004 | Bidirectional flow asymmetry can identify directional candidates. | D, C, H | Metric defined; discovery utility unverified | Benchmark against simpler discovery methods |
| CL-005 | Flow asymmetry alone cannot establish conditional success or causality. | D, C | Counterexample-supported limitation | Exposure and path-integrity fixtures |
| CL-006 | Multi-perspective scoring can localize rule residuals. | S, C, H | Candidate mechanism; refinement can overfit | Held-out scope and error comparison |
| CL-007 | Governed provisional utilization may outperform mature-only utilization. | D, C, H | Conditional utility model; not universal advantage | Matched sequential policy experiment |
| CL-008 | Provisional transfer can learn a target-specific method delta. | S, C, H | Proposed lifecycle | Controlled transfer and held-out tests |
| CL-009 | Controlled imitation and transfer can actively mature selected rules. | S, C, H | Central empirical hypothesis | Passive/random/targeted comparison |
| CL-010 | Provisional method proposals can improve multi-unit learning efficiency. | S, H | Governance architecture | Six-Brain-Unit MVP comparison |
| CL-011 | LLM co-evaluation can discover omitted evaluation dimensions. | S, C, H | Candidate semantic assistance | Blinded real-model evaluation |
| CL-012 | In-situ delta review can reduce structural error exposure. | S, C, H | Conditional cost-quality proposition | Streaming graph benchmark |
| CL-013 | Intelligence units can actively create learning opportunities for partners. | S, H | APIM contract; effectiveness unverified | Partner maturation ablation |
| CL-014 | Opposing CCC can be represented as a Boolean composition of typed CCC predicates. | D, S, C | Formal extension under declared semantics | Alignment and expression evolution tests |
| CL-015 | Evaluation methods can themselves be learned, transferred, and governed. | S, C, H | Meta-method learning hypothesis | Held-out evaluator transfer |
| CL-016 | Multiple evidence planes can share canonical evidence without duplicate votes. | S, D, C | Identity-level deduplication; not statistical independence | Cross-plane provenance tests |
| CL-017 | Compositional candidate space grows combinatorially with asset count. | D | Counting result under distinct ordered asset assumptions | Verify candidate grammar |
| CL-018 | Existing intelligence may improve discovery of useful new intelligence. | H, S, C | Compositional scaling hypothesis, not a scaling law | Fixed-budget discovery benchmark |

## 4. Shared digital kernel: CL-001–003

A candidate representation is `(source_state, operation, target_state, evidence, confidence, residual, validation)`. Strict inference, empirical transition, and approximate transfer can share the envelope without sharing truth conditions.

For a universally applicable rule A implies B, and a verified membership x in A, B(x) follows. A similarity edge, contextual association, or part-of relation does not establish membership. An empirical rule with exceptions must not be silently promoted into a universal implication.

Transfer SOS records tested operations and their outcomes under declared conditions. Rule SOS may aggregate observations whose generating mechanisms are unresolved. Even controlled transfer can suffer from measurement error, selection bias, simulator mismatch, and hidden interference. The distinction concerns evidence acquisition and interpretation, not an unconditional ranking of reliability.

Assets: [GRMI-002](../papers/GRMI-002-A-Shared-Digital-Kernel-for-Transfer-and-Syllogistic-Inference.md), [GRMI-003](../papers/GRMI-003-Transfer-SOS-versus-Rule-SOS.md), [SPEC-001](../specs/SPEC-001-Digital-Inference-and-Transfer-Kernel.md), [EX-001](../examples/EX-001-Digital-Syllogism-and-Family-Tree-Inheritance.md), [EX-002](../examples/EX-002-Transfer-SOS-versus-Rule-SOS.md).

## 5. Directional flow and vote discovery: CL-004–005

Let F+ and F- denote separately computed maximum flows from A to B and B to A on the same versioned, typed graph snapshot. Define D1 = (F+ - F-)/F+ for F+ > 0, and D2 = (F+ - F-)/(F+ + F-) for positive total flow. Undefined denominators remain undefined. D1 can be negative without a finite lower bound; D2 lies in [-1, 1]. Neither is a calibrated probability.

Constructed counterexample: 100 observed A-to-B transitions, zero reverse transitions, and 900 eligible A exposures without B. With direct unit-count capacities, D1 = D2 = 1, while the observed conditional success frequency is 100/1000 = 0.1. Reverse transitions are not counterexamples to A implies B. Missing outcomes are not failures unless the measurement contract defines them as such.

Ordinary maximum flow does not guarantee independent evidence or provenance-compatible trajectories. Multiple paths can reuse observations or combine incompatible subjects and episodes. Residual-network reverse arcs are computational artifacts, not observed reverse transitions.

Discovery value must be tested against direct counts, conditional frequency with exposure denominators, smoothed estimates, and provenance-constrained path statistics. A useful outcome could be better candidate recall or localization at fixed review cost, even if flow adds no predictive accuracy.

Assets: [GRMI-005](../papers/GRMI-005-Directional-Flow-and-Vote-Based-Rule-Discovery.md), [SPEC-003](../specs/SPEC-003-Directional-Flow-and-Vote-Scoring.md), [EX-003](../examples/EX-003-Bidirectional-Max-Flow-Rule-Discovery.md).

## 6. Confidence and provisional intelligence: CL-006–008

A confidence contract separates epistemic support, transfer confidence, utilization readiness, and maturity status. Hard safety and authorization gates cannot be overridden by an aggregate score. Unknown evidence remains explicit. Scoring Tree branches should retain provenance, scope, counterevidence, coverage, and residuals.

A constructed refinement can increase observed success from 60% to 90% by restricting a rule to a subgroup covering 60% of eligible cases. This does not demonstrate general improvement: the refined rule trades coverage for conditional performance, and the same data may have been used to discover the subgroup. Held-out evaluation must report both coverage and error.

For calibrated success probability p, success gain g, failure loss l, cost c, and incremental learning value v, a simplified pilot value is J = pg - (1-p)l - c + v. Positive J relative to zero does not establish superiority to waiting, probing, or another action. Learning value must not double-count future gains. Worst-case loss, authorization, reversibility, and resource limits are separate gates.

A provisional transfer M_target = M_source + DeltaM is a method proposal, not a validated equivalence. A failed transfer can provide useful localized evidence without becoming a successful method.

Assets: GRMI-004, GRMI-006, GRMI-007; SPEC-004; EX-004, EX-006; EXT-007.

## 7. Active rule maturation: CL-009

ARM-CIT proposes converting selected difficult observational discovery problems into more controlled validation problems. Transfer intelligence can select positive, negative, boundary, and delta-repair experiments that discriminate among competing rule explanations.

The primary comparison is residual-driven controlled probing versus random probing under matched trial and resource budgets. Passive observation is a further baseline, with elapsed time and observation availability reported separately. Outcomes include localization accuracy, held-out rule quality, scope coverage, cost, and false promotion rate.

A deterministic simulator can validate its declared constraint checker but cannot independently establish real-world causal effects. Experiments must distinguish known constraint verification from discovery of previously unknown relationships. Rejection, splitting, and retirement are legitimate maturation outcomes.

Assets: [GRMI-008](../papers/GRMI-008-Active-Rule-Maturation-through-Controlled-Imitation-and-Transfer.md), SPEC-005, EX-005, EXT-001, EXT-006.

## 8. Growing method learning and partner maturation: CL-010, CL-013

The six Brain Units of DGML-IFL divide repository, problem slicing, proposal, implementation, validation and archiving, and falsification and iteration responsibilities. A proposal need not complete downstream validation, but must disclose its residuals, assumptions, scope, and permitted use.

APIM extends ordinary calling and feedback by explicitly creating a learning opportunity for another intelligence unit. Its contribution must be assessed by the recipient's independently measured maturation, not the number of suggestions or messages exchanged.

Compare mature-only proposals, governed provisional proposals, and ungoverned proposals. For APIM compare passive feedback, requested assistance, random proactive assistance, and residual-driven assistance. Match budgets and report coordination overhead, rejected assistance, and adverse outcomes.

Assets: GRMI-009, GRMI-011, SPEC-006, SPEC-008, EX-006, EX-008, EXT-001.

## 9. LLM-assisted structural evaluation: CL-011–012, CL-015

LLM assistance is proposed at four levels: node judgment, score critique, missing-perspective discovery, and evaluation-structure evolution. It can also review incoming deltas before they become committed graph structure.

Raw observations, interpretations, and structural projections remain separate. An LLM may propose a new interpretation, but its disagreement with an observation cannot erase that observation. Model judgments are not additional independent empirical votes. Untrusted observation content must not acquire authority to change evaluation instructions or commit graph mutations.

Evaluation Residuals should record disagreement, rubric version, evidence references, uncertainty, and proposed tests. Evaluation Method SOS records the scene, method, independently assessed outcome, cost, and scope. A learned evaluator must be tested on cases not used to design it; agreement with its own previous outputs is insufficient.

Compare deterministic SI, post-hoc LLM review, and on-demand in-situ LLM review using matched model-call budgets where feasible. Record model and prompt versions, false admissions, false rejections, unresolved cases, cumulative error exposure, repair cost, and latency. Include adversarial or misleading inputs and model outages. The proposed benefits may fail if review costs or erroneous critiques dominate.

Assets: GRMI-010, SPEC-007, EX-007, EXT-003, EXT-004, EXT-005.

## 10. Boolean-compositional Two-Ways CCC: CL-014

The opposing side of a Two-Ways CCC may be expressed as Phi(CCC1, ..., CCCn), for example `(CCC1 AND CCC2) OR CCC3`. Opposition is not necessarily logical negation. Both sides becoming compositional is a further architectural hypothesis.

Boolean operators apply to aligned predicates under declared semantics, not arbitrary confidence scores. A candidate three-valued MVP uses True, False, and Unresolved; NOT(Unresolved) remains Unresolved. Weak evidence, missing data, and counterevidence must not be conflated. Cross-granularity and cross-perspective joins require explicit alignment contracts.

CDE can propose expression topology changes. Validate semantic correctness, coverage, complexity, and held-out performance before promotion. Hard constraints remain non-bypassable.

Asset: [EXT-002](../extensions/EXT-002-Boolean-Compositional-Two-Ways-CCC.md).

## 11. Multi-plane evidence: CL-016

Native observation, observational Rule SOS, Transfer SOS, Validation SOS, and Evaluation Method SOS are candidate organizational planes. A single canonical observation can be indexed in several planes without becoming several independent votes.

For example, 50 observational records and four new experiment records indexed in both transfer and validation planes yield 58 index memberships but 54 unique records, assuming the original 50 and new four are disjoint. Unique record count does not establish statistical independence, eligibility, or a common estimand. Cross-plane confidence vectors retain their scope and provenance rather than being blindly pooled.

Asset: [EXT-006](../extensions/EXT-006-Multi-Plane-Evidence-and-Validation-Intelligence.md).

## 12. Compositional scaling and discovery: CL-017–018

For N distinct assets, ordered pairs without repetition number N(N-1), and ordered triples number N(N-1)(N-2). These are candidate counts under a specified grammar, not measures of intelligence. Compatibility, redundancy, discovery efficiency, implementation cost, and validation constrain useful compositions.

The Structural Intelligence Compositional Scaling Hypothesis predicts that a growing, addressable intelligence repository may improve discovery of useful intelligence under appropriate localization and governance. Test this with fixed search and validation budgets, varying repository size, and compare random, similarity-based, residual-driven, and multi-plane discovery. Report validated novel discoveries per unit cost, not proposal volume alone. Saturation, declining precision, or increasing coordination cost may falsify particular formulations.

Asset: [EXT-008](../extensions/EXT-008-Structural-Intelligence-Compositional-Scaling-and-Discovery.md).

## 13. Evidence record contract

```yaml
evidence_id: EV-GRMI-EXAMPLE-001
claim_refs: [CL-009]
evidence_class: C
status: illustrative_only
source_ref: examples/EX-005-Controlled-Transfer-for-Active-Rule-Maturation.md
artifact_version: v0.1.0
artifact_digest: null
protocol_ref: null
execution_log_ref: null
observation_ids: []
independence_groups: []
scope: constructed_simulation_scenario
supports: feasibility_of_experiment_design
does_not_support: real_world_effectiveness
counterevidence_refs: []
residual_refs: [R-ACTIVE-EXTERNAL-VALIDITY]
review_status: pending_independent_review
```

This is a schema illustration, not a completed experiment record. Executed evidence should additionally record environment, seeds where applicable, inputs, outputs, evaluator identity, exclusions, uncertainty, and deviations from protocol. Corrections supersede interpretations while preserving traceability subject to lawful retention and privacy requirements.

## 14. Promotion and invalidation

1. Register the claim with scope, assumptions, and a falsifier.
2. Attach evidence with explicit support and non-support boundaries.
3. Check provenance, independence, leakage, and evaluator suitability.
4. Evaluate against preregistered acceptance criteria and relevant baselines.
5. Promote only the supported claim version and scope, or refine, suspend, split, or retire it.
6. Invalidate dependent assessments when evidence, definitions, or evaluation methods change.

CDE governs these transitions. A successful conformance test cannot automatically promote an empirical claim. Cyclic learning is permitted; circular justification is not.

## 15. Priority validation portfolio

| MVP | Primary claims | Minimum comparison | Key failure signal |
|---|---|---|---|
| A: Rule discovery | CL-004–006 | Flow vs direct and path baselines | No incremental discovery value or excess false candidates |
| B: Active maturation | CL-008–009, CL-013 | Passive vs random vs residual-driven | No localization or held-out gain at matched cost |
| C: Delta governance | CL-011–012 | SI-only vs post-hoc vs in-situ | False rejection, cost, or latency offsets error reduction |
| D: Provisional utilization | CL-007, CL-010 | Mature-only vs governed vs ungoverned | Risk violations or lower cumulative utility |
| E: Meta-evaluation | CL-015 | Fixed vs learned evaluator | Leakage or poor held-out transfer |
| F: Discovery scaling | CL-018 | Random vs guided discovery | Validated discovery yield declines with repository growth |

Start with A–C and small deterministic conformance fixtures. D–F can be relayed or staged as resources permit. Numerical acceptance thresholds must be chosen before evaluation, with domain-specific risk constraints and uncertainty reporting.

## 16. Open residuals and research integrity

The principal residuals are causal identification, confidence calibration, evidence dependence, scope drift, LLM evaluation reliability, evaluator independence, simulator external validity, opportunity cost estimation, and combinatorial search efficiency. Related-work comparison remains necessary before claiming novelty or priority relative to rule learning, active learning, experimental design, selective prediction, machine teaching, graph mining, and LLM evaluation research.

The repository's conceptual coherence and constructed examples motivate implementation; they do not establish an advantage over existing systems. Negative results, failed transfers, and rejected hypotheses should remain addressable research assets.

## 17. Companion documents

- [Testable Hypotheses](TESTABLE-HYPOTHESES.md)
- [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md)
- [Validation Roadmap](VALIDATION-ROADMAP.md)
- [Open Questions](OPEN-QUESTIONS.md)
- [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md)
- [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md)

Companion paths follow the planned GRMI repository structure and should be checked before release.

## 18. Closing principle

> Preserve the claim, preserve the evidence, preserve the residual, and preserve the possibility of being wrong. Let independent validation govern the maturation of intelligence.

From using mature intelligence to cultivating growing intelligence — with explicit evidence boundaries.
