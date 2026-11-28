# GRMI — Open Questions

**Growing Rule and Method Intelligence**  
*Digital Inference, Provisional Transfer, and Confidence-Governed Evolution*

- Research program: GRMI (repository sequence 101)
- Version: v0.1.0
- Authors: Sizhe Tan & GPT-Obot
- License: Apache-2.0
- Status: Open research agenda; not a report of completed experiments

## 1. Purpose and reading guide

GRMI investigates how intelligence can become useful before it becomes mature, and how appropriately governed utilization can contribute to maturation. This document preserves the unresolved questions behind that proposition. It is not a list of defects that must all be repaired before publication. It is an addressable research frontier for subsequent Relay Pieces, experiments, and collective learning.

Read alongside [Claims and Evidence](CLAIMS-AND-EVIDENCE.md) and [Testable Hypotheses](TESTABLE-HYPOTHESES.md). Claims identify propositions and their evidence boundaries; hypotheses specify testable comparisons; open questions identify uncertainties that may require new representations, methods, or experimental capabilities before a decisive test is possible.

Priorities below are proposed research allocations, not confidence rankings: **P1** means an early MVP dependency; **P2** means a follow-on research opportunity; **P3** means a longer-horizon or cross-program relay. All questions remain open unless a separately registered result resolves them within an explicit scope.

## 2. Digital inference and transfer foundations

### OQ-001 — How much of inference and transfer can genuinely share a kernel? (P1)

A State–Operation–State representation can describe both rule application and method transfer. But shared representation does not establish shared semantics. Strict inference requires valid premises and entailment; empirical transfer requires evidence about performance in the target environment.

**Research path:** implement a small typed kernel supporting instance membership, subsumption, approximate similarity, and tested operation outcomes. Compare shared versus separate implementations for semantic errors, duplicated code, and traceability. Preserve distinct validation obligations even if storage and retrieval are shared.

**Resolution target:** an explicit account of which operations are reusable and which require separate proof or validation engines. See GRMI-002, SPEC-001, EX-001; CL-001–002, H-001.

### OQ-002 — When does family-tree inheritance cease to be valid? (P1)

A family tree may encode taxonomic membership, structural resemblance, contextual association, or part–whole relations. These are not interchangeable. How should the engine discover exceptions, evolving definitions, and perspective-dependent membership without converting approximate inheritance into deduction?

**Research path:** use typed relations and exception fixtures; test changes in definition version and context. Require the rule's applicability predicate to be evaluated independently of similarity. Record unknown membership rather than forcing a binary answer.

**Resolution target:** a conformance contract for strict inheritance and provisional transfer, including exception isolation and invalidation. Relay to CEVI and IBMT.

## 3. Rule SOS: the research deep-water region

### OQ-003 — What evidence makes a Rule SOS mature? (P1)

Transfer SOS can often accumulate directly checked operation outcomes. Rule SOS frequently accumulates observations whose meaning remains uncertain because of selection, hidden conditions, dependence, changing definitions, or causal ambiguity. Transfer experiments can also suffer from these problems; the distinction is a difference in evidence acquisition and validation obligations, not an absolute division.

**Research path:** compare observational and controlled records for the same candidate rule, retaining exposure denominators, missing outcomes, context, and provenance. Study whether maturation can be represented as a vector of evidence adequacy, boundary coverage, stability, and validation rather than a single threshold.

**Resolution target:** a rule-type-specific maturation contract. See GRMI-003, SPEC-002, EX-002; CL-003, H-002.

### OQ-004 — When does directional max flow add discovery value? (P1)

Let F+ and F− denote independently computed maximum flows from A to B and B to A on a common graph snapshot. The candidate directional statistic (F+ − F−)/F+ is undefined when F+ is zero and may be negative without a finite lower bound. It is not a probability of implication. Reverse transitions are not observations of A and not-B.

**Research path:** compare direct conditional frequency, smoothed frequency, path count, directional flow, and combinations on matched candidate discovery tasks. Include sparse graphs, cycles, repeated episodes, confounding, and graph aggregation artifacts. Evaluate precision and recall at a fixed review budget, not only ranking scores.

**Resolution target:** identify graph regimes where flow contributes incremental discovery or localization value, and regimes where it should be disabled. See GRMI-005, SPEC-003, EX-003; CL-004–005, H-003.

### OQ-005 — How can Calling Paths preserve evidence identity? (P1)

Ordinary max flow constrains edge capacity but does not automatically constrain shared observation identities across edges. A graph can connect events from incompatible subjects, times, or contexts. Structural reachability is not a witnessed trajectory, and a witnessed trajectory is not necessarily a causal or deductive chain.

**Research path:** compare provenance-filtered paths, episode-level constraints, and shared-evidence capacity models. Measure false path discovery and computational cost. Investigate whether exact constraints are necessary or whether inexpensive conservative bounds suffice for candidate retrieval.

