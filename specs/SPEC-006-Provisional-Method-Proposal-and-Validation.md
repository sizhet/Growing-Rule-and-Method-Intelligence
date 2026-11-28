# SPEC-006 — Provisional Method Proposal and Validation

**Project:** Growing Rule and Method Intelligence (GRMI)  
**Version:** v0.1.0  
**Authors:** Sizhe Tan & GPT-Obot  
**Status:** Proposed engineering specification; implementation and conformance testing pending  
**License:** Apache-2.0

## 1. Purpose

This specification defines the contract by which a Method Proposal Brain Unit may generate, evaluate, relay, and progressively mature a method that is not yet fully validated. It connects the digital kernel, Rule SOS, confidence governance, controlled transfer experiments, and DGML-IFL (Dynamic and Growing Method Learning through Iterative Falsification and Localization).

The central principle is that a promising method need not be mature before it becomes useful, but its utilization MUST remain bounded by an explicit authorization and validation contract. A proposal is a learning object, not an assertion of correctness.

The terms MUST, SHOULD, and MAY express mandatory, recommended, and optional requirements within this proposed specification. They do not imply that an implementation already conforms.

## 2. Scope and dependencies

This specification covers proposal generation, applicability assessment, confidence evaluation, relay, controlled execution, independent validation, residual localization, and lifecycle transitions. It does not prescribe a universal method representation, a particular LLM, or a universal confidence threshold.

Dependencies:

- [SPEC-001 — Digital Inference and Transfer Kernel](SPEC-001-Digital-Inference-and-Transfer-Kernel.md)
- [SPEC-002 — Rule SOS and Evidence Calling Graph](SPEC-002-Rule-SOS-and-Evidence-Calling-Graph.md)
- [SPEC-003 — Directional Flow and Vote Scoring](SPEC-003-Directional-Flow-and-Vote-Scoring.md)
- [SPEC-004 — Growing Rule Confidence Contract](SPEC-004-Growing-Rule-Confidence-Contract.md)
- [SPEC-005 — Controlled Imitation and Transfer Experiment](SPEC-005-Controlled-Imitation-and-Transfer-Experiment.md)
- [SPEC-007 — LLM-Assisted Delta Evaluation](SPEC-007-LLM-Assisted-Delta-Evaluation.md)
- [SPEC-008 — Growing Intelligence Lifecycle and Relay](SPEC-008-Growing-Intelligence-Lifecycle-and-Relay.md)

## 3. Method Proposal Brain Unit boundary

The proposal unit MUST identify the target problem, candidate method, applicability assumptions, known evidence, unresolved residuals, and a feasible validation route. It MUST NOT silently claim that downstream implementation or validation has been completed.

A downstream unit MAY reject a proposal, request clarification, implement a bounded experiment, or propose a revised method. It MUST return an addressable outcome, including failures and inconclusive results. The proposal unit remains responsible for the integrity of its proposal; the receiving unit is responsible for its authorized execution.

The six-unit organization below is a candidate functional decomposition, not a requirement for six independent processes.

| Brain Unit | Responsibility | Relay output |
|---|---|---|
| Method Repository | Retrieve versioned methods and evidence | Candidate source references |
| Problem Slicing | Identify task structure and constraints | Target slice and residuals |
| Method Proposal | Generate and assess candidates | Provisional proposal |
| Engineering Implementation | Implement authorized actions | Execution trace and artifacts |
| Validation and Archiving | Assess outcomes against frozen criteria | Validation record |
| Falsification and Iteration | Localize failures and propose repair | Residual and constrained delta |

Question generation and on-demand Servo retrieval MAY operate asynchronously across these units. No asynchronous worker may bypass authorization or alter frozen validation criteria.

## 4. Digital method representation

A method proposal is represented conceptually as:

`P = <S, O, T, E, C, R, V, G>`

where S is the source context, O the proposed operation or action graph, T the target context and expected outcomes, E evidence references, C confidence assessments, R residuals, V the validation contract, and G governance constraints.

Each proposal MUST have a stable identifier and immutable version. A revision MUST reference its parent version and identify changed assumptions, operations, dependencies, or scope. An operation MUST declare its inputs, outputs, preconditions, postconditions, side effects, and execution constraints to the extent required by its risk class. Unknown fields MUST be represented explicitly rather than fabricated.

## 5. Constrained method generation grammar

The initial generation grammar SHOULD restrict the search space to interpretable transformations:

