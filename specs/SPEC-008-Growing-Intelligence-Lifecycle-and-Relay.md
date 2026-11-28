# SPEC-008 — Growing Intelligence Lifecycle and Relay

**Research program:** Growing Rule and Method Intelligence (GRMI)  
**Version:** v0.1.0  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0  
**Status:** Proposed specification; implementation and conformance testing pending.

## 1. Purpose

This specification defines the lifecycle and relay contracts for growing intelligence units. It integrates the preceding seven GRMI specifications without requiring every intelligence unit to become mature before it can contribute to another unit's learning.

A provisional rule may guide a controlled transfer; a transfer experiment may return evidence that refines the rule; a method proposal may exploit both; and an evaluation method may learn from the disagreement between their predictions and validated outcomes. These interactions constitute a candidate architecture for governed intelligence co-evolution.

The central requirement is that provisional intelligence MUST remain distinguishable from validated intelligence throughout storage, retrieval, relay, execution and promotion.

The keywords MUST, MUST NOT, SHOULD and MAY express requirements, prohibitions, recommendations and permissions within this proposed specification. They do not imply that a conforming implementation already exists.

## 2. Scope and dependencies

| Specification | Responsibility |
|---|---|
| [SPEC-001](SPEC-001-Digital-Inference-and-Transfer-Kernel.md) | Typed digital kernel and applicability |
| [SPEC-002](SPEC-002-Rule-SOS-and-Evidence-Calling-Graph.md) | Evidence, provenance and graph organization |
| [SPEC-003](SPEC-003-Directional-Flow-and-Vote-Scoring.md) | Directional discovery scores |
| [SPEC-004](SPEC-004-Growing-Rule-Confidence-Contract.md) | Confidence and utilization governance |
| [SPEC-005](SPEC-005-Controlled-Imitation-and-Transfer-Experiment.md) | Controlled experiments and validation feedback |
| [SPEC-006](SPEC-006-Provisional-Method-Proposal-and-Validation.md) | Method proposal and Brain Unit relay |
| [SPEC-007](SPEC-007-LLM-Assisted-Delta-Evaluation.md) | In-situ evaluation and structural proposals |

SPEC-008 defines orchestration rather than replacing the domain-specific contracts. The schemas below are proposed integration envelopes; adapters and field-level compatibility with the preceding specifications MUST be checked before implementation.

## 3. Typed Growing Intelligence Unit

A unit is represented conceptually as:

`GIU = <ID, Kind, Version, S, O, T, E, C, R, V, D, L>`

Here S, O and T denote source state, operation or relation, and target state; E is evidence; C is the confidence contract; R is the residual set; V is validation history; D is the dependency set; and L is lifecycle metadata.

Four kinds MUST be distinguished:

| Kind | Validation target |
|---|---|
| RULE | A scoped proposition or relation |
| TRANSFER | Applicability and performance of a transferred operation |
| METHOD | A procedure and its task-specific performance |
| EVALUATION_METHOD | Reliability and usefulness of an evaluation procedure |

A shared envelope MUST NOT imply shared proof semantics. A successful method execution does not prove a general rule, and an accurate evaluation on one benchmark does not establish universal evaluator reliability.

```yaml
unit_id: rule-042
version: 3
kind: RULE
kernel_ref: kernel-042-v3
scope_ref: scope-042-v3
evidence_refs: [obs-101, validation-022]
confidence_contract_ref: confidence-042-v3
residual_refs: [res-17]
validation_refs: [validation-022]
dependencies:
  - unit_id: evaluator-003
    version: 2
    role: evaluation
lifecycle_status: PROVISIONAL
supersedes: rule-042-v2
```

References MUST resolve to versioned records. Missing references MUST prevent authorization when they are required by the relevant contract.

## 4. Lifecycle state machine

| State | Meaning |
|---|---|
| DISCOVERED | Candidate structure identified; no execution permission implied |
| PROVISIONAL | Explicit scope, confidence and residuals recorded |
| VALIDATING | One or more authorized validation tasks are outstanding |
| MATURE | Applicable promotion criteria satisfied within a specified scope |
| SUSPENDED | Utilization blocked pending review |
| SUPERSEDED | A successor version replaces this version for new utilization |
| RETIRED | No new utilization permitted; historical record retained |

