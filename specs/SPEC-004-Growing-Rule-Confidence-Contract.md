# SPEC-004 — Growing Rule Confidence Contract

**Research program:** Growing Rule and Method Intelligence (GRMI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; implementation and conformance testing pending  
**License:** Apache-2.0

## 1. Purpose

This specification defines the contract through which an immature rule becomes an addressable, evaluable, provisionally usable and continuously growing intelligence unit. It connects Rule SOS, directional-flow discovery, confidence scoring trees, controlled imitation and transfer, and constrained delta evolution (CDE).

The central requirement is that permission to use a rule MUST NOT imply that the rule has attained maturity. A controlled utilization decision is a scoped authorization, not an epistemic conclusion.

The keywords MUST, MUST NOT, SHOULD and MAY express requirements for a conforming implementation of this proposed specification. They do not imply that an implementation currently exists.

## 2. Scope and dependencies

This contract consumes typed state and operation references from [SPEC-001](SPEC-001-Digital-Inference-and-Transfer-Kernel.md), evidence and graph snapshots from [SPEC-002](SPEC-002-Rule-SOS-and-Evidence-Calling-Graph.md), and directional discovery results from [SPEC-003](SPEC-003-Directional-Flow-and-Vote-Scoring.md).

It provides inputs to controlled experiments, provisional method proposals, LLM-assisted delta evaluation and lifecycle relay, respectively specified in SPEC-005 through SPEC-008. Field names below are proposed local interface names; adapters and cross-specification schema reconciliation are required before implementation.

This specification does not establish a universal confidence formula, a causal discovery theorem, or a domain-independent safety threshold.

## 3. Four independent assessment dimensions

| Dimension | Meaning | Required boundary |
|---|---|---|
| Epistemic confidence | Strength of evidence for a stated rule within its scope | MUST NOT be equated with directional flow or LLM judgment |
| Transfer confidence | Evidence of applicability to a specified target state and operation | MUST be target-specific |
| Utilization readiness | Whether a particular action is authorized under a risk and validation policy | MUST be evaluated for the proposed action |
| Maturity status | Lifecycle classification attained through explicit validation criteria | MUST NOT be inferred from readiness alone |

Confidence values MUST carry a semantic type. A heuristic index, calibrated probability, logical proof status and qualitative judgment MUST NOT be silently substituted for one another. Unknown values MUST remain distinguishable from zero.

## 4. Canonical rule contract

A rule MUST identify its antecedent, consequent, semantics, perspective, scope, version and evidence dependencies. Strict implication, empirical association, temporal transition and causal hypothesis are distinct rule types. Empirical evidence alone MUST NOT promote a causal hypothesis to an established causal claim.

The following YAML is illustrative, not a finalized serialization standard.

```yaml
contract_version: '0.1.0'
rule_id: rule-routing-001
rule_version: 3
rule_type: empirical_conditional
antecedent_ref: state-compatible-route-pair
consequent_ref: outcome-fleet-reduction
scope:
  perspective_ref: school-routing-v1
  population_ref: synthetic-routing-instances
  conditions: [capacity_feasible, time_windows_feasible]
  exclusions: [unverified_accessibility_constraints]
  horizon_ref: evaluation-window-1
evidence:
  graph_snapshot_ref: graph-17
  observation_refs: [obs-batch-12]
  validation_refs: [trial-batch-2]
  provenance_policy_ref: provenance-v1
assessment:
  epistemic:
    kind: heuristic_index
    value: 0.72
    scoring_policy_ref: score-policy-1
  transfer:
    kind: unknown
    value: null
    target_ref: target-route-set-9
  utilization_readiness: pending
  maturity_status: growing
residual_refs: [residual-time-window, residual-target-coverage]
utilization_policy_ref: sandbox-policy-1
validation_policy_ref: validation-policy-1
status: active
```

Every referenced object MUST be resolvable at evaluation time or explicitly marked unavailable. Missing mandatory dependencies MUST prevent authorization. A rule revision MUST preserve the prior version and its evidence references.

## 5. Confidence Scoring Tree

A scoring tree SHOULD preserve the following independently inspectable branches:

| Branch | Representative measure | Typical residual |
|---|---|---|
| Directionality | D1, D2 and flow magnitude | reverse paths, bottlenecks |
| Direct support | eligible supporting observations | insufficient exposure |
| Counterevidence | eligible contradictory observations | unresolved exceptions |
| Evidence quality | provenance, measurement and dependence | duplicate or biased sources |
| Scope coverage | represented strata and target contexts | missing perspectives |
| Path integrity | compatible subjects, time and edge semantics | invalid stitched paths |
| Stability | temporal and cross-context robustness | drift |
| Validation | independent test outcomes | missing or failed trials |

Each branch MUST expose its value or unknown status, semantic type, evidence references, evaluator version, applicable scope and residuals. Directional flow MUST retain both forward and reverse flow magnitudes; reverse flow MUST NOT be counted automatically as direct counterevidence.

An LLM judgment MAY be attached to a branch or propose a new branch. It MUST be typed as judgment, not as a new observation or independent validation result.

## 6. Aggregation and hard gates

A candidate MVP may use a weighted heuristic index over normalized, semantically compatible branches:

$$S = \frac{\sum_{i\in K} w_i s_i}{\sum_{i\in K} w_i},\qquad Q=\frac{\sum_{i\in K}w_i}{\sum_i w_i}.$$

Here K is the set of available compatible branches, weights are nonnegative, and Q reports weighted assessment coverage. If either required denominator is zero, the corresponding result is undefined. Missing branches MUST NOT be silently scored as zero or one. The aggregate MUST be accompanied by coverage, missing branch identifiers and policy version.

This is a proposed heuristic, not a probability estimator. Implementations MUST NOT aggregate incomparable score types without an explicit mapping. Mandatory branches and hard gates MUST remain outside compensatory averaging: strong directionality cannot compensate for missing provenance, a violated safety constraint or an unresolved critical counterexample.

A scoring policy MUST specify normalization, weights, missing-data treatment, mandatory branches, conflict handling and applicability. Changing a policy MUST create a new version and trigger reassessment of affected contracts.

## 7. Dual-threshold governance

For a compatible scalar index, define a provisional consideration threshold T_u and a maturity consideration threshold T_m, with 0 <= T_u <= T_m <= 1. These thresholds are policy-specific and are not universal constants.

| Score condition | Candidate classification |
|---|---|
| Undefined or below T_u | discovery only or further evidence acquisition |
| T_u <= S < T_m | growing provisional candidate |
| S >= T_m | maturity review candidate |

Threshold crossing alone MUST NOT authorize utilization or maturity. Provisional authorization additionally requires a target-specific contract, risk controls and a validation plan. Maturity requires independent validation, adequate coverage and resolution of mandatory residuals. A high score with failed gates MUST remain blocked.

Competitive pressure MAY alter action priority or waiting cost, but MUST NOT inflate epistemic evidence. Threshold changes MUST be logged and justified by the governing policy.

## 8. Provisional utilization contract

A utilization authorization MUST bind a specific rule version to a target, permitted action, execution environment and expiry. It MUST define a risk budget, measurable stop conditions, responsible authority, rollback or containment mechanism and outcome collection plan.

```yaml
authorization_id: auth-019
rule_ref: rule-routing-001@3
target_ref: target-route-set-9
permitted_action: simulate_route_merge
execution_mode: sandbox
max_trials: 20
risk_budget:
  live_dispatch_changes: 0
  compute_seconds: 120
stop_conditions:
  - any_hard_constraint_violation
  - trial_budget_exhausted
  - authorization_expired
rollback: discard_candidate_plan
validation_plan_ref: experiment-019
expires_at: '2026-12-01T00:00:00Z'
```

The date and numerical limits are illustrative. A sandbox authorization MUST NOT be reused for live execution. Missing, expired, revoked or out-of-scope authorization MUST fail closed. Where consequences cannot be bounded or reversed, the policy SHOULD prohibit provisional execution unless a separately approved safety process establishes acceptable containment.

## 9. Evidence and direct votes

A direct-vote evaluator MUST define the eligible exposure population, observation horizon and outcome predicate before counting votes. For known eligible outcomes, let n_plus denote support and n_minus contradiction; n_unknown records unresolved outcomes. The observed support fraction is n_plus/(n_plus+n_minus), undefined when the denominator is zero. Unknown outcomes and total exposure MUST be reported separately.

Repeated observations from one source MUST NOT be presented as independent evidence without a justified dependence model. Discovery and validation evidence MUST be identified separately. A trial used to tune a rule SHOULD NOT also serve as its independent confirmation.

## 10. Residual contract and active maturation

A residual MUST identify the affected rule version, branch, scope, observed discrepancy or missing evidence, severity and next eligible resolution operation. A residual MAY remain open across revisions but MUST retain lineage.

```yaml
residual_id: residual-time-window
rule_ref: rule-routing-001@3
branch: scope_coverage
kind: missing_perspective
severity: material
hypothesis: tight_time_windows_reduce_merge_applicability
next_operation: matched_controlled_transfer
status: open
```

ARM-CIT MAY select a matched transfer experiment to isolate this residual. The experiment MUST define its comparison, controlled dimensions, outcome measure and stopping policy before execution. Results MUST be recorded whether supportive, contradictory or inconclusive. A failed transfer MAY localize an applicability boundary; it MUST NOT be discarded merely because it failed.

## 11. LLM-assisted evaluation

LLM evaluation MAY be invoked on novel, ambiguous, conflicting or structurally consequential deltas. It MAY propose missing perspectives, counterexamples, state-definition refinements, scoring branches and validation questions.

The evaluator MUST preserve the distinction between observed evidence and interpretation. Its output SHOULD include model and prompt version, evidence references, judgment, uncertainty, proposed residuals and suggested next operation. An LLM MUST NOT directly authorize utilization or promote maturity merely through a favorable judgment.

SI–LLM disagreement SHOULD become an explicit evaluation residual. Numerical differences MAY be computed only for aligned scales. Multiple LLM judgments MUST NOT be presumed statistically independent.

## 12. Lifecycle and CDE governance

```mermaid
stateDiagram-v2
    [*] --> Discovered
    Discovered --> Growing: assessment and scope established
    Growing --> Growing: evidence / controlled trial / refinement
    Growing --> Mature: independent validation and promotion gates
    Mature --> Growing: drift or material new residual
    Growing --> Suspended: critical conflict or failed gate
    Mature --> Suspended: critical conflict or failed gate
    Suspended --> Growing: remediation and reassessment
    Growing --> Retired: rejected or obsolete
    Suspended --> Retired: unresolved or obsolete
```

Utilization authorization is orthogonal to these lifecycle states. A growing rule may have no authorization, and a mature rule may be unauthorized for a particular target.

CDE MUST govern changes to rule definitions, scoring policies, scope, dependencies and lifecycle state. Updates MUST be versioned, atomic with respect to the active contract, and auditable. A structural split MUST create child contracts with explicit lineage and reassessed evidence applicability. A rollback MUST NOT erase raw observations. A material dependency change MUST invalidate or suspend affected authorizations until reassessment.

## 13. Candidate service interfaces

```text
assess_rule(rule_ref, snapshot_ref, policy_ref) -> Assessment
localize_residuals(assessment_ref) -> ResidualSet
request_utilization(rule_ref, target_ref, action, policy_ref) -> Decision
plan_validation(rule_ref, residual_refs, budget_ref) -> ExperimentPlan
record_outcome(experiment_ref, observation_refs) -> EvidenceDelta
propose_revision(rule_ref, delta_refs) -> CDEProposal
review_maturity(rule_ref, validation_policy_ref) -> PromotionDecision
revoke_authorization(authorization_ref, reason) -> RevocationRecord
```

All decisions MUST return reason codes and input versions. Authorization and promotion MUST be separate operations. Repeated ingestion of an identical outcome identifier MUST be idempotent.

## 14. Reference decision procedure

```text
assess(rule, snapshot, policy):
    verify_versions_and_provenance()
    branches = evaluate_typed_branches(rule, snapshot, policy)
    score, coverage = aggregate_compatible_branches(branches, policy)
    residuals = localize_missing_and_conflicting_evidence(branches)
    return assessment(score, coverage, residuals, branch_records)

request_utilization(rule, target, action, policy):
    assessment = assess_current_version(rule, policy)
    if mandatory_gates_fail(assessment): return BLOCKED
    if not meets_utilization_threshold(assessment): return DISCOVERY_ONLY
    if not target_contract_satisfied(target, action): return BLOCKED
    if not bounded_risk_and_validation_plan(action): return BLOCKED
    return issue_scoped_expiring_authorization()

review_maturity(rule, policy):
    assessment = assess_current_version(rule, policy)
    if not meets_maturity_threshold(assessment): return KEEP_GROWING
    if not independent_validation_passes(rule, policy): return KEEP_GROWING
    if mandatory_residuals_open(assessment): return KEEP_GROWING
    return submit_CDE_promotion_for_approval()
```

This pseudocode specifies control ordering, not a complete implementation. A production implementation MUST recheck versions and authorization at execution time to prevent stale decisions.

## 15. Bottom-up worked example

Consider the empirical candidate: compatible school-bus route pairs can be merged to reduce fleet count while preserving hard constraints. All values below are synthetic and illustrative.

Assume six equally weighted normalized branches have values 0.90, 0.75, 0.60, 0.80, 0.55 and 0.72. Two other equally weighted branches are unknown. The available-branch mean is 0.72 and coverage is 6/8 = 0.75. With illustrative thresholds T_u = 0.65 and T_m = 0.85, the rule is a growing provisional candidate, not mature. If either missing branch is mandatory for the proposed action, authorization is blocked.

A simulation-only policy may permit a matched trial after its own mandatory gates pass. The trial compares route pairs with loose and tight time windows, holding other modeled constraints fixed. Suppose 9 of 10 loose-window pairs and 3 of 10 tight-window pairs succeed. This suggests a scope residual, not a universal causal conclusion. The system proposes a time-window perspective and evaluates child rules on fresh held-out instances. Failed cases remain in the evidence ledger. No live routing decision follows from this example.

## 16. Conformance tests

The following tests are proposed acceptance cases; none is claimed to have been executed.

| ID | Input or condition | Required behavior |
|---|---|---|
| CT-004-01 | Missing rule version | Reject assessment |
| CT-004-02 | Unknown branch | Preserve unknown and reduce coverage |
| CT-004-03 | All weights zero | Return undefined aggregate |
| CT-004-04 | Incompatible score types | Reject untyped aggregation |
| CT-004-05 | High flow, low direct support | Preserve disagreement residual |
| CT-004-06 | Reverse flow only | Do not fabricate direct counterevidence |
| CT-004-07 | High aggregate, failed hard gate | Block utilization |
| CT-004-08 | Score exactly T_u | Eligible for provisional review only |
| CT-004-09 | Score exactly T_m | Eligible for maturity review only |
| CT-004-10 | T_u greater than T_m | Reject policy |
| CT-004-11 | Missing target scope | Block authorization |
| CT-004-12 | Expired authorization | Block execution |
| CT-004-13 | Sandbox token used for live action | Reject action |
| CT-004-14 | Favorable LLM judgment alone | No promotion |
| CT-004-15 | Duplicate observation identifier | No duplicate vote |
| CT-004-16 | Failed controlled experiment | Preserve outcome and residual |
| CT-004-17 | Training evidence presented as independent test | Reject independent-validation claim |
| CT-004-18 | Material dependency revision | Suspend affected authorizations |
| CT-004-19 | CDE rollback | Preserve raw evidence and history |
| CT-004-20 | Mature rule, new critical contradiction | Suspend and reassess |

## 17. MVP and validation boundaries

The first implementation SHOULD use a deterministic scoring policy, explicit unknown handling, immutable observation identifiers, a versioned rule store, sandbox-only authorization and a small set of controlled experiments. It SHOULD implement the conformance cases before integrating autonomous execution or LLM evaluation.

Compare mature-only utilization, confidence-governed provisional utilization and ungoverned provisional utilization in a synthetic environment with identical task streams and budgets. Measure cumulative task utility, hard-constraint violations, validation cost, time to supported promotion, false promotion rate and residual resolution. Report uncertainty across repeated runs and include unsuccessful trials. The ungoverned comparator MUST remain simulation-only.

## 18. Open residuals and relay

Open research questions include calibration across perspectives, dependent evidence, optimal experiment selection, noncompensatory scoring, threshold adaptation under drift, causal identification and the cost-effectiveness of LLM evaluation. No comparative advantage is assumed established.

Related papers: [GRMI-004](../papers/GRMI-004-The-Competitive-Value-of-Provisional-Intelligence.md), [GRMI-006](../papers/GRMI-006-Confidence-Scoring-Trees-for-Growing-Rules.md), [GRMI-008](../papers/GRMI-008-Active-Rule-Maturation-through-Controlled-Imitation-and-Transfer.md), [GRMI-012](../papers/GRMI-012-Engineering-Growing-Intelligence-under-Confidence-Governance.md).

Downstream planned specifications: [SPEC-005](SPEC-005-Controlled-Imitation-and-Transfer-Experiment.md), [SPEC-006](SPEC-006-Provisional-Method-Proposal-and-Validation.md), [SPEC-007](SPEC-007-LLM-Assisted-Delta-Evaluation.md), [SPEC-008](SPEC-008-Growing-Intelligence-Lifecycle-and-Relay.md). These links anticipate the planned repository structure; their existence and schema compatibility require release review.

## 19. Closing principle

> Score the evidence. Authorize the action separately. Preserve the residual. Mature the rule through independent validation.

**From using mature intelligence to cultivating growing intelligence.**
