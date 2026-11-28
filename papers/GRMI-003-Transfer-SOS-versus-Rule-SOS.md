# GRMI-003 — Transfer SOS versus Rule SOS

## Evidence Semantics, Structural Interference, and Active Knowledge Maturation

**Authors:** Sizhe Tan & GPT-Obot  
**Research Program:** Growing Rule and Method Intelligence (GRMI)  
**Version:** v0.1.0  
**Status:** Conceptual research and testable hypotheses  
**License:** Apache-2.0

## Abstract

A State–Operation–State (SOS) representation can organize both transfer experience and rule-discovery evidence. Yet a shared representation does not imply shared evidence semantics. In a controlled transfer, an operation is attempted in a target state and its outcome can be evaluated against an explicit acceptance contract. In observational rule discovery, an apparent transition may reflect hidden conditions, selection effects, common causes, incompatible perspectives, or changes in the underlying environment. Accumulating more events does not necessarily resolve these ambiguities.

This paper distinguishes Transfer SOS from Rule SOS, identifies the structural residuals that make the latter a deeper research problem, and proposes a bidirectional relay between observational discovery and controlled validation. Directional flow and event voting are treated as candidate-discovery mechanisms rather than proofs of rule validity. Multi-perspective scoring, structural refinement, LLM-assisted delta evaluation, and controlled imitation and transfer provide complementary mechanisms for growing provisional rules. The central hypothesis is that intelligence can improve not only its processing of existing evidence but also its acquisition of more informative evidence through deliberate action. All proposed comparative advantages remain subject to empirical validation.

**Keywords:** SOS, rule discovery, method transfer, evidence semantics, structural intelligence, active validation, residual localization, provisional intelligence.

## 1. Introduction

The GRMI research program begins with a simple observation: digital transfer and digital inference can share a State–Operation–State kernel while retaining distinct applicability and validation contracts. This distinction becomes particularly important when knowledge is accumulated over time.

A transfer experiment can often answer a narrowly specified question: did a particular operation, adapted from a source scene, satisfy the target scene's acceptance criteria? A rule-discovery system faces a broader question: under which conditions does a relationship observed across many events remain valid, and what kind of relationship is it?

The former can often accumulate relatively direct validation results. The latter accumulates evidence that still requires interpretation. This is a comparative distinction, not an absolute dichotomy. Transfer experiments can be noisy or confounded, while some rules can be established deductively or by controlled experiments.

The research opportunity is to exploit the relative clarity of controlled transfer to assist the maturation of uncertain observational rules.

## 2. Shared representation, distinct knowledge contracts

Let an SOS record have the conceptual form

```text
SOS = <source_state, operation_or_relation, target_state,
       context, evidence, provenance, validation_contract>
```

The operation field must be typed. An executed intervention, an observed transition, a temporal association, and a deductive implication are not interchangeable.

| Dimension | Transfer SOS | Observational Rule SOS |
|---|---|---|
| Primary question | Did this adapted operation work here? | Under what conditions does this relationship hold? |
| Evidence origin | Attempted operation and measured outcome | Observed events and candidate relationships |
| Acceptance | Explicit task-specific contract | Scope-dependent support and counterevidence |
| Main residual | Adaptation or execution gap | Definition, context, causality, or evidence gap |
| Typical growth | Accumulate validated attempts and adaptations | Refine conditions, perspectives, and rule structure |
| Failure interpretation | A failed attempt under recorded conditions | Potential exception, confounder, measurement error, or invalid rule |

A Transfer SOS entry does not prove that its method works universally. A Rule SOS entry does not establish a rule merely because an edge exists. Both must preserve scope and provenance.

![Transfer SOS versus Rule SOS](../figures/Fig-003-Transfer-SOS-versus-Rule-SOS.png)

*Figure 1. Planned illustration: two evidence-organization modes connected by controlled validation and feedback.*

## 3. Transfer SOS: accumulating bounded validation

Suppose method M succeeds in source state A. A target state A' is selected using a family-tree relationship, structural equivalence, or approximate similarity. An adaptation delta produces M' = M + ΔM. The system executes M' and evaluates the outcome using a declared contract V.

A useful transfer record contains the source and target definitions, method version, adaptation delta, execution conditions, measured result, acceptance criterion, and unresolved residuals. Failed and inconclusive attempts must also be preserved.

For example, a scheduling heuristic transferred from one synthetic routing instance to another can be evaluated against feasibility, vehicle count, travel time, and computation budget. A successful attempt is evidence of suitability for that instance and contract. It is not proof of optimality or universal applicability.