```mermaid
stateDiagram-v2
    [*] --> DISCOVERED
    DISCOVERED --> PROVISIONAL: contract review
    PROVISIONAL --> VALIDATING: authorized experiment
    VALIDATING --> PROVISIONAL: incomplete or repair needed
    VALIDATING --> MATURE: independent promotion review
    PROVISIONAL --> SUSPENDED: hard gate failure
    VALIDATING --> SUSPENDED: stop condition
    MATURE --> SUSPENDED: counterevidence or drift
    SUSPENDED --> PROVISIONAL: reviewed repair
    PROVISIONAL --> SUPERSEDED: successor committed
    MATURE --> SUPERSEDED: successor committed
    SUSPENDED --> RETIRED: retirement review
    SUPERSEDED --> RETIRED: retention policy
```

The state machine describes versioned records. A semantic repair MUST create a successor version rather than silently modifying the meaning of an existing version. Status changes MUST be logged. Suspension MUST be available from any active state when a hard gate fails; retirement MAY follow an explicit review from any non-retired state.

Lifecycle status and execution authorization MUST remain separate. A mature unit can be unsuitable for a new target, while a provisional unit can be authorized for a bounded experiment. Multiple validation tasks MAY coexist; the VALIDATING status MUST NOT hide their individual outcomes.

## 5. Confidence and utilization gates

The lifecycle controller MUST consume the four distinct dimensions defined in SPEC-004: epistemic confidence, transfer confidence, utilization readiness and maturity status. Scores MUST carry their semantics, scope, evaluator version and evidence references.

For an illustrative normalized score S, a policy MAY define utilization-review threshold Tu and maturity-review threshold Tm, with `0 <= Tu <= Tm <= 1`. Below Tu, a unit remains available for discovery and non-executing analysis. At or above Tu, bounded utilization MAY be reviewed. At or above Tm, maturity MAY be reviewed.

Neither threshold grants permission automatically. Evidence coverage, hard constraints, independent validation, unresolved critical residuals and current target conditions MUST be checked separately. Uncalibrated scores MUST NOT be treated as probabilities. Unknown evidence MUST NOT be interpreted as negative or positive evidence merely to complete a score.

An authorization MUST bind a unit version, target scope, permitted operation, budget, expiry, stop conditions and approving authority. Revocation MUST block subsequent execution. Irreversible actions MUST NOT be justified solely by a provisional confidence score.

## 6. Relay contract

Relay transfers a versioned intelligence contribution or learning task between units. It does not transfer unrestricted authority.

```yaml
relay_id: relay-081
source_unit: {id: rule-042, version: 3}
recipient_unit: {id: transfer-012, version: 1}
intent: ACTIVE_MATURATION
payload_refs: [kernel-042-v3, res-17]
confidence_contract_ref: confidence-042-v3
scope_ref: scope-042-v3
requested_output: controlled_experiment_result
validation_contract_ref: experiment-015
budget: {max_trials: 4, max_compute_seconds: 120}
authorization_ref: null
status: PROPOSED
idempotency_key: relay-081-v1
```

A recipient MUST check compatibility and MAY accept, reject, defer or request clarification. Acceptance MUST NOT be interpreted as execution authorization. The sender MUST expose known residuals and dependencies; the recipient MUST return explicit leftovers rather than silently treating unfinished work as complete.

Relay delivery SHOULD be idempotent. Duplicate delivery MUST NOT duplicate evidence counts or consume a second execution budget. Expired or revoked authorization MUST be re-reviewed before execution.

## 7. Relay modes and Brain Unit responsibilities

| Mode | Intended contribution |
|---|---|
| REUSE | Retrieve a scoped, validated capability |
| PROVISIONAL_UTILIZATION | Test a promising capability under a bounded contract |
| ACTIVE_MATURATION | Obtain evidence to resolve a partner's residual |
| FALSIFICATION | Seek counterexamples or boundary violations |
| REFINEMENT | Propose a constrained structural delta |
| EVALUATION_LEARNING | Improve or test an evaluation method |

The DGML-IFL Method Repository, Problem Slicing, Method Proposal, Engineering Implementation, Validation and Archiving, and Falsification and Iteration Brain Units MAY serve as logical roles rather than separate processes. Their responsibilities MUST remain distinguishable even when one process implements several roles.

