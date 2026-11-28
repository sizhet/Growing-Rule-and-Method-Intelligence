# GRMI-002 — A Shared Digital Kernel for Transfer and Syllogistic Inference

**Subtitle:** State–Operation–State Representation, Family-Tree Inheritance, and Confidence-Governed Adaptation  
**Authors:** Sizhe Tan & GPT-Obot  
**Research Program:** Growing Rule and Method Intelligence (GRMI), No. 101  
**Version:** v0.1.0  
**Date:** 2026-11-28  
**License:** Apache-2.0  
**Status:** Conceptual research and candidate engineering architecture; not an experimentally validated implementation.

## Abstract

Digital transfer and syllogistic inference appear to belong to different computational traditions. Transfer adapts an operation learned in one situation to another; syllogistic inference derives a conclusion from premises under a valid logical form. Yet both can be organized around a shared structural representation: a source state, an operation or relation, and a target state. A State Family Tree can provide candidate addresses for inheritance, analogy, and adaptation. This paper proposes a typed State–Operation–State (SOS) kernel that preserves the semantic differences between deductive inference, equivalence-based reuse, approximate transfer, and provisional transfer while enabling shared retrieval, representation, provenance, and lifecycle interfaces. Strict inference requires established premises and valid applicability; approximate transfer requires independent validation. The kernel also provides a bridge from observational Rule SOS to controlled Transfer SOS, allowing uncertain rules to be investigated through targeted experiments. The proposal is specification-first and deliberately separates logical validity, empirical support, transfer readiness, and utilization decisions.

**Keywords:** structural intelligence, digital inference, syllogism, method transfer, SOS, family tree, provisional intelligence, confidence governance, residual localization.

## 1. Motivation

Suppose a system has learned that an operation transforms a state A into a state B. When a new state A′ arrives, it may ask whether the operation can be reused. If A′ belongs to a class for which the operation is universally applicable, reuse may follow deductively. If A′ merely resembles A, reuse becomes a hypothesis requiring adaptation and testing.

Both cases involve locating an existing structural object, examining its applicability, and producing a candidate target. The difference is not necessarily in their storage layout or calling interface, but in what licenses the conclusion.

The central proposal is therefore **shared representation without shared proof semantics**. A common digital kernel should reduce duplicated engineering machinery without reducing every form of intelligence to a single confidence number or inference rule.

This paper extends the IBMT (Imitation-Based Method Transfer) research direction and establishes a foundation for [GRMI-003](GRMI-003-Transfer-SOS-versus-Rule-SOS.md) and [GRMI-007](GRMI-007-Growing-Provisional-Transfer-Intelligence.md).

## 2. The shared SOS representation

The minimal structural expression is:

```text
<Source State> <Operation or Relation> <Target State>
```

For engineering purposes, a richer record is proposed:

```text
IU = <S, O, T, E, C, R, V>
```

| Field | Meaning |
|---|---|
| S | Source state or source predicate, with identity and perspective |
| O | Typed operation, relation, or inference procedure |
| T | Target state, predicate, or predicted outcome |
| E | Evidence references and provenance |
| C | Confidence profile and applicability contract |
| R | Explicit unresolved residuals |
| V | Validation history and evolution status |

The operation field must be typed. A physical transformation, a mathematical function, a logical implication, and an observational association are not interchangeable merely because they occupy the same field.

A state may be an individual object, a predicate-defined set, a structured configuration, or a partially observed description. Its representation should carry a schema, granularity, context, and version. A target may be a logical conclusion rather than a changed physical state.

The shared kernel provides addressing, candidate retrieval, applicability checking, evidence attachment, and dispatch to a mode-specific evaluator. It does not provide a universal proof procedure.

![Shared Digital Inference and Transfer Kernel](../figures/Fig-002-Shared-Digital-Inference-and-Transfer-Kernel.png)

*Figure 2. Proposed shared kernel with distinct inference and transfer contracts. The figure is a planned companion asset.*

## 3. Digital syllogistic inference

Consider a categorical rule expressed in modern predicate notation:

$$
\forall x\,[A(x)\Rightarrow B(x)].
$$

Given an individual a and an established premise A(a), the system may derive B(a) by universal instantiation and modus ponens.

A class-level version is:

$$
A'\subseteq A,\quad A\subseteq B\quad\Rightarrow\quad A'\subseteq B.
$$

The family-tree edge from A′ to A can serve as an address for retrieving the parent rule. The proof, however, depends on the edge actually representing valid subsumption and the rule having universal scope over that class.

For example, all squares are rectangles, and all rectangles have four sides. A square therefore has four sides under the ordinary Euclidean definitions. No empirical transfer experiment is required to establish this conclusion once the definitions and premises are accepted.