The relative advantage of this mode is that the system can deliberately select an operation and observe its outcome. Its limitation is that the result may depend on uncontrolled variables, measurement quality, or a narrow test distribution.

## 4. Rule SOS: accumulating evidence that requires interpretation

An observational Rule SOS may contain directed edges between states, with event counts and other evidence attributes. A candidate rule A → B may emerge from repeated observations, but several distinct structures can explain the same apparent relationship:

- A is sufficient for B within a declared scope.
- A and a hidden condition C jointly support B.
- C influences both A and B.
- A precedes B without causing it.
- A is associated with B only in a selected population.
- An inhibitory condition D changes or reverses the relationship.

The discovery problem is therefore not merely estimating an edge weight. It may require changing the state definitions, adding a perspective, splitting an edge, introducing a conjunction, or retiring a candidate rule.

A possible structural refinement is

```text
A -> B
    becomes
(A AND C AND NOT D) -> B
```

This expression is a candidate hypothesis, not a deduction from the original edge. The semantics of NOT must be explicit: absence of evidence for D is not evidence that D is false.

## 5. Why directional flow is useful but insufficient

Let F+ be the maximum flow from A to B and F− the maximum flow from B to A in a declared evidence graph. The proposed directional score is

```text
D = (F+ - F−) / F+       when F+ > 0
```

A bounded alternative is

```text
D_sym = (F+ - F−) / (F+ + F−)  when F+ + F− > 0
```

Zero-denominator cases are undefined and should be reported as insufficient evidence, not silently assigned a favorable score. The original score may be negative without a finite lower bound. Both scores depend on graph construction and capacity semantics.

Standard maximum flow measures feasible source-to-sink transport under capacity constraints; circulation does not increase net source-to-sink flow. Nevertheless, a mathematically feasible path can combine events from incompatible subjects, times, or contexts. Provenance-aware path constraints are therefore essential. A flow unit is not automatically an independent observation.

Consider 1,000 observed instances of A, of which 100 are followed by B within a fixed observation window. Suppose the graph records 100 units of forward flow and zero reverse flow. The directional score is 1, while the observed conditional frequency is 0.10. The quantities answer different questions. Reverse flow B → A is not the counterexample A AND NOT B.

Directional flow should remain a replaceable discovery and localization plugin. Its contribution to predictive accuracy, rule ranking, and computational cost must be compared against direct conditional frequencies, smoothed estimates, path-based baselines, and context-aware rule discovery.

## 6. Eight structural residuals of Rule SOS

| Residual | Diagnostic question | Candidate response |
|---|---|---|
| Directionality | Does the edge represent the intended relation? | Type edges and distinguish reverse flow from counterexamples |
| Independence | Are events repeated or derived from a common source? | Preserve event lineage and group dependent evidence |
| Context | Which unrecorded conditions alter the relationship? | Add perspectives and seek matched observations |
| Path integrity | Can the events legitimately form a common path? | Enforce subject, time, and context constraints |
| Granularity | Are states too broad or too narrow? | Split or merge states under explicit contracts |
| Temporal evolution | Has the relationship changed over time? | Version rules and evaluate temporal stability |
| Causal attribution | Is the relationship causal or merely predictive? | Use appropriate experimental or identification designs |
| Selection | Which events are missing from the observation process? | Record denominators, missingness, and sampling mechanisms |

These residuals are not guaranteed to be exhaustive. Their value lies in directing subsequent research and validation rather than forcing every uncertainty into a single confidence number.

## 7. Multi-perspective refinement: a worked example

Consider a synthetic rule A → B. Among 200 observations of A, 140 exhibit B. The pooled observed support is 0.70. A newly recorded perspective C partitions the observations into two equal groups:

| Context | A observations | B outcomes | Observed support |
|---|---:|---:|---:|
| C | 100 | 95 | 0.95 |
| NOT C | 100 | 45 | 0.45 |
| Pooled | 200 | 140 | 0.70 |

The difference suggests that C may be useful for localization. A provisional refinement A AND C → B can be proposed, while the other group remains an explicit residual. The observed difference does not establish that C causes the change. C may be a proxy, and the split may have been selected after inspecting many candidate perspectives.

Validation should therefore use held-out observations or prospective experiments. The system must consider coverage, complexity, uncertainty, and generalization rather than maximizing support by repeatedly narrowing the rule. A rule that covers one successful observation may have perfect empirical support but little practical value.

## 8. Confidence Scoring Tree

A growing rule should carry a structured evaluation rather than a single undifferentiated vote. Candidate branches include directional flow, direct support, counterevidence, evidence independence, context coverage, path integrity, temporal stability, and independent validation.