The proposal role MUST NOT self-certify a proposal solely on its own judgment. Validation independence SHOULD be implemented through held-out evidence, independent evaluators, deterministic checks or separately governed experiments, as appropriate to the claim. Multiple LLM calls alone do not establish independence.

## 8. Active Partner Intelligence Maturation (APIM)

A unit MAY actively help a partner resolve a residual using its own comparative advantage. The receiving partner's learning objective, rather than merely the sender's immediate utilization objective, is explicit in an ACTIVE_MATURATION relay.

For example, a transfer unit can select matched target states from a State Family Tree and execute an ARM-CIT experiment under SPEC-005. Its result is returned to the rule unit as scoped evidence, including failures and inconclusive outcomes.

APIM MUST NOT fabricate evidence, suppress unfavorable results or redefine success after observation without recording the change as exploratory analysis. The partner MUST independently review the contribution before modifying its confidence or maturity.

## 9. Evidence planes and feedback

Observational SOS records naturally occurring events; Validation SOS records controlled or otherwise explicitly validated outcomes; Transfer SOS records attempted mappings, operations, results and residuals. These are logical views that MAY reference the same underlying event.

Cross-plane relay MUST preserve event identity, acquisition method, scope, dependence and provenance. A shared event referenced by three planes is not three independent observations. Failed and inconclusive trials MUST be retained. A simulation outcome MUST NOT be relabeled as a real-world observation.

Evaluation Method SOS SHOULD record the evaluation procedure, applicable scene, prediction or judgment, independent outcome and observed error. LLM-assisted evaluation MAY propose new methods, but reusable digital plugins MUST satisfy their own validation contracts before promotion.

## 10. CDE transaction and version governance

Every structural change MUST be represented as a constrained delta with an explicit base version, affected scope, rationale, evidence, expected invariants and dependency impact.

```yaml
transaction_id: cde-091
base: {id: rule-042, version: 3}
operation: SPLIT_SCOPE
proposed_successors: [rule-042a-v1, rule-042b-v1]
evidence_refs: [validation-023, validation-024]
residual_refs: [res-17]
required_checks: [schema, scope, provenance, dependency_impact]
status: PROPOSED
```

Supported operations SHOULD include REFINE, SPLIT_SCOPE, MERGE, SUPERSEDE, SUSPEND and RETIRE. A merge MUST reconcile scope and evidence identity. A split MUST preserve the original evidence and its mapping to the successor scopes. A successor MUST NOT inherit maturity automatically when its semantics change.

A commit MUST check the expected base version and all hard invariants atomically. Stale transactions MUST be rejected or rebased and revalidated. Rollback MUST restore a consistent active structural view while retaining the observation ledger, transaction history and any evidence produced during the reverted interval. Physical side effects require separate compensation; graph rollback does not undo them.

## 11. Dependency invalidation and co-evolution

Dependencies MUST identify exact versions and the role of each dependency: applicability, execution, evaluation or evidence interpretation. When a dependency is suspended, superseded or invalidated, affected units MUST be located through reverse dependency indexes.

A material invalidation MUST suspend affected authorizations until review. A successor version MUST NOT be substituted automatically unless an explicit compatibility contract permits it. Unaffected scoped capabilities MAY remain usable following documented impact analysis.

Cyclic learning relationships are permitted; cyclic justification without independent grounding is not. A rule supported only by a method that assumes that rule MUST NOT be promoted on that basis. Dependency traversal MUST terminate using visited version identifiers and a bounded work queue.

## 12. Multi-center scheduling and stopping

Residuals SHOULD be addressable learning tasks. AQSI and on-demand Servo services MAY propose questions, retrieve methods and select the next experiment. A scheduler MAY rank feasible tasks by expected information value, localization value, utilization benefit, cost and risk as described in SPEC-005.

Hard gates MUST be evaluated before ranking. Each task MUST have a finite budget, owner, stopping condition and output contract. The scheduler SHOULD reserve capacity for falsification and independent validation rather than rewarding only successful utilization.