| Form | Interpretation |
|---|---|
| `m + Δ` | Adapt an existing method |
| `m1 + m2 + Δ` | Compose compatible methods |
| `m -> mPlus + Δ` | Refine or extend a method through a typed transformation |
| `Compose(g1, ..., gn)` | Compose multiple governed transformations |

The plus symbol denotes a structural composition or patch, not numerical addition. Every delta MUST specify its target, preconditions, intended effect, and dependencies. Composition MUST check interface compatibility, ordering, resource constraints, and conflicting side effects. A candidate that fails these checks MAY be retained for discovery but MUST NOT execute.

LLM-generated methods MAY enter the same grammar as candidates. Their origin MUST be recorded. Novelty is not evidence of correctness.

## 6. Proposal contract

The following YAML is an illustrative candidate interface. Identifiers and scores are synthetic; cross-spec field naming remains subject to integration review.

```yaml
proposal_id: MP-001
version: 1
parent_version: null
status: provisional
source_method_refs: [routing-greedy-v1]
target_slice_ref: school-routing-synthetic-01
operation:
  grammar: adapt
  delta_ref: add-capacity-and-ride-time-check
  action_graph_ref: AG-001
  preconditions: [synthetic_inputs_available]
  expected_outcome: reduce_vehicle_count_without_constraint_violation
evidence_refs: [EV-source-001]
confidence:
  epistemic: {score: 0.78, kind: heuristic}
  transfer: {score: 0.70, kind: heuristic}
  utilization_readiness: review_required
  maturity_status: provisional
  evidence_coverage: 0.60
  scoring_policy_ref: CSP-001-v1
residuals:
  - id: R-001
    description: ride-time impact in sparse districts unknown
    severity: material
    owner: validation-unit
    next_action: controlled_boundary_probe
validation_contract_ref: VC-001-v1
utilization_contract_ref: UC-001-v1
provenance:
  generator: method-proposal-unit
  llm_assisted: true
  source_snapshot_ref: SNAP-001
```

The proposal MUST resolve references before authorization. Missing critical evidence or an unknown hard constraint MUST block execution. A proposal MAY exist without execution authorization.

## 7. Confidence Scoring Tree

A proposal SHOULD expose separate branches for source-method validity, target applicability, structural compatibility, evidence quality and independence, counterevidence, scope coverage, implementation feasibility, and validation readiness. Directional flow from SPEC-003 MAY contribute to discovery or applicability assessment, but MUST NOT be interpreted as a probability of method success.

Each branch MUST record its semantic type, evidence references, evaluator version, uncertainty, and residuals. Unknown evidence MUST NOT be converted into positive evidence. If weighted aggregation is used, weights and missing-value handling MUST be versioned. Coverage MUST be reported separately from aggregate score. Hard gates MUST be evaluated independently and MUST NOT be compensated by high scores elsewhere.

LLM judgments MUST remain distinguishable from measured evidence. Disagreement between aligned digital and LLM evaluations SHOULD create a localization residual rather than trigger automatic averaging. Unaligned scores MUST NOT be subtracted as though they shared a scale.

## 8. Dual-threshold governance

A policy MAY define utilization review threshold Tu and maturity review threshold Tm, with 0 <= Tu < Tm <= 1 for a normalized heuristic score. Below Tu, a proposal remains discovery-only. Between Tu and Tm, it MAY enter provisional utilization review. At or above Tm, it MAY enter maturity review.

Threshold crossing MUST NOT grant execution authorization or establish maturity. Utilization requires target-specific readiness, hard-gate satisfaction, budget and risk approval. Maturity requires independent validation under a declared scope. Competitive urgency MAY affect the cost of waiting, but MUST NOT inflate epistemic confidence.

## 9. Provisional utilization contract

The authorization MUST bind the exact proposal version, target scope, allowed actions, environment, resource limits, risk limits, monitoring, stopping conditions, expiry, and responsible authority. A bounded simulation or sandbox SHOULD be the default for the initial MVP.

```yaml
contract_id: UC-001-v1
proposal_ref: MP-001@1
environment: synthetic_sandbox
allowed_actions: [simulate, evaluate]
prohibited_actions: [live_dispatch, external_side_effects]
max_trials: 20
max_runtime_seconds: 120
stop_on: [hard_constraint_violation, budget_exhausted]
rollback: discard_candidate_state
expires_at: '2026-12-31T00:00:00Z'
authorization_status: pending
```

A pending contract MUST NOT execute. The executor MUST enforce budgets at runtime, not merely report them afterward. An irreversible action without an approved containment strategy MUST be rejected in the MVP.