**Resolution target:** an auditable path-validity interface with explicit approximation residuals. Relay to SOS, Calling Graph and CDE research.

### OQ-006 — How should hidden perspectives and rule boundaries be discovered? (P1)

A rule A → B may become A AND C → B after localization, but additional predicates can improve apparent confidence merely by reducing coverage or overfitting. Which dimensions deserve investigation, and when should refinement stop?

**Research path:** compare fixed predicates, difference-tree localization, LLM-generated hypotheses, and controlled experiments. Use held-out groups and time windows. Measure boundary errors, coverage, complexity, and discovery cost jointly. Treat post-outcome variables as potential leakage rather than valid pre-action predictors.

**Resolution target:** a perspective discovery and refinement policy that preserves counterexamples and generalization. See GRMI-006, EX-004; CL-006, H-004.

### OQ-007 — Can causal, temporal, associative, and deductive edges coexist safely? (P2)

A single graph may contain several kinds of relations. Which cross-type compositions are meaningful? When must a proposed path be rejected or labeled as a hypothesis? Can edge semantics evolve without silently changing the meaning of historical scores?

**Research path:** define typed path grammars, semantic versioning, and dependency invalidation. Compare separate graphs with typed shared graphs under the same retrieval tasks.

**Resolution target:** a minimal semantic composition algebra with explicit forbidden transitions and unresolved cases.

## 4. Confidence, utilization, and competitive intelligence

### OQ-008 — How should confidence be represented and calibrated? (P1)

Epistemic confidence, transfer confidence, utilization readiness, and maturity status answer different questions. Directional flow and LLM judgment scores are not automatically calibrated probabilities.

**Research path:** compare vector-valued contracts with scalar scoring on decisions involving conflicting evidence. Where probabilistic forecasts are appropriate, assess calibration, discrimination, and abstention on independent data. Keep non-probabilistic scores explicitly typed.

**Resolution target:** a confidence contract that prevents unauthorized conversion of evidence scores into decision probabilities. See SPEC-004, GRMI-006; CL-006–007.

### OQ-009 — When does early utilization outperform waiting? (P1)

A provisional method can produce immediate utility and learning value, but early action can also create irreversible losses or misleading feedback. Maturity thresholds alone cannot resolve this trade-off.

**Research path:** compare mature-only, governed pilot, ungoverned early use, and active probing under matched opportunity streams and budgets. Vary delay cost, failure severity, reversibility, and distribution shift. Report cumulative utility and constraint violations separately.

**Resolution target:** conditions under which early utilization is beneficial, neutral, or harmful. Hard safety and authorization gates must not be overridden by expected utility. See GRMI-004, EX-006, EXT-007; CL-007, H-005.

### OQ-010 — How can learning value be estimated without circular justification? (P2)

An action may be valuable because it produces information. However, a system could rationalize poor actions by assigning them speculative learning benefits.

**Research path:** register expected information or localization value before action, then compare with observed changes in independent evaluation performance. Distinguish learning value from operational gain and avoid counting the same future benefit twice.

**Resolution target:** a bounded, auditable learning-value estimator and a stopping policy for unproductive exploration.

## 5. Active rule maturation and provisional transfer

### OQ-011 — Which Rule Discovery problems can become Validation problems? (P1)

ARM-CIT proposes using controlled imitation and transfer to create more informative evidence for a growing Rule SOS. Not every observational ambiguity is experimentally accessible; simulations may reproduce their own assumptions rather than the target world.

**Research path:** classify residuals as experimentally manipulable, observable but not manipulable, inaccessible, or ethically prohibited. Compare passive observation, random probing, uncertainty-based active learning, and residual-driven transfer under matched budgets.

**Resolution target:** a map from residual types to admissible experiment designs, with explicit external-validity limits. See GRMI-008, SPEC-005, EX-005; CL-009, H-007.

### OQ-012 — How should the next controlled transfer be selected? (P1)

Positive replication, boundary probing, exception probing, and delta repair may offer different information values. Which target state and operation best discriminate competing explanations at acceptable cost?

**Research path:** use a small candidate experiment set with competing rule hypotheses. Compare information gain, residual localization, random selection, and cost-aware selection. Evaluate held-out rule quality rather than merely the number of successful transfers.

**Resolution target:** an On-Demand Experiment Servo with uncertainty, cost, authorization, and stopping conditions. Relay to AQSI and IBMT.

### OQ-013 — When is a failed transfer useful knowledge? (P2)

Failure may reveal a missing prerequisite, an implementation defect, a measurement problem, or a genuine method boundary. Without localization, recording failure alone may not support reuse.

**Research path:** introduce known faults and hidden conditions in a controlled sandbox; compare failure classification and delta-repair strategies. Preserve unresolved attribution when several explanations remain compatible.