Repeated unsuccessful repair, insufficient information gain, budget exhaustion or changing scope MUST trigger review, deferral or retirement. A loop MUST NOT continue merely because its participants can generate further proposals.

## 13. Candidate service interfaces

```text
register_unit(kernel, contracts) -> UnitRef
review_lifecycle(unit_ref, evidence_refs) -> ReviewResult
propose_relay(source_ref, recipient_ref, intent, contract) -> RelayRef
accept_relay(relay_ref, recipient_review) -> RelayDecision
authorize_execution(relay_ref, policy, target) -> AuthorizationRef
record_outcome(authorization_ref, observation) -> EvidenceRef
commit_delta(transaction, expected_version) -> CommitResult
invalidate_dependency(unit_ref, reason) -> ImpactReport
```

All mutating interfaces MUST be auditable and idempotent or explicitly reject repeated requests. Authorization and budget consumption MUST be checked at execution time, not merely when a relay is queued. Errors SHOULD distinguish invalid schema, incompatible scope, missing evidence, stale version, denied authorization and exhausted budget.

## 14. Reference orchestration algorithm

```text
while budget_remaining and pending_residuals:
    task = select_feasible_residual(pending_residuals)
    if task is None: break
    proposal = propose_relay_for(task)
    review = recipient_review(proposal)
    if not review.accepted:
        archive_decision(review)
        defer_or_close(task)
        continue
    authorization = authorize_if_all_gates_pass(proposal)
    if not authorization.granted:
        defer_or_close(task)
        continue
    outcome = execute_bounded(authorization)
    evidence = preserve_outcome(outcome)
    validation = independently_validate(evidence, proposal.contract)
    delta = propose_constrained_update(validation)
    if delta and conformance_passes(delta):
        commit_atomically(delta)
        review_affected_dependencies(delta)
    review_maturity_separately()
    update_residual_queue_and_budget()
```

This pseudocode is a design sketch, not executable software. Production implementations MUST handle exceptions, partial execution, cancellation, concurrent budget reservation and recovery without losing evidence.

## 15. Bottom-up example: scheduling intelligence

Consider a synthetic school-bus scheduling rule: grouping nearby stops may reduce vehicle count without violating ride-time constraints. An observational rule has a provisional score of 0.72 under an illustrative policy with Tu = 0.65 and Tm = 0.85.

A transfer unit proposes a controlled simulation on two matched route families. One family has flexible pickup windows; the other has narrow windows. The method proposal unit reuses a grouping heuristic and explicitly leaves time-window repair as a residual. The validation role compares the candidate against a fixed baseline using identical instances and a predeclared feasibility check.

Suppose the flexible family saves one vehicle and remains feasible, while the narrow-window family violates a ride-time constraint. These hypothetical outcomes are recorded separately. The rule unit proposes a narrower scope; the transfer unit learns a boundary; the method unit proposes a time-window repair; and the evaluation unit examines whether its previous applicability score missed a critical dimension.

No unit receives automatic maturity. The repaired method and narrowed rule require fresh, scoped validation on held-out instances. The original failure remains accessible. No live student transportation is involved in this illustrative experiment.

## 16. Conformance tests

The following tests define expected behavior; none are reported as executed.

| ID | Input or condition | Required outcome |
|---|---|---|
| CT-01 | Unknown unit kind | Reject registration |
| CT-02 | Missing required version reference | Block authorization |
| CT-03 | Discovered unit requests execution | Deny until contract review |
| CT-04 | Score exceeds Tu but hard gate fails | Deny utilization |
| CT-05 | Score exceeds Tm without independent validation | Deny promotion |
| CT-06 | Mature unit outside validated scope | Deny reuse or require new review |
| CT-07 | Relay accepted without authorization | No execution |
| CT-08 | Duplicate relay delivery | No duplicate budget or evidence count |
| CT-09 | Expired authorization | Block execution |
| CT-10 | Experiment exceeds budget | Stop and preserve partial outcome |
| CT-11 | Failed experiment | Preserve counterevidence and residual |
| CT-12 | Same event in multiple SOS planes | Preserve shared identity; no independent double count |
| CT-13 | LLM judgment without observation | Store as interpretation, not observed fact |
| CT-14 | Structural delta with stale base version | Reject or rebase and revalidate |
| CT-15 | Rollback after new observation | Preserve observation and history |
| CT-16 | Rule scope split | Preserve evidence mappings; review successor maturity |
| CT-17 | Dependency invalidated | Locate dependents and suspend affected permissions |
| CT-18 | Circular self-support | Block promotion without independent grounding |
| CT-19 | Repeated unproductive repair | Stop or defer according to policy |
| CT-20 | Retired unit requested for historical audit | Permit read under access policy; deny new execution |