## 10. Validation contract

Validation MUST define the question, target population, baseline, outcome metrics, hard constraints, success criteria, test split or replication protocol, evidence capture, and decision authority before execution. Criteria changes MUST create a new version and MUST NOT retroactively convert a failed test into a pass.

```yaml
contract_id: VC-001-v1
proposal_ref: MP-001@1
baseline_ref: routing-greedy-v1
primary_metric: vehicle_count
hard_constraints: [capacity, maximum_ride_time, complete_assignment]
comparison: paired_same_instance
holdout_required_for_promotion: true
outcome_states: [pass, fail, inconclusive, aborted]
validator_role: independent_validation_unit
```

Independence requires evidence and evaluation procedures not controlled solely by the proposal generator. Merely invoking a second LLM does not establish independence. Simulation evidence MUST remain labeled as simulation evidence. A successful local test MUST NOT establish universal applicability.

## 11. Residual-first relay

A residual MUST carry an identifier, affected proposal version, location in the method or action graph, observed discrepancy, severity, evidence references, owner, and proposed next action. Unknown cause MUST remain unknown until supported.

The receiving unit MUST acknowledge the relay, reject it with reasons, or request missing information. A relay MUST NOT be treated as completed validation. Duplicate delivery SHOULD be idempotent. An unresolved material residual MUST block maturity when it affects the declared scope.

ARM-CIT MAY use a provisional method to design informative transfer experiments for a partner Rule SOS. The resulting observations MUST be recorded independently of the method's expected outcome. This implements Active Partner Intelligence Maturation without allowing mutual endorsement to substitute for evidence.

## 12. Lifecycle and CDE governance

```mermaid
stateDiagram-v2
    [*] --> Discovery
    Discovery --> Provisional: proposal review
    Provisional --> Authorized: utilization gates pass
    Authorized --> Evaluated: bounded execution and validation
    Evaluated --> Mature: independent maturity review passes
    Evaluated --> Provisional: new version with residual repair
    Evaluated --> Suspended: material failure
    Mature --> Suspended: dependency invalidation
    Suspended --> Provisional: revised version
    Suspended --> Retired: retirement decision
```

States are conceptual and MUST be reconciled with SPEC-008 before implementation. Authorization is version-specific and expires independently of maturity. CDE updates MUST be atomic, auditable, and reversible where technically feasible. Rollback MUST preserve observations, validation failures, and version history. A dependency change MUST trigger review of affected proposals; stale authorization MUST NOT be inherited automatically.

## 13. Candidate service interfaces

| Service | Input | Output |
|---|---|---|
| retrieve_methods | target slice, perspective | source candidates |
| generate_proposal | sources, grammar, constraints | versioned proposal |
| evaluate_proposal | proposal, evidence snapshot | typed scores and residuals |
| review_utilization | proposal, policy, contract | authorization or rejection |
| relay_proposal | version, receiver, contract | acknowledgment or rejection |
| execute_bounded | authorized proposal | trace and observations |
| validate_outcome | frozen criteria, observations | validation record |
| evolve_method | version, validation, residual | new version or lifecycle decision |

Errors MUST be typed, including invalid reference, incompatible composition, missing evidence, policy denial, expired authorization, budget exhausted, validation inconclusive, and version conflict. Errors MUST NOT be reported as successful execution.

## 14. Reference algorithm (pseudocode)

```text
propose_and_learn(task, policy):
    slice = localize(task)
    sources = retrieve_methods(slice)
    for candidate in bounded_generate(sources, policy.grammar):
        p = register_version(candidate, slice)
        assessment = evaluate_proposal(p, frozen_evidence_snapshot())
        preserve(assessment)
        if not eligible_for_utilization_review(assessment, policy):
            relay_residuals(p, assessment)
            continue
        vc = freeze_validation_contract(p)
        uc = review_utilization(p, policy, vc)
        if not uc.authorized:
            preserve_denial(p, uc)
            continue
        outcome = execute_bounded(p, uc)
        preserve_raw_observations(outcome)
        result = independent_validate(outcome, vc)
        preserve(result)
        residuals = localize_discrepancies(p, result)
        if maturity_review_passes(p, result, residuals, policy):
            promote_with_scope(p, result)
        else:
            relay_residuals(p, residuals)
            propose_constrained_delta_or_suspend(p, residuals)
```

All loops MUST have finite budgets. The pseudocode is a design sketch, not an executable reference implementation.

## 15. Bottom-up synthetic routing example