Each branch should report its metric definition, evidence references, scope, uncertainty, and unresolved residual. Missing evidence is distinct from negative evidence. Correlated branches should not be counted as independent support without justification.

The scoring tree serves two purposes: assessing readiness for bounded utilization and localizing the next useful learning operation. A low context-coverage score may suggest a targeted experiment; a provenance conflict may require data repair; a stability residual may require temporal segmentation.

Epistemic confidence, transfer confidence, utilization readiness, and maturity status remain separate. An uncalibrated heuristic score is not a probability of truth. A high score cannot override hard safety or feasibility constraints.

## 9. Active rule maturation through controlled transfer

The central proposal is to convert some observational ambiguity into a more tractable validation task.

```text
Observational Rule SOS
    -> candidate rule and localized residual
    -> controlled imitation / transfer proposal
    -> bounded execution and measurement
    -> Validation SOS
    -> rule refinement, promotion, suspension, or retirement
    -> updated Observational Rule SOS
```

Suppose the candidate A AND C → B emerged from the example above. If C is manipulable and the intervention is appropriate, the system can select comparable target states, hold other relevant conditions constant where feasible, and vary C. Alternatively, it can test the operation associated with A in matched scenes where C differs. The latter may test transfer applicability without identifying the causal effect of C.

The experimental contract must specify the question, intervention, comparison, outcome metric, assignment mechanism, stopping condition, risk budget, and interpretation limits. Randomization, replication, or other suitable identification methods should be used when required. Where intervention is impossible or unethical, the system should use appropriate observational designs or retain uncertainty.

An unsuccessful experiment is valuable when it localizes a residual. The purpose is not to confirm the rule at all costs, but to improve the knowledge structure, including by falsifying it.

## 10. Two organizational planes and bidirectional relay

The proposed architecture distinguishes two logical planes:

**Observational SOS:** broad event coverage, weak evidence, candidate relationships, directional search, and unresolved perspectives.

**Validation SOS:** explicitly specified operations or tests, comparison conditions, measured outcomes, acceptance contracts, and limitations.

These planes may share physical storage, but their evidence types and governance must remain distinguishable. The observational plane proposes questions and candidate rules; the validation plane returns scoped outcomes and residuals. Neither plane automatically overrides the other.

An experiment can refine a rule's applicability without proving its universal truth. Conversely, unexpected observations can expose limitations in a previously validated method. This bidirectional relationship creates a mechanism for active partner intelligence maturation: each plane uses its comparative advantage to improve the other's knowledge.

## 11. LLM-assisted delta evaluation

LLM assistance can begin when an incoming event is interpreted, rather than waiting until a complete rule has been generated. A model may suggest state matching, alternative edge semantics, hidden perspectives, duplicate-evidence checks, or a candidate structural refinement.

Three logical layers should be preserved:

1. Raw event records with immutable provenance and explicit corrections.
2. Versioned interpretations, including LLM judgments and competing hypotheses.
3. Governed graph structures derived from accepted interpretations.

A model's disagreement with an observation is a residual, not permission to discard the observation. LLM judgments must not be counted as new independent empirical events. Routine deltas should use mature digital checks where possible; ambiguous or novel deltas may trigger on-demand LLM evaluation.

CDE can govern proposed structural changes through explicit preconditions, affected objects, reversible updates, and validation requirements. A new event may increase an edge count, trigger a node split, or reveal that the current graph lacks an appropriate representation. These are different delta types and should be recorded separately.

## 12. Engineering workflow and invariants

```text
for each incoming event:
    preserve_raw_event_and_provenance(event)
    interpretations = propose_typed_interpretations(event)
    if ambiguity_or_novelty_exceeds_budgeted_trigger:
        interpretations += request_llm_review(event, local_context)
    validate_structural_constraints(interpretations)
    commit_supported_deltas_or_stage_unresolved_candidates()
    update_affected_scoring_branches()
    if residual_is_actionable_and_probe_is_permitted:
        propose_controlled_transfer_experiment()
    record_outcomes_and_revise_rule_versions()
```

This pseudocode is a proposed orchestration skeleton, not a tested implementation. Required invariants include traceable evidence, typed relations, no silent conversion of association into causation, preservation of counterevidence, explicit missingness, versioned rule scope, and risk-governed experimentation. Graph updates should be idempotent with respect to event identifiers and reversible where feasible. Irreversible real-world actions require separate authorization and safeguards.

## 13. Bottom-up validation roadmap