The inference is deductively valid, but its soundness still depends on the truth of its premises. A graph label, an LLM judgment, or a high similarity score cannot establish those premises by itself.

The kernel must also distinguish implication from execution. A logical rule A ⇒ B does not imply that performing an action on A causes B. The inference operation derives a proposition; a transfer operation attempts to produce or predict an outcome.

## 4. State Family Trees as retrieval structures

A State Family Tree organizes states at different levels of granularity. In practice, multiple perspectives and multiple inheritance may require a directed acyclic graph rather than a literal tree.

| Edge type | Permitted interpretation |
|---|---|
| `SUBSUMES` | Established inclusion between predicates or classes |
| `INSTANCE_OF` | Membership of an individual in a class |
| `EQUIVALENT_UNDER` | Equivalence relative to an explicit criterion |
| `SIMILAR_UNDER` | Approximate resemblance under a perspective |
| `ASSOCIATED_WITH` | Observational or contextual association |

Only appropriately established subsumption and membership edges support the strict inheritance pattern described above. Similarity and association are candidate retrieval mechanisms, not proof edges.

A state may be close to another state in one perspective and distant in another. Two scheduling problems may share a capacity structure while differing in time-window constraints. Two objects may share a visual classification while differing in their physical behavior.

Consequently, the family structure should support perspective-specific addressing and explicit scope. A high-level category may improve retrieval coverage but weaken applicability. A more specific category may improve applicability while reducing reuse opportunities.

## 5. Four computational modes

### 5.1 Strict deductive inference

The system retrieves a rule and verifies its premises, scope, and inference form. If the proof obligations are satisfied, it returns a derived conclusion with a proof trace. If a premise is unknown, the result remains unresolved rather than being promoted to a theorem.

### 5.2 Equivalence-based reuse

An operation may be reused when source and target problems are equivalent with respect to the properties required by that operation. For example, renaming vertices in a graph preserves shortest-path structure if the graph isomorphism preserves the relevant edge weights.

The equivalence must be operation-relative. Equality of one metric does not imply equality of all relevant constraints. Where a verified mapping exists, the system should record the mapping and the invariants it preserves.

### 5.3 Approximate transfer

When the target state is structurally similar but not equivalent, the source operation becomes a candidate method:

$$
O'=\operatorname{Adapt}(O,\Delta S,\Delta K).
$$

Here ΔS denotes relevant state differences and ΔK denotes differences in constraints or context. The notation describes a candidate adaptation interface, not a claim that every operation admits a simple additive correction.

The resulting target T′ is predicted or produced by execution and must be evaluated against target-specific criteria.

### 5.4 Growing provisional transfer

When adaptation is incomplete but a bounded experiment is feasible, the system may admit the candidate under a provisional contract. It records missing conditions, expected benefits, failure bounds, rollback or stopping rules, and the next validation action.

The candidate is not treated as mature knowledge. Its controlled utilization may produce evidence that supports, refines, splits, or rejects it.

## 6. Default rules and exceptions

Consider the informal rule “birds fly.” This is not a universal rule over all birds. Penguins and ostriches expose its scope limitations. A family-tree inheritance engine that treats every parent rule as deductive will produce invalid conclusions.

A default rule might instead be represented as a defeasible candidate:

```text
Bird(x) AND ApplicableFlightConditions(x)
    => normally CanFly(x)
```

The meaning of `normally` requires an explicit default or probabilistic semantics. Unknown flight conditions must not silently become true, and missing evidence for an exception must not be interpreted as proof that no exception exists.

An exception can trigger a structural residual: perhaps the source category is too broad, an operation-specific capability is missing, or a contextual condition needs to be represented. CDE (Constrained Delta Evolution) can propose a refinement, but the refinement itself requires validation.

This illustrates why Rule SOS must support evolving definitions rather than merely accumulating votes for fixed propositions.

## 7. A typed applicability contract

A candidate operation should declare what must be established before reuse:

```yaml
operation_id: OP-001
operation_kind: logical_implication
source_predicate: A
required_relation: SUBSUMPTION
scope_version: 1
required_conditions: [premise_A_established]
conclusion_predicate: B
validation_mode: deductive_proof
unknown_condition_policy: abstain
```

A transfer record might instead declare:

```yaml
operation_id: OP-002
operation_kind: executable_method
required_relation: SIMILAR_UNDER
perspective: capacity_and_time_constraints
validation_mode: controlled_execution
status: provisional
residuals: [target_time_window_difference]
utilization_contract:
  environment: sandbox
  stop_on_constraint_violation: true
  production_use: false
```

These are illustrative interfaces, not finalized schemas. The normative candidate contract will be developed in [SPEC-001](../specs/SPEC-001-Digital-Inference-and-Transfer-Kernel.md).