**Resolution target:** a failure-to-residual-to-method-evolution contract. See GRMI-007, EX-005; CL-008, H-006.

## 6. Growing method learning and partner maturation

### OQ-014 — How incomplete may a provisional method proposal be? (P1)

A Method Proposal Brain Unit need not perform all downstream implementation and validation work. Yet incomplete proposals may transfer excessive ambiguity or risk to partner units.

**Research path:** vary proposal completeness, confidence contracts, residual descriptions, and validation budgets across the six DGML-IFL Brain Units. Measure handoff failures, repair cost, time to useful method, and independent quality.

**Resolution target:** minimum viable proposal interfaces differentiated by risk and downstream capability. See GRMI-009, SPEC-006, EX-008; CL-010, H-008.

### OQ-015 — Can intelligence learn how to help partner intelligence mature? (P2)

APIM extends ordinary calling and feedback by explicitly targeting a partner's learning objective. Its benefit may depend on whether the assisting unit has a genuine comparative advantage and whether the recipient can absorb the proposed evidence.

**Research path:** compare passive feedback, requested assistance, random proactive assistance, and residual-driven assistance. Measure recipient improvement on independent tasks and total system cost, including the assistant's workload.

**Resolution target:** a partner-maturation policy that supports recipient rejection, avoids circular evidence, and does not assume anthropomorphic intent. See EXT-001; CL-013, H-011.

## 7. LLM-assisted evaluation and in-situ governance

### OQ-016 — When is an LLM a useful structural co-evaluator? (P1)

LLMs may reveal missing perspectives and semantic inconsistencies, but may also introduce plausible unsupported explanations, correlated errors, or inconsistent judgments.

**Research path:** compare digital-only evaluation, LLM-only judgment, fixed hybrid rubrics, and residual-driven co-evaluation. Use blinded independent labels, model/version records, repeated judgments, and cost accounting. Measure false acceptance, false rejection, abstention, and useful perspective discovery.

**Resolution target:** a scene-specific evaluation policy that separates model judgment from evidence and independent validation. See EXT-003; CL-011, H-009.

### OQ-017 — Is in-situ delta governance better than post-hoc review? (P1)

Early review may reduce structural error exposure, but can increase ingestion latency or reject useful anomalies. The raw observation ledger must remain independent of semantic admission decisions, subject to lawful retention and correction requirements.

**Research path:** replay identical event streams through digital-only, post-hoc, in-situ, and asynchronous hybrid policies. Compare cumulative error exposure, repair cost, latency, false rejection, and evidence preservation. Include contradictory but valid observations and stale graph versions.

**Resolution target:** identify when early intervention pays for itself and when deferred review is preferable. See GRMI-010, SPEC-007, EX-007, EXT-004; CL-012, H-010.

### OQ-018 — How can evaluation methods themselves mature? (P2)

An LLM-generated rubric or predicate may become a reusable digital plugin, but agreement with the originating LLM does not validate it. Evaluator evolution can overfit to its own historical decisions.

**Research path:** extract candidate rubrics, test against independently labeled held-out cases, and compare fixed, evolving, and hybrid evaluators. Track version drift, scope, abstention, and maintenance cost.

**Resolution target:** an Evaluation Method SOS with independent validation and bounded meta-evaluation depth. See EXT-005; CL-015, H-013.

## 8. Compositional CCC and multi-plane evidence

### OQ-019 — What is the appropriate logic for compositional Two-Ways CCC? (P2)

The opposing CCC may be a Boolean expression of several CCCs rather than one primitive. Opposition is not necessarily logical negation. Weak evidence, unknown predicates, and unaligned perspectives require explicit semantics.

**Research path:** compare paired CCC, Boolean-compositional CCC, and typed three-valued alternatives. Evaluate unknown propagation, alignment, dependency, and expression complexity. Preserve hard constraints outside soft aggregation.

**Resolution target:** a typed expression grammar and CDE evolution contract; determine when classical Boolean logic is sufficient and when richer semantics are needed. See EXT-002; CL-014, H-012.

### OQ-020 — How can evidence relay across planes without duplicate votes? (P1)

The same experiment may be indexed by Transfer SOS and Validation SOS. Multiple representations can increase discoverability without increasing independent evidence. Even distinct observation IDs may belong to the same dependence group.

**Research path:** compare canonical identity and provenance-aware mapping against naive pooling and isolated planes. Test duplicates, conflicting interpretations, correction propagation, and dependence groups.

**Resolution target:** a cross-plane evidence contract preserving identity, acquisition regime, scope, and independence. See EXT-006; CL-016, H-014.

### OQ-021 — When should a new organizational plane be created? (P3)

A new plane may expose useful relations but also add synchronization, indexing, and governance costs. A different view is not automatically a distinct computational plane.