A source greedy routing method uses 10 vehicles on a synthetic target instance. A provisional adaptation attempts to merge routes. The frozen maximum ride-time constraint is 45 minutes, with complete assignment and capacity compliance required.

| Candidate | Vehicles | Maximum ride time | Result |
|---|---:|---:|---|
| Baseline | 10 | 40 min | feasible |
| Merge-only v1 | 8 | 54 min | fail |
| Merge plus ride-time guard v2 | 9 | 44 min | local pass |

These are constructed values, not measured results. The v1 failure MUST be retained even though vehicle count improved. Its residual localizes the missing ride-time guard. The v2 local pass justifies further validation, not maturity. Held-out instances SHOULD vary geography, demand, capacity, and time constraints. If the method is later used to test a rule about route merging, the validation evidence MUST distinguish the effect of merging from the effect of the added guard.

## 16. Evaluation Method Learning

The evaluation procedure itself MAY become a method-learning object. An Evaluation Method SOS SHOULD record scene, evaluator version, evaluation operation, independent outcome, cost, and failure residuals. LLM-assisted evaluation methods MAY be converted into reusable digital plugins only after appropriate validation. A learned evaluator MUST NOT validate itself solely using labels it generated.

## 17. Conformance tests

The following tests are proposed acceptance cases, not executed results.

| ID | Input or condition | Required behavior |
|---|---|---|
| C01 | Missing proposal ID | Reject registration |
| C02 | Unknown source version | Block authorization |
| C03 | Incompatible method composition | Reject execution |
| C04 | Missing critical precondition | Discovery only |
| C05 | Unknown scoring branch | Preserve unknown and coverage |
| C06 | High flow score only | No maturity promotion |
| C07 | High aggregate with failed hard gate | Deny utilization |
| C08 | Score between thresholds | Review eligibility only |
| C09 | Score above maturity threshold without validation | No promotion |
| C10 | Pending authorization | No execution |
| C11 | Expired or mismatched version authorization | Reject execution |
| C12 | Runtime budget exhausted | Stop and record partial trace |
| C13 | Hard constraint violation | Stop and preserve failure |
| C14 | Criteria changed after outcome | Require new contract; retain original result |
| C15 | LLM-only self-endorsement | Reject independent-validation claim |
| C16 | Simulation success | Label simulation scope |
| C17 | Duplicate relay | No duplicate execution |
| C18 | Concurrent version conflict | Reject stale update |
| C19 | Dependency invalidated | Suspend affected authorization pending review |
| C20 | CDE rollback | Restore prior graph state; retain evidence history |

## 18. MVP and comparative validation

The first implementation SHOULD use a small versioned method repository, deterministic candidate grammar, synthetic routing instances, explicit constraints, a simple scoring policy, and an independent deterministic validator. LLM integration SHOULD be optional so that the digital baseline remains reproducible.

Compare mature-only reuse, confidence-governed provisional utilization, and ungoverned early utilization in simulation under identical task sequences and budgets. A fourth ablation MAY remove residual-driven repair while retaining governance. Measure cumulative feasible utility, constraint violations, time to first feasible solution, validation cost, number of experiments, residual resolution rate, and held-out generalization. Report uncertainty across seeds and instance families. Do not tune thresholds on the held-out test set.

A negative result is informative: if governed early utilization fails to improve feasible utility or learning efficiency at matched risk and cost, the proposed comparative advantage is not supported in that setting.

## 19. Open residuals and relay

Open research questions include grammar expressiveness versus search cost, calibration of heterogeneous scores, optimal experiment selection, independence under shared model ancestry, cross-perspective method identity, non-reversible operations, asynchronous relay scheduling, and dependency invalidation at scale. These are not resolved by this specification.

Related texts: [GRMI-009](../papers/GRMI-009-Growing-Method-Learning-and-Provisional-Method-Proposals.md), [GRMI-012](../papers/GRMI-012-Engineering-Growing-Intelligence-under-Confidence-Governance.md), [EX-006](../examples/EX-006-Provisional-Method-Learning-under-Competition.md), [EX-008](../examples/EX-008-Integrated-Growing-Rule-and-Method-Learning-Loop.md), and [EXT-005](../extensions/EXT-005-Learning-the-Methods-of-Evaluation.md). Some linked documents are planned. Cross-spec schema harmonization and implementation remain pending.

## 20. Closing principle

> Propose what is promising. Relay what is governable. Preserve what fails. Learn the missing method. Promote only what survives independent validation.

**From using mature intelligence to cultivating growing intelligence.**