## 8. Candidate retrieval and dispatch

A shared implementation can follow this conceptual procedure:

```text
resolve(source_state, requested_goal, context):
    candidates = retrieve_by_family_and_perspective(source_state)
    for candidate in candidates:
        check provenance, scope, and operation type
        classify source relation and unresolved conditions
        if strict proof obligations are satisfied:
            emit deductive conclusion with proof trace
        else if operation-relative equivalence is established:
            emit mapped reuse candidate with invariant checks
        else if approximate transfer is applicable:
            propose adaptation and validation plan
        else:
            record residual or abstain
    return typed results and unresolved residuals
```

The retrieval mechanism may use SOS indexing, Calling Graph paths, or on-demand LLM assistance. None of these retrieval mechanisms is automatically a validator.

The dispatch layer must prevent a candidate discovered by similarity from being accidentally consumed by a downstream unit as a deductive conclusion. Mode, evidence status, and scope must travel with the result through every relay.

## 9. Confidence is mode-dependent

A shared kernel does not require a shared numerical interpretation of confidence.

| Evaluation dimension | Question |
|---|---|
| Logical validity | Does the conclusion follow from the premises? |
| Premise support | Are the premises established in this context? |
| Transfer confidence | Is the adapted operation likely to satisfy target criteria? |
| Utilization readiness | Is controlled use permitted under current risk constraints? |
| Maturity status | What validation and falsification history exists? |

A valid proof can depend on uncertain empirical premises. A promising transfer can be useful without being deductively guaranteed. A highly supported method can still be unsuitable for a high-risk deployment.

Scoring Trees may aggregate compatible evaluation dimensions for prioritization, but must not replace proof obligations or hard safety constraints with a weighted average. Uncalibrated scores must not be presented as probabilities.

See [GRMI-006](GRMI-006-Confidence-Scoring-Trees-for-Growing-Rules.md) and [SPEC-004](../specs/SPEC-004-Growing-Rule-Confidence-Contract.md).

## 10. Bottom-up example: routing method transfer

Consider a source routing problem with vehicle capacity constraints and no time windows. A target problem adds passenger pickup deadlines.

The family-tree address may locate the source method through a shared vehicle-routing category. This does not establish that the original method remains feasible.

A candidate adaptation adds deadline-aware insertion and feasibility checks. The system executes the candidate on small synthetic instances, compares it with a baseline, and records constraint violations, route cost, and computation time.

Three outcomes are possible:

- The adapted method satisfies the target constraints and improves the selected objective.
- It remains feasible but offers no comparative advantage.
- It violates deadlines, localizing a residual in the adaptation or the original method's applicability scope.

Even the third outcome can be valuable if it identifies a precise boundary. None of the outcomes should be generalized beyond the tested instances without additional evidence.

## 11. From Rule SOS to controlled Transfer SOS

The common kernel enables an important cross-mode relay. An observational Rule SOS may suggest A ⇒ B, but the association may be confounded by C. Instead of merely collecting more passive observations, the system can propose controlled operations that vary A while holding relevant conditions fixed, where feasible and ethical.

The resulting observations are stored in a validation-oriented Transfer SOS with intervention provenance, comparison conditions, outcome criteria, and residuals. These observations can then inform the original Rule SOS.

```text
Observational Rule SOS
    -> Candidate rule and localized residual
    -> Controlled imitation / transfer proposal
    -> Execution and independent outcome evaluation
    -> Validation SOS
    -> Rule refinement, rejection, or qualified promotion
```

This is not a universal conversion from association to causation. Intervention feasibility, confounding, measurement quality, and external validity remain essential. A simulation validates behavior under its modeled assumptions, not automatically in the external world.

The research opportunity is to use transfer intelligence as an active evidence-acquisition mechanism for rule learning. This is developed further in [GRMI-008](GRMI-008-Active-Rule-Maturation-through-Controlled-Imitation-and-Transfer.md).

## 12. LLM assistance and structural evolution

An LLM may assist candidate retrieval, identify hidden applicability conditions, suggest alternative perspectives, or propose a structural Delta when a new state does not fit an existing family-tree address.

For example, it may notice that two routing problems differ not only in deadlines but also in passenger compatibility constraints. That observation becomes a candidate residual and a proposed schema refinement, not a verified fact about the data.

Raw evidence must remain distinct from interpretations. LLM suggestions should carry provenance and uncertainty, and should be evaluated by digital checks, domain evidence, or controlled experiments as appropriate. CDE can govern reversible structural changes and retain the history of rejected proposals.

The kernel should support on-demand assistance rather than require an LLM call for every routine inference. This preserves deterministic execution where established digital algorithms suffice.

## 13. Failure modes and invariants

