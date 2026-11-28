# SPEC-001 — Digital Inference and Transfer Kernel

**Project:** Growing Rule and Method Intelligence (GRMI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Draft normative specification; implementation and conformance results pending  
**License:** Apache-2.0

## 1. Purpose and scope

This specification defines a shared digital kernel for strict inference, equivalent operation reuse, approximate transfer, and growing provisional transfer. Its purpose is to reuse computational structure without conflating the semantics of proof, observation, prediction, and experimental validation.

The kernel is a candidate engineering realization of [GRMI-002](../papers/GRMI-002-A-Shared-Digital-Kernel-for-Transfer-and-Syllogistic-Inference.md). It supplies typed objects and contracts to the Rule SOS, Transfer SOS, and method-learning services. It does not prescribe a universal ontology, prove the correctness of arbitrary methods, or establish a calibrated confidence model.

MUST, MUST NOT, SHOULD, and MAY express requirements, prohibitions, recommendations, and permitted choices within this draft. Conformance means satisfying the specified behavior, not establishing empirical superiority.

## 2. Shared representation, distinct semantics

The common representation is a state–operation–state triple:

```text
<S, O, T>
```

S is the source state or predicate, O is a typed operation or inference relation, and T is the target state or predicate. A reusable intelligence unit extends this triple with evidence, confidence, residuals, and validation metadata:

```text
IU = <S, O, T, E, C, R, V>
```

The tuple MUST carry a mode discriminator. A logical implication is not automatically an executable state transformation. A successful transformation is not automatically a universally valid implication. A predicted target is not an observed target.

| Mode | Admission basis | Permitted result |
|---|---|---|
| STRICT_INFERENCE | Verified premises and applicable strict rule | Entailed conclusion within the declared logic |
| EQUIVALENT_REUSE | Validated equivalence under relevant invariants | Reuse under the equivalence contract |
| APPROXIMATE_TRANSFER | Partial correspondence and bounded mismatch | Candidate target or experimental result |
| PROVISIONAL_TRANSFER | Incomplete applicability with explicit residual and utilization contract | Governed trial, never automatic promotion |

Mode conversion MUST be explicit and justified. A confidence score MUST NOT convert an empirical rule into a strict logical rule.

## 3. Canonical objects

The following schemas are illustrative YAML serializations of normative logical fields. Implementations MAY choose other encodings while preserving semantics.

### 3.1 State reference

```yaml
state_id: state-001
revision: 1
kind: instance # instance | predicate | class | snapshot
schema_ref: routing-state-v1
perspective_ref: vehicle-routing
subject_ref: synthetic-fleet-01
context_ref: scenario-01
attributes:
  capacity: 8
  demand: 6
provenance_refs: [obs-001]
```

State identity MUST include revision and schema. Missing attributes MUST remain distinguishable from false, zero, and not applicable. Perspective, context, and subject references MUST be available when relevant to applicability. An implementation MUST NOT merge states solely because their labels or embeddings are similar.

### 3.2 Operation reference

```yaml
operation_id: op-001
revision: 1
kind: transformation # transformation | implication | equivalence
input_schema_ref: routing-state-v1
output_schema_ref: routing-result-v1
precondition_ref: capacity-and-time-check-v1
postcondition_ref: feasible-route-v1
invariant_refs: [capacity-limit, service-window]
implementation_ref: sandbox-route-merge-v1
side_effect_class: sandbox_only
```

An implication MAY omit an executable implementation reference. A transformation MUST declare its execution mechanism, preconditions, postconditions, and side-effect policy. Unknown preconditions MUST NOT be silently interpreted as satisfied.

### 3.3 Intelligence unit

```yaml
unit_id: iu-001
revision: 1
mode: PROVISIONAL_TRANSFER
source_ref: state-001@1
operation_ref: op-001@1
target_ref: target-prediction-001@1
target_role: predicted
applicability_contract_ref: ac-001@1
evidence_refs: [ev-001]
confidence_ref: score-001@1
residual_refs: [res-001]
validation_ref: val-plan-001@1
lifecycle_status: provisional
```

Target roles MUST distinguish entailed, predicted, and observed values. An observed outcome MUST be recorded separately from its prediction. References MUST resolve to immutable revisions or equivalent reproducible snapshots.

## 4. State Family Tree and perspective indexing

A State Family Tree is a perspective-specific organization of states or predicates. The kernel MAY implement it as a tree, DAG, or indexed relation graph. Multiple parents are permitted when their semantics are explicit.

Supported relation types include:

- `INSTANCE_OF`: membership in a declared class.
- `SUBSUMED_BY`: predicate inclusion in a declared logic.
- `EQUIVALENT_UNDER`: equivalence restricted to an invariant set and context.
- `SIMILAR_UNDER`: approximate correspondence under a declared metric.
- `RELATED_TO`: association without an inference guarantee.

Only verified membership and subsumption relations MAY support strict inheritance. Similarity and association MUST NOT be substituted for inclusion. Equivalence MUST NOT be treated as global if its contract is local.

A family traversal MUST be cycle-safe. Equivalence cycles MAY be represented as equivalence classes; inconsistent strict subsumption or unresolved cyclic definitions MUST be reported rather than used as proof. Search limits and incomplete traversal MUST be visible in the result.

## 5. Strict digital inference

For predicates A and B, a verified rule and membership fact support the following inference:

```text
forall x: A(x) -> B(x)
A(a)
---------------------
B(a)
```

A subclass A' may inherit the implication when A' is verified to be included in A and all contextual conditions hold. The kernel MUST check the rule revision, premise provenance, variable bindings, applicable logic, and scope. A proof trace MUST reference each premise and inference step.

Default rules, exceptions, probabilistic associations, and observed transitions MUST NOT enter this mode as unconditional implications. A contradiction MUST trigger the declared logic's conflict policy; the MVP MUST return a conflict status rather than silently choosing a premise.

Example: all objects satisfying `even_integer(x)` satisfy `integer(x)`; verified membership of 8 in the first predicate permits the conclusion. By contrast, a typical bird's ability to fly does not justify a strict conclusion for every bird.

## 6. Equivalent reuse and approximate transfer

For source state S, source method M, and target state S', equivalent reuse requires a correspondence preserving every invariant relevant to M. The mapping may be expressed as input and output adapters with an explicit operation compatibility contract.

A useful candidate relation is:

```text
M_target = Adapt(M_source, Delta_M)
```

`Adapt` is an operation over method structure, not necessarily numerical addition. Delta_M MAY contain parameter changes, additional guards, replaced steps, or new validation procedures.

Equivalent reuse MUST verify the required correspondence before execution. Approximate transfer MUST identify known mismatches and unknown applicability dimensions. A successful source execution does not establish target validity.

## 7. Applicability contract

```yaml
contract_id: ac-001
revision: 1
source_ref: state-001@1
target_state_ref: state-002@1
operation_ref: op-001@1
mode: PROVISIONAL_TRANSFER
scope_ref: synthetic-routing-lab-v1
required_invariants: [capacity-limit, service-window]
checks:
  capacity-limit: pass
  service-window: unknown
residual_refs: [res-service-window]
allowed_execution: sandbox_only
validation_plan_ref: val-plan-001@1
risk_budget_ref: budget-001@1
stop_condition_refs: [hard-constraint-violation, budget-exhausted]
expiry_condition: scenario-or-operation-revision-changed
```

Check values MUST distinguish `pass`, `fail`, `unknown`, and `not_applicable`. Not applicable requires justification. A failed mandatory invariant MUST block execution. An unknown mandatory safety invariant MUST block consequential execution; a separately authorized isolated simulation MAY investigate it without exposing real subjects or assets.

The contract MUST identify scope, allowed execution, validation, stopping conditions, and unresolved residuals. Expired or stale contracts MUST be reevaluated. The kernel MUST NOT grant itself permission to enlarge scope or risk budgets.

## 8. Evidence and confidence semantics

Evidence records MUST preserve origin, observation identity, subject, context, time where relevant, and interpretation revision. Derived claims MUST reference their supporting records. Repeated processing of one observation MUST NOT count as independent evidence.

Confidence metadata SHOULD distinguish:

| Field | Meaning |
|---|---|
| epistemic_confidence | Support for a source claim or rule |
| transfer_confidence | Support for applicability to the target |
| utilization_readiness | Whether the proposed use is admissible under governance |
| maturity_status | Lifecycle status under validation criteria |

Scores MUST declare their scale, method revision, and evidence basis. Uncalibrated scores MUST NOT be described as probabilities. Missing scores MUST remain unknown. Strict proof status is separate from empirical confidence. The detailed confidence contract belongs to [SPEC-004](SPEC-004-Growing-Rule-Confidence-Contract.md).

## 9. Residual contract

A residual is an addressable discrepancy or unresolved condition, not merely a low aggregate score.

```yaml
residual_id: res-service-window
kind: applicability_unknown
location_ref: ac-001@1/checks/service-window
expected: verified_service_window_feasibility
observed: unknown
status: open
next_action: sandbox_feasibility_probe
```

Residuals MUST retain their location and relationship to the affected unit revision. Resolution MUST cite evidence or a justified structural correction. A failed transfer MAY yield a valuable residual even when it yields no reusable method.

## 10. Kernel interfaces

| Interface | Required behavior |
|---|---|
| `resolve_state(ref)` | Return exact state revision or explicit unresolved status |
| `retrieve_candidates(query, perspective, budget)` | Return typed candidates and search completeness metadata |
| `assess_applicability(candidate, target)` | Return contract, checks, and residuals |
| `infer(unit, premises)` | Return proof trace or non-success status |
| `propose_transfer(unit, target)` | Return candidate method and predicted outcome |
| `execute_trial(proposal, authorization)` | Execute only within an admissible contract |
| `validate(trial, plan)` | Return observed outcome, checks, evidence, and residuals |
| `relay(result, destination)` | Deliver typed result without changing its epistemic status |

Every operation MUST return a status and provenance. Suggested statuses are `success`, `candidate`, `blocked`, `unknown`, `conflict`, `invalid`, `budget_exhausted`, and `error`. Success is operation-specific: successful proposal generation does not imply successful validation.

## 11. Reference control flow

```python
def process(request):
    candidate = resolve_candidate(request)
    if not candidate.resolved:
        return unresolved(candidate)
    contract = assess_applicability(candidate, request.target)
    if request.mode == STRICT_INFERENCE:
        return infer_if_verified(candidate, contract, request.premises)
    if contract.has_failed_mandatory_check():
        return blocked(contract.residuals)
    proposal = propose_transfer(candidate, request.target)
    if not request.execution_requested:
        return candidate_result(proposal, contract)
    if not authorized(contract, request.authorization):
        return blocked(contract.residuals)
    trial = execute_bounded(proposal, contract)
    result = validate(trial, contract.validation_plan)
    append_observation(result)
    return relay_for_review(result, contract)
```

This is explanatory pseudocode, not a runnable reference implementation. The execution gate MUST be checked against the actual trial environment, not merely a proposal's claimed permissions. Validation and promotion are distinct operations.

## 12. Bottom-up example: routing method transfer

Consider a synthetic route-merging method that has been validated for a fleet with capacity 8 and demand 6, under a known service-window constraint. A target scenario has capacity 8 and demand 7 but a different service window.

Capacity feasibility alone does not establish route feasibility. The kernel retrieves the source method using a capacity perspective, marks the service-window difference as an open residual, and returns a provisional candidate. An isolated simulation evaluates the unchanged method. If the time window fails, a candidate Delta_M may introduce a time-aware merge guard.

A subsequent simulation may validate that guard for the target scenario. The observed result is recorded in Transfer SOS, while the Rule SOS receives a scoped evidence relay. Neither the source success nor the target success establishes a universal routing rule. All values in this example are synthetic and illustrative.

## 13. SOS and graph integration

Transfer SOS SHOULD record source state, applied operation revision, target context, observed outcome, validation procedure, and residual. Rule SOS SHOULD preserve observational support, counterevidence, unknown outcomes, and interpretation provenance separately.

The shared kernel MAY produce graph-edge proposals but MUST NOT treat a proposed edge as an observed event. Directional flow scores are discovery signals, not proof traces. Graph construction and flow scoring are delegated to [SPEC-002](SPEC-002-Rule-SOS-and-Evidence-Calling-Graph.md) and [SPEC-003](SPEC-003-Directional-Flow-and-Vote-Scoring.md).

## 14. LLM assistance and structural evolution

LLMs MAY suggest candidate state correspondences, missing perspectives, operation adapters, applicability checks, and residuals. Such suggestions MUST be marked as interpretations or hypotheses until validated. LLM judgment MUST NOT fabricate observations, bypass hard constraints, or replace strict proof checking.

Structural changes SHOULD use CDE-style versioned deltas. A change MUST identify affected units and dependent contracts. Invalidated dependencies MUST be reevaluated before reuse. Rollback of a graph interpretation MUST NOT erase historical observations or imply that external side effects have been reversed.

## 15. Conformance test matrix

| ID | Fixture | Expected behavior |
|---|---|---|
| K01 | Verified strict rule and membership | Entailed result with proof trace |
| K02 | Similarity only | Strict inference rejected |
| K03 | Default rule with exception | No unconditional strict conclusion |
| K04 | Verified scoped equivalence | Reuse within scope |
| K05 | Equivalence outside scope | Block or return provisional candidate |
| K06 | Unknown mandatory safety invariant | Consequential execution blocked |
| K07 | Failed mandatory invariant | Execution blocked |
| K08 | Authorized isolated trial | Trial permitted within budget |
| K09 | Trial contradicts prediction | Observation retained; residual opened |
| K10 | Duplicate observation replay | No independent evidence increment |
| K11 | Stale operation revision | Contract reevaluation required |
| K12 | LLM suggests unsupported premise | Hypothesis only; no proof promotion |
| K13 | Family graph cycle or search limit | Termination and explicit status |
| K14 | Missing confidence value | Unknown preserved, not zero or certainty |
| K15 | Successful trial without promotion review | Provisional status retained |
| K16 | Interpretation rollback | Original observations preserved |

The MVP MUST pass all applicable tests before integrated runtime trials. Test fixtures, expected outcomes, actual outcomes, and implementation revision SHOULD be archived. No test in this table is claimed to have been executed.

## 16. Minimal implementation boundary

The first implementation SHOULD use a small deterministic predicate language, a typed state registry, explicit family relations, a pure operation sandbox, an append-only observation ledger, and a simple residual registry. It SHOULD implement strict inference and provisional transfer as separate execution paths sharing the same object model.

LLM assistance, automatic ontology evolution, multi-plane retrieval, distributed execution, and learned scoring MAY be added after baseline conformance. The MVP does not require a universal reasoning engine or autonomous production deployment.

## 17. Open residuals and relay

Open questions include perspective alignment across heterogeneous schemas, scalable equivalence checking, compositional operation adapters, confidence calibration under distribution shift, and efficient invalidation of dependent units. The comparative benefit of a shared kernel versus separate engines remains an empirical question.

Related planned specifications:

- [SPEC-005 — Controlled Imitation and Transfer Experiment](SPEC-005-Controlled-Imitation-and-Transfer-Experiment.md)
- [SPEC-006 — Provisional Method Proposal and Validation](SPEC-006-Provisional-Method-Proposal-and-Validation.md)
- [SPEC-007 — LLM-Assisted Delta Evaluation](SPEC-007-LLM-Assisted-Delta-Evaluation.md)
- [SPEC-008 — Growing Intelligence Lifecycle and Relay](SPEC-008-Growing-Intelligence-Lifecycle-and-Relay.md)
- [EX-001 — Digital Syllogism and Family Tree Inheritance](../examples/EX-001-Digital-Syllogism-and-Family-Tree-Inheritance.md)
- [EX-002 — Transfer SOS versus Rule SOS](../examples/EX-002-Transfer-SOS-versus-Rule-SOS.md)

These relative links refer to the planned GRMI repository structure; companion artifacts may not yet exist.

## 18. Closing engineering principle

**Share the digital kernel. Preserve the semantic contract. Permit bounded growth. Promote only through appropriate validation.**

From using mature intelligence to cultivating growing intelligence.
