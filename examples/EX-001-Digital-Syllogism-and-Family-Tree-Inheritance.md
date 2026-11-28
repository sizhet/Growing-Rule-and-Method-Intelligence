# EX-001 — Digital Syllogism and Family Tree Inheritance

**Project:** Growing Rule and Method Intelligence (GRMI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Proposed executable example; not an executed benchmark  
**License:** Apache-2.0

## 1. Purpose

This example demonstrates how digital syllogistic inference and imitation-based method transfer can share a State–Operation–State representation without sharing the same epistemic guarantees. It starts with exact inheritance, introduces conditional rules and exceptions, and ends with a provisional transfer requiring validation.

The central engineering question is not whether every inference is a transfer, but which parts of inference and transfer can reuse the same digital addressing, composition, provenance, and governance machinery.

## 2. Learning objectives

- Represent a rule as an addressable source–operation–target object.
- Traverse a typed State Family Tree (or a directed acyclic subsumption graph).
- Distinguish logical subsumption from similarity and contextual association.
- Propagate strict rules only when their premises and scope are established.
- Preserve unknown conditions and exceptions as explicit residuals.
- Relay approximate inheritance to a provisional transfer experiment.

## 3. Shared digital kernel

Use the illustrative record `K = <S, O, T, E, C, R, V>`:

| Field | Meaning |
|---|---|
| S | Source state or predicate |
| O | Typed inference or executable operation |
| T | Target state or predicate |
| E | Evidence and provenance references |
| C | Typed confidence record |
| R | Unresolved applicability or validation residuals |
| V | Version and validation references |

For deduction, O is a logical implication application, not necessarily a physical action. For transfer, O is a method whose execution may change a state. The shared record does not license conversion between these semantics.

## 4. Lab A — Strict digital syllogism

Consider a synthetic geometric ontology under ordinary Euclidean definitions:

```text
Polygon
└── Quadrilateral
    └── Rectangle
        └── Square
```

Each child edge denotes logical subsumption, not similarity. Define the rule:

```text
R1: FOR ALL x, Rectangle(x) => FourRightAngles(x)
F1: Square(q1)
F2: FOR ALL x, Square(x) => Rectangle(x)
```

The proof is:

1. Square(q1), by F1.
2. Rectangle(q1), by F2 and modus ponens.
3. FourRightAngles(q1), by R1 and modus ponens.

The conclusion is deductively entailed relative to the supplied definitions and premises. It is not a statistical prediction. If the classification of q1 is uncertain, the proof is conditional on that classification; the engine MUST NOT report unconditional certainty about the real object.

### Digital record

```yaml
rule_id: R1
version: 1
source_predicate: Rectangle
operation_type: logical_implication
target_predicate: FourRightAngles
quantifier: universal
scope: euclidean_geometry
premise_refs: [DEF-RECTANGLE-v1]
```

Expected output:

```yaml
query: FourRightAngles(q1)
status: entailed
proof_refs: [F1, F2, R1]
confidence_kind: deductive_relative_to_premises
residuals: []
```

## 5. Family Tree edge semantics

| Edge type | Example | Inheritance permission |
|---|---|---|
| subsumes | Square is a Rectangle | Strict, subject to rule scope |
| instance_of | q1 is a Square | Strict if membership established |
| structurally_similar | Route B resembles Route A | Candidate transfer only |
| context_associated | Dense stops associated with consolidation | Discovery only |
| part_of | Wheel is part of vehicle | No general predicate inheritance |

Edges MUST carry a perspective and definition version. A path mixing edge types MUST NOT silently become a deductive path. Multiple inheritance is permitted if all proof edges are valid; inconsistent premises MUST trigger a conflict review rather than arbitrary conclusions.

## 6. Lab B — Conditional rule inheritance

Use a synthetic vehicle ontology:

```text
Vehicle
└── SchoolBus
    └── SmallSchoolBus
```

Define an illustrative operational policy, not a universal physical law:

`SchoolBus(x) AND AvailableCapacity(x) >= 4 AND RouteCompatible(x,g) => EligibleForAssignment(x,g)`.

Assume all other required policy constraints are included in RouteCompatible for this toy lab.

| Instance | Capacity | Route compatible | Expected result |
|---|---:|---|---|
| b1 | 6 | true | entailed eligibility |
| b2 | 2 | true | rule not applicable |
| b3 | 6 | unknown | unresolved |
| b4 | 6 | false | rule not applicable |

All four are established SmallSchoolBus instances. Inheriting the source class does not establish the other premises. Failure of a sufficient condition does not prove ineligibility under every possible policy.

For b3, record `R-ROUTE-COMPATIBILITY` and relay a query to the appropriate routing or validation unit. Unknown MUST remain distinct from false.

## 7. Lab C — Default rules and exception isolation

Consider the familiar default `Bird(x) normally implies CanFly(x)`. This is a defeasible rule, not a universal implication.

```text
Bird
├── Sparrow
└── Penguin
```

For an established penguin instance p1, the default is defeated by applicable evidence of flightlessness. For an established sparrow s1, the default may yield a provisional expectation, but injury, age, and individual conditions may still matter.

The engine MUST distinguish:

- strict taxonomic membership;
- defeasible prediction;
- established individual counterevidence;
- unresolved exception conditions.

A strict universal claim that all birds fly would be falsified by a verified flightless bird. The default rule instead requires an explicit exception policy. A CDE refinement might propose a narrower source predicate or additional conditions, but MUST NOT erase the original counterexample or define exceptions solely to inflate a score.

## 8. Lab D — From inheritance to provisional transfer

A validated scheduling method M consolidates nearby stops on a source route. A target route has a similar stop distribution but different vehicle capacity. Similarity is not subsumption and the method's success does not follow deductively.

Synthetic inputs:

| Attribute | Source | Target |
|---|---:|---:|
| Stops | 8 | 8 |
| Students | 12 | 12 |
| Available seats | 16 | 10 |
| Maximum allowed ride time | 40 min | 40 min |

Direct imitation of a single-vehicle consolidation is infeasible on the target because 12 students exceed 10 seats. The capacity constraint is a hard gate, regardless of similarity score.

A candidate repair is `M_target = M_source + Delta_capacity_partition`, partitioning students across two feasible vehicle assignments. The existence of two vehicles, route compatibility, and ride-time feasibility must be verified separately.

```yaml
proposal_id: PT-001
source_method_ref: M-v1
target_state_ref: RouteTarget-v1
operation_type: provisional_method_transfer
status: provisional
residuals:
  - id: R-CAPACITY
    status: localized
  - id: R-VEHICLE-AVAILABILITY
    status: open
  - id: R-RIDE-TIME
    status: open
execution_authorization: none
validation_plan_ref: VP-001
```

## 9. Controlled validation plan

VP-001 is a proposed simulation experiment under SPEC-005:

1. Freeze source and target inputs, method versions, constraints, and baseline.
2. Verify vehicle availability and capacity before execution.
3. Compare direct imitation, a feasible baseline, and the repaired method using the same target instances.
4. Measure vehicle count, maximum ride time, constraint violations, and computation cost.
5. Preserve failures and unknown outcomes; do not discard difficult instances.
6. Register results in Validation SOS and Transfer SOS with separate evidence references.
7. Relay any newly localized residual to the method proposal unit.

No real student transportation is authorized by this lab. Simulation success does not establish real-world safety or general validity.

## 10. Candidate algorithm

```python
def evaluate(rule, instance, graph, context):
    if not graph.scope_matches(rule, context):
        return result('out_of_scope')
    path = graph.find_typed_membership_path(instance, rule.source)
    if path is None:
        return result('unresolved_membership')
    if not path.is_verified_subsumption():
        return result('provisional_transfer_candidate',
                      residuals=['verify_applicability'])
    premises = evaluate_premises(rule, instance, context)
    if premises.has_conflict():
        return result('conflict_review')
    if premises.has_false():
        return result('rule_not_applicable')
    if premises.has_unknown():
        return result('unresolved', residuals=premises.unknown_refs())
    if rule.kind == 'strict_implication':
        return result('entailed', proof=path.refs + premises.refs + [rule.ref])
    if rule.kind == 'defeasible_default':
        return evaluate_default_with_exceptions(rule, instance, context)
    return result('validation_required')
```

This pseudocode is illustrative. It assumes a typed graph, a sound premise evaluator, explicit conflict handling, and versioned provenance. It is not a complete theorem prover or runtime implementation.

## 11. Confidence and governance

Deductive validity, premise reliability, empirical confidence, transfer confidence, utilization readiness, and maturity are different attributes. A strict proof does not need an empirical flow score to establish logical entailment. A directional flow score cannot substitute for a missing logical premise.

For approximate transfer, use SPEC-004 confidence review and SPEC-006 proposal validation. No numerical threshold alone grants execution authority. Unresolved hard constraints block execution even if the candidate has high similarity or LLM judgment scores.

## 12. LLM-assisted evaluation

An LLM may suggest missing predicates, alternative definitions, hidden conditions, exception candidates, or a Delta method. Its suggestions are interpretation objects, not new observations or proof premises. SI checks typed edges and constraints; CDE governs changes to the ontology and rule graph. A verified contradiction MUST remain visible even when an LLM judges the original rule plausible.

## 13. Expected conformance cases

| ID | Test | Expected outcome |
|---|---|---|
| EX001-T01 | Square inherits rectangle rule | Entailed with proof |
| EX001-T02 | Membership unknown | Unresolved |
| EX001-T03 | Similarity edge substituted for subsumption | No strict entailment |
| EX001-T04 | b1 meets all conditions | Entailed eligibility |
| EX001-T05 | b2 lacks capacity | Rule not applicable |
| EX001-T06 | b3 has unknown route compatibility | Explicit residual |
| EX001-T07 | Penguin defeats bird default | Default defeated |
| EX001-T08 | Conflicting strict premises | Conflict review |
| EX001-T09 | Target route exceeds capacity | Execution blocked |
| EX001-T10 | Repaired method proposed | Provisional, not mature |
| EX001-T11 | Definition version changes | Dependent proof review |
| EX001-T12 | LLM suggests unverified premise | No evidence promotion |

These are expected results, not executed test reports.

## 14. MVP comparison and falsification

Compare an untyped inheritance baseline with the typed shared-kernel implementation on the same labeled cases. Optionally compare a conventional rule engine plus a separate transfer module to assess whether shared infrastructure reduces duplication without degrading correctness.

Measure false entailments, missed valid entailments, exception leakage, unresolved-condition detection, provenance completeness, implementation complexity, and runtime cost. The shared-kernel hypothesis is weakened if semantic errors increase, or if integration overhead outweighs reusable functionality. A small deterministic lab establishes conformance only, not broad superiority.

## 15. Relay opportunities

- **Rule SOS:** preserve verified membership and rule evidence without counting derived conclusions as independent observations.
- **IBMT:** receive structurally similar targets and explicit transfer residuals.
- **AQSI:** generate questions about missing premises and exception boundaries.
- **ARM-CIT:** design controlled experiments for empirical applicability questions, not to replace formal proof.
- **DGML-IFL:** propose, implement, validate, and refine Delta methods.
- **CDE:** version definitions and invalidate dependent conclusions when premises change.

## 16. Related repository material

- [GRMI-002 — A Shared Digital Kernel for Transfer and Syllogistic Inference](../papers/GRMI-002-A-Shared-Digital-Kernel-for-Transfer-and-Syllogistic-Inference.md)
- [SPEC-001 — Digital Inference and Transfer Kernel](../specs/SPEC-001-Digital-Inference-and-Transfer-Kernel.md)
- [SPEC-004 — Growing Rule Confidence Contract](../specs/SPEC-004-Growing-Rule-Confidence-Contract.md)
- [SPEC-005 — Controlled Imitation and Transfer Experiment](../specs/SPEC-005-Controlled-Imitation-and-Transfer-Experiment.md)
- [SPEC-006 — Provisional Method Proposal and Validation](../specs/SPEC-006-Provisional-Method-Proposal-and-Validation.md)
- [EX-002 — Transfer SOS versus Rule SOS](EX-002-Transfer-SOS-versus-Rule-SOS.md)

Links follow the planned repository layout; schema labels in this lab are illustrative and require integration review against the canonical specifications.

## 17. Closing principle

> Inherit what is logically entailed. Transfer what is structurally promising. Preserve what remains unknown. Validate what must grow.

**From using mature intelligence to cultivating growing intelligence.**