| Failure mode | Required protection |
|---|---|
| Similarity mistaken for subsumption | Typed relation checks and proof obligations |
| Association mistaken for causation | Explicit relation semantics and intervention evidence |
| Exception silently inherited | Scope and defeasibility checks |
| Unknown treated as false | Explicit unknown state and abstention policy |
| Transfer success generalized too broadly | Target-specific validation and coverage tracking |
| LLM opinion treated as observed fact | Separate evidence and interpretation records |
| Repeated evidence counted independently | Provenance and dependency tracking |
| Provisional result relayed as mature | Mandatory lifecycle and contract metadata |

The central invariant is that a change in computational mode must never silently strengthen the epistemic status of a result.

## 14. MVP and testable hypotheses

A minimal implementation should contain a small typed family graph, a deductive evaluator, an equivalence checker for a restricted domain, a transfer adapter, and a validation ledger. It need not initially implement a general rule-learning engine.

Proposed experiments:

1. Compare a typed kernel with an untyped inheritance baseline on strict rules, exceptions, and similarity-only edges. Measure invalid conclusions, abstentions, and correct derivations.
2. Compare shared retrieval with separate inference and transfer retrieval pipelines on a fixed benchmark. Measure candidate recall, implementation duplication, and execution overhead.
3. Compare direct reuse with residual-driven adaptation on synthetic routing instances. Measure feasibility, objective quality, and adaptation cost.
4. Compare passive rule evidence accumulation with targeted controlled experiments on a synthetic causal model with known ground truth. Measure scope recovery and evidence acquisition cost.

The hypotheses are that typed sharing can reduce duplicated infrastructure without weakening semantic correctness, and that controlled transfer can improve rule maturation in suitable domains. Both hypotheses may fail: typing overhead may outweigh reuse, or targeted experiments may be biased, expensive, or uninformative.

Evaluation should use held-out cases, fixed resource budgets, explicit baselines, and reproducible seeds where applicable. No performance results are claimed in this paper.

## 15. Relationship to existing research

The proposal draws on established distinctions between deductive logic, default reasoning, analogical reasoning, transfer learning, and experimental causal inference. Relevant starting points include Reiter's *A Logic for Default Reasoning* (1980), Gentner's *Structure-Mapping: A Theoretical Framework for Analogy* (1983), Pan and Yang's *A Survey on Transfer Learning* (2010), and Pearl's *Causality* (second edition, 2009).

These are orientation references, not an exhaustive literature review or a claim of priority. The proposed contribution is an engineering synthesis within SI: a shared typed kernel connected to growing SOS structures, confidence contracts, active validation, and lifecycle relay. A systematic comparison belongs in [BASELINES-AND-RELATED-WORK](../research/BASELINES-AND-RELATED-WORK.md).

## 16. Open residuals and relay directions

Important unresolved questions include the cost of maintaining perspective-specific family graphs; how to verify operation-relative equivalence at scale; how to represent defeasible and probabilistic rules without conflating them; how to choose informative controlled transfers; and when LLM-assisted applicability assessment provides measurable value.

The kernel should relay to IBMT for adaptation, CEVI for equivalence semantics, SIF for evaluation interfaces, CDE for structural evolution, and DGML-IFL for provisional method proposals. These are proposed research interfaces, not claims of implemented interoperability.

Companion documents:

- [GRMI-001 — From Digital Transfer to Growing Rule and Method Intelligence](GRMI-001-From-Digital-Transfer-to-Growing-Rule-and-Method-Intelligence.md)
- [GRMI-003 — Transfer SOS versus Rule SOS](GRMI-003-Transfer-SOS-versus-Rule-SOS.md)
- [EX-001 — Digital Syllogism and Family Tree Inheritance](../examples/EX-001-Digital-Syllogism-and-Family-Tree-Inheritance.md)
- [TESTABLE-HYPOTHESES](../research/TESTABLE-HYPOTHESES.md)

Companion links follow the planned repository structure; some assets may not yet exist during initial drafting.

## 17. Conclusion

Digital inference and digital transfer can share a structural language without sharing the same justification for their outputs. State Family Trees provide candidate addresses; typed relations establish what kind of reuse is permitted; validation contracts determine how the resulting intelligence may be utilized and evolved.

Strict deduction preserves logical obligations. Approximate transfer preserves empirical uncertainty. Provisional transfer creates a governed opportunity for learning. Their integration provides a foundation for growing Rule SOS and Method SOS, particularly when active controlled transfer can help investigate uncertain rules.

The proposed kernel is therefore not a replacement for logic or experimental validation. It is a common organizational interface through which distinct forms of intelligence can cooperate, preserve their boundaries, and participate in a growing intelligence ecosystem.

**Share the digital structure. Preserve the semantic contract. Grow the intelligence through evidence.**
