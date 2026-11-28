# SPEC-005 — Controlled Imitation and Transfer Experiment

**Project:** Growing Rule and Method Intelligence (GRMI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Proposed specification; implementation and empirical validation pending  
**License:** Apache-2.0

## 1. Purpose

This specification defines the experiment contract for Active Rule Maturation through Controlled Imitation and Transfer (ARM-CIT). It enables an intelligence unit to actively acquire evidence that helps another intelligence unit mature. A provisional rule is not merely evaluated against incoming events: its unresolved conditions can guide the selection and execution of informative transfers.

The objective is to convert a tractable subset of observational rule-discovery problems into more controlled validation problems. This conversion does not guarantee causal identification, successful transfer, or rule promotion.

The normative terms MUST, MUST NOT, SHOULD, and MAY specify proposed conformance requirements. They do not assert that an implementation already exists.

## 2. Scope and dependencies

This specification builds on [SPEC-001](SPEC-001-Digital-Inference-and-Transfer-Kernel.md), [SPEC-002](SPEC-002-Rule-SOS-and-Evidence-Calling-Graph.md), [SPEC-003](SPEC-003-Directional-Flow-and-Vote-Scoring.md), and [SPEC-004](SPEC-004-Growing-Rule-Confidence-Contract.md). It operationalizes [GRMI-008](../papers/GRMI-008-Active-Rule-Maturation-through-Controlled-Imitation-and-Transfer.md).

The experiment service MUST consume versioned rule, state, operation, evidence, and confidence references. It MUST NOT replace the confidence contract or independently authorize production deployment. The interfaces below are proposed extensions; exact cross-specification field mappings remain subject to integration review.

## 3. Canonical learning loop

```mermaid
flowchart TD
    A[Growing Rule SOS] --> B[Residual Localization]
    B --> C[AQSI Experiment Question]
    C --> D[State Family Tree and Transfer Search]
    D --> E[Experiment Contract and Authorization]
    E --> F[Controlled Imitation or Transfer]
    F --> G[Independent Outcome Validation]
    G --> H[Validation SOS]
    H --> I[CDE Rule Revision Proposal]
    I --> A
    G --> J[Transfer SOS]
    J --> D
```

The Rule SOS provides a learning need. The transfer intelligence supplies candidate operations and target states. The validation service returns observed outcomes, not a preferred conclusion. CDE governs proposed structural changes. This is an instance of Active Partner Intelligence Maturation (APIM).

## 4. Experiment question contract

Each experiment MUST address a versioned residual and specify a question that an observable outcome can help resolve. A question SHOULD distinguish competing explanations rather than merely seek another positive example.

Examples include:

- Does operation O preserve outcome B when state A is replaced by related state A-prime?
- Is condition C necessary for the proposed rule within the declared domain?
- Does a modified operation O + Delta recover performance in a boundary state?
- Is an apparent rule attributable to a hidden perspective rather than the operation itself?

The question MUST identify the candidate rule, target perspective, competing hypotheses, observable outcomes, and unresolved uncertainty. A failed or inconclusive experiment MUST remain a valid learning outcome.

## 5. State selection and experimental modes

State Family Trees are retrieval structures, not proof of applicability. A selected state MUST have an explicit relationship type, perspective, definition version, and eligibility assessment.

| Mode | Purpose | Required comparison |
|---|---|---|
| Positive replication | Test reproducibility in an eligible related state | Reference operation and declared success criteria |
| Boundary probing | Locate the limit of applicability | Matched or otherwise justified contrasting states |
| Negative or exception probing | Test predicted failure or exception | Explicit predicted outcome and observation protocol |
| Delta repair | Test a candidate method adaptation | Original operation versus modified operation, where feasible |

An experiment MAY combine modes, but each contrast MUST be separately identifiable. Changing multiple dimensions at once MUST be recorded; the system MUST NOT attribute the resulting difference to one dimension without justification.

## 6. Experiment design and controls

The experiment planner MUST define the experimental unit, treatment, comparator, outcome metric, observation window, eligibility criteria, and stopping policy before execution. It SHOULD use random assignment, matched comparisons, paired instances, or repeated trials when appropriate. The design MUST disclose which confounders are controlled, measured, or unknown.

Imitation means executing a reference operation or an explicitly mapped counterpart. Transfer means applying an operation to a target state under a declared applicability contract. A simulation MUST identify its model assumptions and MUST NOT be treated as direct real-world validation.

A causal claim requires additional identification assumptions and suitable design. A successful transfer alone establishes neither a universal rule nor a causal mechanism.

## 7. Canonical experiment contract

The following YAML is an illustrative candidate interface, not a finalized serialization standard.

```yaml
experiment_id: exp-005-001
contract_version: '0.1.0'
rule_ref: rule-route-merge@3
residual_refs: [res-time-window-01]
question: Does route merging remain feasible under tight time windows?
mode: boundary_probe
hypotheses:
  - id: H1
    statement: Merge is feasible within declared constraints
  - id: H2
    statement: Tight time windows restrict merge feasibility
source_state_ref: state-wide-window@1
target_state_refs: [state-wide-window@1, state-tight-window@1]
operation_ref: route-merge@2
comparator_ref: no-merge@1
perspective_refs: [time-window@1, vehicle-capacity@1]
design:
  unit: synthetic-routing-instance
  assignment: paired-comparison
  repetitions: 20
  seed_manifest_ref: seeds-001
  outcome_metrics: [hard_constraint_violations, vehicle_count, ride_time]
  success_criteria_ref: criteria-001
  analysis_plan_ref: analysis-001
  known_confounders: [instance_size, demand_distribution]
  unresolved_confounders: [simulation_to_real_world_gap]
governance:
  environment: sandbox
  authorization_ref: auth-001
  max_trials: 40
  max_compute_seconds: 600
  stop_on_hard_constraint_violation: true
  rollback_ref: restore-snapshot-001
  expiry: null  # unresolved; execution requires a valid authorization expiry
validation:
  validator_ref: validator-independent-01
  evidence_plane: validation
  require_negative_outcome_retention: true
status: proposed
```

An authorization MUST bind the exact experiment version, environment, budget, expiry, and permitted operations. Null or unresolved mandatory authorization fields MUST block execution. Changes to outcome definitions or stopping policies after execution begins MUST create a new protocol version and be reported as deviations.

## 8. Experiment selection and resource governance

A candidate experiment may be ranked by a transparent utility heuristic:

$$J(e)=w_I I(e)+w_L L(e)+w_U U(e)-w_C C(e)-w_R R(e).$$

Here I denotes expected information value, L expected residual localization value, U expected utilization value, C resource cost, and R estimated risk. Terms MUST have declared scales and weights. Unknown estimates MUST be represented explicitly rather than silently set to zero. Information value MAY use expected entropy reduction when a defensible probability model exists; otherwise an ordinal heuristic SHOULD be labeled as such.

Hard safety, authorization, and feasibility gates MUST precede ranking. A high expected learning value MUST NOT compensate for a failed gate. The scheduler SHOULD reserve a portion of its budget for disconfirming tests and exploration to avoid confirmation bias. Selection policy, rejected candidates, and reasons SHOULD be recorded.

## 9. Execution and stopping

The execution service MUST check authorization, state and operation versions, environment isolation, and remaining budget before each permitted action. It MUST preserve input snapshots, operation parameters, actual assignments, random seeds where applicable, and observed outcomes.

The service MUST stop when a hard constraint is violated, authorization expires, budget is exhausted, or a predefined termination condition is met. A stopped trial MUST be retained with its reason. A missing outcome MUST NOT be converted into a successful or failed observation without an explicit outcome definition supporting that interpretation.

Rollback MUST restore the governed computational state where technically possible. Irreversible effects MUST be assessed before authorization; rollback of a graph does not undo external actions. The MVP MUST use synthetic or isolated computational environments.

## 10. Validation and evidence contract

The validator MUST be logically separate from the proposal decision. Independence SHOULD be strengthened through held-out data, separately implemented checks, blinded assessment, or external replication where appropriate. Separate LLM calls alone do not establish independence.

```yaml
result_id: result-005-001
experiment_ref: exp-005-001@1
protocol_version: '0.1.0'
trial_manifest_ref: trials-001
raw_observation_refs: [obs-001, obs-002]
validator_ref: validator-independent-01
outcome_class: boundary_evidence
analysis_ref: analysis-result-001
support_refs: [obs-001]
counterevidence_refs: [obs-002]
unknown_refs: []
protocol_deviations: []
limitations: [synthetic_domain_only]
residual_updates:
  - residual_ref: res-time-window-01
    proposal: refine_scope
promotion_authorized: false
```

Allowed outcome classes SHOULD include support, counterevidence, boundary evidence, inconclusive, invalid protocol, and stopped. Raw observations and their provenance MUST be retained regardless of classification. A result MAY contain mixed evidence. Validation status and effect estimates MUST be reported separately.

## 11. Multi-plane SOS feedback

Observational SOS retains naturally occurring events. Validation SOS retains experiment outcomes with protocol and intervention provenance. Transfer SOS retains tested source-operation-target relationships and their applicability boundaries.

A result MAY be indexed in multiple planes, but MUST retain a common evidence identity. The same event MUST NOT be counted as multiple independent votes merely because it is indexed in multiple planes. Experimental evidence MUST retain the target population and selection mechanism; targeted experiments do not automatically estimate population-wide frequencies.

Feedback to Rule SOS MUST include the tested scope, support and counterevidence, residual updates, and remaining unknowns. Feedback to Transfer SOS MUST include the source and target state versions, operation version, actual outcome, and transfer-specific residuals.

## 12. CDE and confidence governance

The experiment service MUST emit a revision proposal rather than silently mutate the active rule. Proposed changes MAY include scope restriction, condition addition, exception creation, perspective splitting, confidence update, or retirement. Each proposal MUST cite evidence and affected dependencies.

CDE MUST validate the proposed change against structural constraints, retain version history, and provide rollback of computational state. SPEC-004 governs utilization and maturity review. A successful experiment MUST NOT automatically promote a rule. A failed experiment MAY lower confidence or narrow scope; it MUST NOT be discarded solely because it conflicts with prior belief.

## 13. LLM-assisted experiment planning

An LLM MAY propose hidden perspectives, competing hypotheses, state contrasts, experimental designs, and interpretations. Such outputs MUST be marked as judgments or proposals, not observations. The system MUST check proposed operations and constraints digitally where possible. LLM-generated hypothetical outcomes MUST NOT enter the evidence ledger as executed results.

Disagreement between SI and LLM evaluation SHOULD produce an explicit evaluation residual. A validated recurring evaluation method MAY later become a reusable digital plugin. On-demand invocation SHOULD be preferred over unconditional LLM evaluation of every trial.

## 14. Candidate service interfaces

| Interface | Responsibility |
|---|---|
| `formulate_question(rule_ref, residual_ref)` | Return a testable question |
| `retrieve_targets(question, perspective)` | Return eligible state candidates and mappings |
| `design_experiment(question, targets)` | Produce a versioned protocol |
| `rank_experiments(protocols, budget)` | Apply gates and rank eligible protocols |
| `authorize(protocol, policy)` | Return scoped authorization or denial |
| `execute(protocol, authorization)` | Return immutable trial manifest |
| `validate(manifest, analysis_plan)` | Return typed evidence and limitations |
| `relay(result)` | Propose SOS updates and CDE revision |

Every interface MUST return explicit error or pending states. Repeated ingestion of the same result identifier MUST be idempotent. Version mismatches MUST trigger rejection or explicit replanning.

## 15. Reference control flow

```text
function mature_rule(rule_ref, residual_ref, budget):
    question = formulate_question(rule_ref, residual_ref)
    targets = retrieve_targets(question, question.perspective)
    protocols = design_candidate_experiments(question, targets)
    for protocol in rank_experiments(protocols, budget):
        authorization = authorize(protocol, policy)
        if not authorization.valid: continue
        manifest = execute(protocol, authorization)
        preserve_raw_observations(manifest)
        result = validate(manifest, protocol.analysis_plan)
        append_validation_evidence_idempotently(result)
        relay(result)
        proposal = propose_cde_revision(rule_ref, result)
        if proposal exists: submit_for_governed_review(proposal)
        if budget.exhausted or stopping_condition_met(): break
    return learning_summary_with_remaining_residuals()
```

This pseudocode defines orchestration intent, not a tested implementation. Budget accounting MUST include failed and stopped trials.

## 16. Bottom-up example: route merging

Consider the provisional rule: merging two school-bus routes reduces vehicle requirements while preserving feasibility. Observational evidence may suggest strong support but omit tight pickup windows. The experiment planner constructs paired synthetic instances with identical demand and vehicle capacities, varying only time-window tightness. It compares the reference merge operation with the unmerged baseline and checks all hard constraints.

Illustrative outcomes: in 20 wide-window instances, 18 merges satisfy all constraints; in 20 tight-window instances, 7 do. These are invented explanatory counts, not measured results. Each count assumes a separately evaluated trial; a protocol stopping after its first violation would not produce these complete counts and would require a different analysis. A study using these counts must therefore preauthorize isolated evaluation of infeasible candidates without deploying them.

The result motivates a time-window residual and a narrower candidate rule. It does not establish a universal threshold. A follow-up Delta repair experiment can test a revised merge operation against the original on held-out instances. The rule and transfer intelligence both receive feedback.

## 17. Conformance tests

The following tests are proposed and have not been executed.

| ID | Input or condition | Required behavior |
|---|---|---|
| CT-01 | Missing residual reference | Reject protocol |
| CT-02 | Stale rule version | Reject or replan |
| CT-03 | Untyped family relationship | Block applicability inference |
| CT-04 | Missing comparator for contrast | Reject design |
| CT-05 | Undefined outcome metric | Reject design |
| CT-06 | Unknown confounder | Record limitation |
| CT-07 | High utility but failed hard gate | Deny execution |
| CT-08 | Missing or expired authorization | Block execution |
| CT-09 | Budget exhausted | Stop and retain manifest |
| CT-10 | Hard constraint violated | Stop according to contract |
| CT-11 | Missing outcome | Preserve unknown status |
| CT-12 | Negative outcome | Retain counterevidence |
| CT-13 | Post-hoc metric change | Record deviation and version |
| CT-14 | Duplicate result ingestion | No duplicate independent vote |
| CT-15 | LLM hypothetical result | Reject as observation |
| CT-16 | Simulation-only evidence | Preserve domain limitation |
| CT-17 | Positive result | No automatic maturity promotion |
| CT-18 | Rule revision rejected | Retain prior active version and evidence |
| CT-19 | Rollback requested | Restore governed computational snapshot |
| CT-20 | Inconclusive result | Preserve residual and propose next question if warranted |

## 18. MVP and evaluation roadmap

The initial MVP SHOULD implement a synthetic routing or constraint-solving environment, versioned state definitions, a deterministic validator, a simple residual-driven target selector, and a budgeted experiment loop. LLM assistance and complex causal models MAY be deferred.

Compare three policies under equal experiment budgets: passive observation, random eligible probing, and residual-driven controlled transfer. Use a common held-out test set, matched initial evidence, multiple seeds, and a predefined analysis plan. Report rule scope accuracy, counterexample discovery, held-out prediction quality, trials to a predefined validation criterion, compute cost, and unresolved residuals. Include failure cases and uncertainty intervals where appropriate. A fourth policy using an established active-learning selector SHOULD be added when feasible to distinguish GRMI-specific benefits from generic active selection.

The main hypothesis is that residual-driven controlled transfer can improve boundary localization per unit cost in suitable domains. A null or negative result is admissible. The MVP MUST NOT claim superiority before measurement.

## 19. Open residuals and relay

Open research questions include selection bias from adaptive experiments, efficient control of interacting perspectives, experiment design under scarce resources, cross-plane evidence dependence, transfer from simulation to deployment, and how to learn the experiment-selection method itself. Sequential testing and repeated adaptive comparisons require suitable statistical controls; this specification does not prescribe a universal estimator.

Related repository artifacts:

- [GRMI-003 — Transfer SOS versus Rule SOS](../papers/GRMI-003-Transfer-SOS-versus-Rule-SOS.md)
- [GRMI-008 — Active Rule Maturation](../papers/GRMI-008-Active-Rule-Maturation-through-Controlled-Imitation-and-Transfer.md)
- [EX-005 — Controlled Transfer for Active Rule Maturation](../examples/EX-005-Controlled-Transfer-for-Active-Rule-Maturation.md)
- [EXT-001 — Active Partner Intelligence Maturation](../extensions/EXT-001-Active-Partner-Intelligence-Maturation.md)
- [EXT-006 — Multi-Plane Evidence and Validation Intelligence](../extensions/EXT-006-Multi-Plane-Evidence-and-Validation-Intelligence.md)
- [SPEC-006 — Provisional Method Proposal and Validation](SPEC-006-Provisional-Method-Proposal-and-Validation.md)
- [SPEC-008 — Growing Intelligence Lifecycle and Relay](SPEC-008-Growing-Intelligence-Lifecycle-and-Relay.md)

Some linked companion artifacts are planned and may not yet exist. Integration and conformance review are required before implementation claims.

## 20. Closing principle

> Localize the residual. Design the informative transfer. Execute within the contract. Preserve the outcome. Help the partner intelligence mature.

**From using mature intelligence to cultivating growing intelligence.**