**Research path:** compare native indexing, additional perspective indices, and independently organized planes for residual retrieval and experiment selection. Measure maintenance and mapping costs as well as discovery quality.

**Resolution target:** a plane creation, merging, and retirement policy. Relay to MES-SI and Multi-Plane Organizational Intelligence.

## 9. Compositional scaling and intelligence discovery

### OQ-022 — Does a larger intelligence repository improve useful discovery? (P3)

N distinct assets admit N(N−1) ordered pairs without repetition. This counts candidates, not valid compositions or intelligence. Compatibility, novelty, search budget, and validation determine useful discovery.

**Research path:** vary repository size, compatibility density, and retrieval budget independently. Compare random search, typed retrieval, residual-driven search, and LLM-assisted composition. Count independently validated novel capabilities per unit cost.

**Resolution target:** empirical discovery curves and failure regimes, not an assumed scaling law. See EXT-008; CL-017–018, H-015.

### OQ-023 — Can discovery operators themselves be learned? (P3)

Extension, composition, transfer, critique, reorganization, maturation, and governance are candidate discovery operators. Their relative effectiveness may vary by problem and repository maturity.

**Research path:** record discovery scenes, selected operators, proposals, validation outcomes, and costs. Compare learned operator selection with fixed and random policies on held-out tasks.

**Resolution target:** a Discovery Method SOS and a bounded discovery-learning loop. Relay to DGML-IFL, MET, AQSI, and ISGFTR.

### OQ-024 — How should discovery outpacing implementation be governed? (P2)

A small research team cannot implement every promising combination. Prematurely suppressing discovery loses opportunities; implementing everything creates structural debt.

**Research path:** compare lightweight residual registration, extension drafting, and immediate MVP implementation under a fixed research budget. Track retrieval of deferred ideas, duplication, validation throughput, and abandoned work.

**Resolution target:** a practical portfolio policy for addressable residuals, Relay Pieces, and implementation commitments.

## 10. Priority map and dependencies

| Program | Questions | Initial deliverable |
|---|---|---|
| MVP A — Rule discovery | OQ-001–006, 008 | Typed graph, flow baselines, boundary fixtures |
| MVP B — Active maturation | OQ-011–015, 020 | Controlled transfer sandbox and evidence relay |
| MVP C — Delta governance | OQ-016–017 | Replay harness with independent labels |
| MVP D — Competitive utilization | OQ-009–010, 014 | Sequential bounded-risk policy comparison |
| MVP E — Evaluation and composition | OQ-018–021 | Evaluator registry and typed expression fixtures |
| MVP F — Discovery scaling | OQ-022–024 | Budget-matched discovery benchmark |

OQ-007 is a cross-cutting semantic dependency. Begin with a minimal edge-type contract rather than attempting a complete relation algebra. MVP A, B, and C are recommended first; the ordering is provisional and should change when evidence or available resources justify it.

## 11. Open-question record and lifecycle

```yaml
question_id: OQ-011
version: 1
status: OPEN
priority: P1
claim_refs: [CL-009]
hypothesis_refs: [H-007]
question: Which observational residuals can controlled transfer resolve?
known_boundary: Simulation evidence does not establish external validity.
next_probe: Compare matched-budget experiment selection policies.
required_evidence: Independent held-out rule-boundary evaluation.
resolution_scope: null
result_refs: []
remaining_residuals: []
relay_targets: [IBMT, DGML-IFL, AQSI]
```

Suggested states are OPEN, PROBING, PARTIALLY_RESOLVED, RESOLVED_IN_SCOPE, and SUPERSEDED. A question may be reopened after contradictory evidence, definition changes, or distribution shift. A negative result can resolve a question within scope; it need not support the original hypothesis. Preserve earlier versions and links to evidence. Do not mark a question resolved merely because a specification or example has been written.

## 12. Research integrity and invitation to relay

This agenda contains proposed experiments and interfaces, not executed experimental findings. The question identifiers, priorities, and dependency map are initial editorial choices. Related-work coverage and cross-repository compatibility require further review. Contributors are encouraged to register negative results, cheaper baselines, counterexamples, and alternative formulations, including evidence that a proposed architecture is unnecessary.

Useful companion documents are the planned [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md), [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md), [Validation Roadmap](VALIDATION-ROADMAP.md), and [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md). Verify their availability and links at release time.

The central unresolved challenge is not simply how to make a rule more confident. It is how to learn which evidence is needed, how to obtain it responsibly, how to interpret it without circular justification, and how to let different intelligence units contribute to that process without confusing their respective responsibilities.

> Preserve the questions that intelligence cannot yet answer. Make their residuals addressable, discover the next informative action, and let independent evidence govern their resolution.

**From using mature intelligence to cultivating growing intelligence — with an explicitly open research frontier.**