| Lab | Comparison | Primary measurements |
|---|---|---|
| A: evidence semantics | Direct transfer records versus observational transitions | Incorrect inference rate, traceability, scope errors |
| B: directional discovery | Max-flow scores versus conditional-frequency and path baselines | Candidate precision, recall, runtime, sensitivity to duplicate events |
| C: hidden perspective | Pooled rule versus context-refined rule | Held-out predictive performance, coverage, complexity |
| D: active maturation | Passive accumulation versus random probing versus residual-driven transfer | Cost to reach a predefined validation target, error, cumulative loss |
| E: delta governance | Digital-only versus post-hoc LLM versus on-demand in-situ LLM | Graph semantic errors, false merges/splits, evidence preservation, latency and cost |

Start with synthetic data where ground truth and confounding mechanisms are known. Use equal evidence or cost budgets where appropriate, multiple random seeds, held-out evaluation, and uncertainty intervals. Follow with domain-specific datasets and controlled tasks. No benchmark results are claimed in this paper.

## 14. Testable hypotheses and falsification boundaries

**H1 — Evidence contract separation.** Typed separation of observational and validation evidence reduces invalid inference compared with a unified untyped graph. Failure to reduce errors under comparable conditions weakens the hypothesis.

**H2 — Structural localization.** Perspective-aware refinement improves held-out rule quality at comparable coverage and complexity. Improvement only on training observations is insufficient.

**H3 — Active maturation.** Residual-driven controlled transfer reaches a predefined rule-quality target at lower expected total cost than passive accumulation or random probing in suitable environments. Experimental cost, failure losses, and unsuccessful probes must be included.

**H4 — In-situ evaluation.** On-demand LLM delta review reduces semantic graph errors relative to digital-only and post-hoc review without unacceptable evidence loss or cost. Systematic rejection of valid novel observations is a failure mode.

These hypotheses are conditional. They do not assert that active experimentation, graph refinement, or LLM assistance is always beneficial.

## 15. Related research and relay interfaces

The proposed architecture overlaps with established work on association-rule mining, causal inference, active learning, experimental design, knowledge graphs, and uncertainty-aware decision making. Its intended research contribution is the integration of typed SOS evidence, provisional utilization, structural residual localization, controlled transfer, and lifecycle governance. Novelty relative to existing work requires a dedicated literature review.

Internal GRMI reading and implementation paths (planned companion files):

- [GRMI-001 — Program overview](GRMI-001-From-Digital-Transfer-to-Growing-Rule-and-Method-Intelligence.md)
- [GRMI-002 — Shared digital kernel](GRMI-002-A-Shared-Digital-Kernel-for-Transfer-and-Syllogistic-Inference.md)
- [GRMI-005 — Directional flow and vote-based discovery](GRMI-005-Directional-Flow-and-Vote-Based-Rule-Discovery.md)
- [GRMI-006 — Confidence scoring trees](GRMI-006-Confidence-Scoring-Trees-for-Growing-Rules.md)
- [GRMI-008 — Active rule maturation](GRMI-008-Active-Rule-Maturation-through-Controlled-Imitation-and-Transfer.md)
- [SPEC-002 — Rule SOS and evidence graph](../specs/SPEC-002-Rule-SOS-and-Evidence-Calling-Graph.md)
- [EX-002 — Transfer SOS versus Rule SOS](../examples/EX-002-Transfer-SOS-versus-Rule-SOS.md)
- [EXT-006 — Multi-plane evidence and validation](../extensions/EXT-006-Multi-Plane-Evidence-and-Validation-Intelligence.md)

Cross-program relay targets include IBMT for controlled transfer, CEVI for equivalence semantics, SIF for scoring, CDE for structural evolution, AQSI for question generation, DGML-IFL for method-learning orchestration, and UIERU for partner maturation. These are proposed integration points, not claims of completed interoperability.

## 16. Conclusion

Transfer SOS and Rule SOS share a digital representation but differ in the questions their evidence can answer. Controlled transfer often accumulates bounded validation outcomes; observational rule discovery accumulates relationships that still require interpretation. The deeper challenge of Rule SOS is therefore structural as well as statistical.

GRMI proposes to connect these modes through active, controlled imitation and transfer. Rather than merely waiting for more observations, a growing intelligence system may deliberately seek informative tests, preserve their outcomes, localize residuals, and revise its rule structures. Confidence governance determines when provisional knowledge may be used and when it must remain pending.

The long-term research direction is not simply a more sophisticated voting algorithm. It is a system that learns how to acquire better evidence, organize it more faithfully, and help its partner intelligence structures mature.

**Do not only learn from the evidence that arrives. Learn how to obtain the evidence that matters.**