## 17. MVP and acceptance criteria

Start with an in-memory or local persistent ledger, one rule family, one transfer operation, one method proposal, one evaluator and a deterministic validation harness. A distributed agent ecosystem is not required.

The first milestone MUST demonstrate versioned relay, bounded execution, preservation of failures, scope refinement, dependency invalidation and separate maturity review. Conformance tests SHOULD pass before comparative runtime experiments.

Compare mature-only utilization, governed provisional utilization and ungoverned provisional utilization in simulation with matched workloads and resource budgets. Add a fourth arm with residual-driven APIM to isolate the contribution of active partner maturation. Measure cumulative utility, constraint violations, time to validated capability, evidence acquisition cost, residual resolution rate, false promotions and rollback cost. Report uncertainty across repeated runs and preserve negative results.

The comparative advantages of GRMI remain hypotheses. A mature-only policy may outperform provisional utilization when failure costs are high or learning opportunities are weak.

## 18. Open residuals and relay directions

Open questions include confidence calibration across heterogeneous units, efficient dependency impact analysis, semantic compatibility between successor versions, causal interpretation of cross-plane evidence, optimal stopping, evaluation-method drift and the cost of independent validation.

Boolean-compositional Two-Ways CCC MAY organize competing hypotheses and compound constraints, but its treatment of unknown and weak evidence requires a separate typed semantics. Multi-plane organization MAY improve discovery and localization without making cross-plane evidence automatically independent.

Relevant research relays include:

- [GRMI-011 — Co-Evolution](../papers/GRMI-011-The-Co-Evolution-of-Rules-Transfers-and-Methods.md)
- [GRMI-012 — Engineering Governance](../papers/GRMI-012-Engineering-Growing-Intelligence-under-Confidence-Governance.md)
- [EXT-001 — Active Partner Intelligence Maturation](../extensions/EXT-001-Active-Partner-Intelligence-Maturation.md)
- [EXT-002 — Boolean-Compositional Two-Ways CCC](../extensions/EXT-002-Boolean-Compositional-Two-Ways-CCC.md)
- [EXT-005 — Learning the Methods of Evaluation](../extensions/EXT-005-Learning-the-Methods-of-Evaluation.md)
- [EX-008 — Integrated Growing Rule and Method Learning Loop](../examples/EX-008-Integrated-Growing-Rule-and-Method-Learning-Loop.md)
- [Validation Roadmap](../research/VALIDATION-ROADMAP.md)

Links to planned companion documents are retained as repository integration targets.

## 19. Engineering invariants

1. Shared representation MUST preserve distinct validation semantics.
2. Proposal, authorization, validation and maturity MUST remain separate.
3. Every provisional relay MUST expose scope, residuals and responsibility.
4. Raw observations and unfavorable outcomes MUST survive structural revision.
5. Evidence MUST NOT gain independence through repeated relay.
6. Structural changes MUST be versioned, constrained and auditable.
7. Dependency invalidation MUST propagate to affected utilization permissions.
8. Learning cycles MUST NOT become circular proof.
9. LLM judgments MUST remain distinguishable from independently validated evidence.
10. Every active learning task MUST have a bounded execution and stopping contract.
11. Promotion MUST be scoped and subject to independent review.
12. Retirement MUST preserve historical knowledge under the applicable retention policy.

## 20. Conclusion

Growing intelligence is not merely an intermediate status to be discarded once mature intelligence becomes available. It is a potentially useful, governable object of relay, learning and co-evolution. SPEC-008 establishes a candidate integration contract through which intelligence units may learn from partners, learn for partners and correct one another without confusing cooperation with proof.

> Relay what is governable. Preserve what is observed. Learn what is missing. Validate what is claimed. Govern what evolves.

**From using mature intelligence to cultivating growing intelligence — together.**
