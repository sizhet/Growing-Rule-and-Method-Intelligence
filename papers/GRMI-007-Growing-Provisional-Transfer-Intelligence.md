# GRMI-007 — Growing Provisional Transfer Intelligence

**Growing Rule and Method Intelligence (GRMI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-11-28  
**License:** Apache-2.0  
**Status:** Research proposal; specification-first; empirical validation pending.

## Abstract

Intelligence transfer is frequently treated as the reuse of an already established method in a sufficiently compatible target scene. This treatment is useful but incomplete: the compatibility of a source method with a target scene may itself be discoverable only through execution, controlled experimentation, and iterative correction. This paper proposes Growing Provisional Transfer Intelligence (GPTI), a confidence-governed mechanism in which a partially supported transfer becomes an addressable, testable, and evolving intelligence object rather than either an accepted solution or a discarded candidate. Building on the State–Operation–State kernel, Imitation-Based Method Transfer (IBMT), Transfer SOS, and Dynamic and Growing Method Learning through Iterative Falsification and Localization (DGML-IFL), GPTI organizes transfer as a sequence of provisional proposals, bounded trials, residual localization, method deltas, and independent validation. The mechanism separates source-method validity, target applicability, utilization readiness, and maturity. It further proposes that controlled transfer can actively contribute evidence to a growing Rule SOS and thereby support partner intelligence maturation. The central hypothesis is that, under appropriate cost and risk constraints, learning through transfer can outperform policies that require complete target-method maturity before any practical exploration. This is a testable research proposition, not an established performance result.

**Keywords:** structural intelligence, provisional transfer, method learning, SOS, residual localization, confidence governance, IBMT, CDE, active rule maturation.

## 1. From method reuse to method growth

A successful source method is valuable because it reduces the search space for solving a new problem. Nevertheless, a target scene may differ in its resources, constraints, objective, available operations, or state granularity. Even when a source method is well validated, its target applicability remains a separate question.

Three policies are possible:

- Reject transfer until complete compatibility is established.
- Transfer immediately and treat source success as sufficient justification.
- Preserve the transfer as a provisional candidate and acquire evidence through bounded practice.

The first policy can sacrifice useful opportunities; the second can propagate errors. The third is the subject of this paper. It does not imply that every uncertain method deserves execution. Rather, uncertainty should become an explicit input to a decision about whether, where, and how to probe.

A transfer may be useful before it is mature, provided its utilization is governed independently of its epistemic status. This principle extends the competitive-utilization argument of [GRMI-004](GRMI-004-The-Competitive-Value-of-Provisional-Intelligence.md).

## 2. Shared digital kernel and semantic boundaries

The basic digital representation is:

```text
<Source State> <Operation> <Result State>
```

Let a source transition be `A --M--> B`. A target scene contains state `A'` and a desired result predicate `Goal(B')`. The transfer proposal is:

```text
A' --Adapt(M, ΔM)--> B'
```

Here `ΔM` denotes a candidate method modification, not necessarily a numeric difference. It may add, remove, replace, reorder, or condition an operation. The identity adaptation is permitted when no modification is needed. A desired target result is not an observed result.

The shared kernel described in [GRMI-002](GRMI-002-A-Shared-Digital-Kernel-for-Transfer-and-Syllogistic-Inference.md) supports several distinct modes:

| Mode | Admission basis | Result semantics |
|---|---|---|
| Strict inheritance | Proven subsumption and applicable rule | Deductive conclusion within the formal premises |
| Equivalent reuse | Established operational equivalence | Reuse under the equivalence contract |
| Approximate transfer | Partial structural correspondence | Candidate outcome requiring validation |
| Growing provisional transfer | Plausible correspondence and bounded learning opportunity | Evolving hypothesis and trial record |

A common representation does not authorize a common proof semantics. A family-tree relationship is a retrieval aid unless its inheritance contract is established. Similarity alone does not establish equivalence, applicability, or causality.

## 3. The Growing Provisional Transfer Unit

A candidate Growing Provisional Transfer Unit (GPTU) is an addressable object:

```text
GPTU = <ID, Source, Target, Mapping, Method, Delta,
        Evidence, Confidence, Residuals, Contract,
        Validation, Lifecycle, Provenance>
```

The unit stores the source method version, target scene version, proposed correspondence, adaptation history, supporting and opposing evidence, unresolved questions, execution limits, and validation history. The source and target methods remain independently versioned.

A candidate interface is:

```yaml
transfer_id: T-001
source_method: M-source@1
source_scope: S-source@1
target_scene: S-target@1
mapping_status: partial
candidate_delta: []
evidence_refs: []
confidence:
  source_validity: unknown
  target_applicability: unknown
  utilization_readiness: not_assessed
maturity: proposed
residuals:
  - id: R-001
    question: Which target constraint invalidates source reuse?
contract:
  execution_mode: sandbox_only
  max_trials: 5
  risk_budget_ref: RB-001
  stop_on_constraint_violation: true
  rollback_required: true
validation:
  status: not_started
  acceptance_protocol_ref: VP-001
```

This is an illustrative interface, not an implemented schema. A missing risk budget or validation protocol blocks execution; a reference alone does not establish that the referenced policy exists.

## 4. Transfer SOS as a growing knowledge organization

Transfer SOS (State–Object–Servo) can organize source methods, target scenes, transition records, applicability conditions, and validated adaptation deltas for on-demand retrieval. Its value is not simply storing successful transitions but making their conditions and limitations discoverable.

A controlled transfer observation can record:

```text
(source version, target version, mapping, executed method,
 context, outcome, cost, violations, validation protocol)
```

The observation is immutable; its interpretation can evolve. Successful and failed transfers are retained. A failed trial may expose a missing precondition, a nonportable operation, or an objective mismatch. It must not be silently discarded merely because it lowers an aggregate score.

The relative cleanliness of Transfer SOS, compared with observational Rule SOS, depends on how directly outcomes are measured and how well trials are controlled. Transfer records may still contain confounding, measurement errors, simulator bias, or hidden dependencies. See [GRMI-003](GRMI-003-Transfer-SOS-versus-Rule-SOS.md).

## 5. Residual-first adaptation

A residual is an addressable discrepancy or unresolved question relative to a specified expectation. For numeric outcomes one may define `r = observed - expected` with declared units. For structural outcomes, a residual may instead identify a violated constraint, missing operation, or incompatible state mapping.

Candidate residual classes include:

| Residual | Candidate response |
|---|---|
| State mismatch | Refine the mapping or state granularity |
| Missing precondition | Restrict the applicability scope |
| Operation unavailable | Substitute a feasible operation |
| Constraint violation | Reject the trial or repair the method |
| Objective mismatch | Replan against the target objective |
| Resource mismatch | Adapt scheduling or allocation |
| Outcome uncertainty | Acquire independent measurements |
| Negative transfer | Suspend reuse and compare a native baseline |

The localization process should distinguish the observed failure from its hypothesized explanation. A failed operation does not uniquely identify the cause. Multiple candidate explanations may coexist until a discriminating experiment is available.

A method delta is then proposed against a specific residual rather than against an undifferentiated low score. Constrained Delta Evolution (CDE) provides a candidate mechanism for versioned modification, invariant checking, rollback, and branching. Some failures require replacing the source method rather than incrementally repairing it.

## 6. Confidence is not a single scalar

Following [GRMI-006](GRMI-006-Confidence-Scoring-Trees-for-Growing-Rules.md), the transfer evaluation should preserve distinct quantities:

- Source-method validity: evidence that the source method works in its declared scope.
- Target applicability: evidence that the method or adaptation is appropriate in the target scope.
- Utilization readiness: permission for a specified execution mode under a risk policy.
- Maturity status: lifecycle state established by a validation contract.

A transfer scoring tree may include mapping quality, operation compatibility, constraint coverage, direct target evidence, counterevidence, evidence independence, outcome stability, and adaptation cost. Each branch records its semantics, evidence references, uncertainty, and missing information.

An aggregate score can support candidate ranking but cannot override a hard constraint. Unknown values must remain distinguishable from negative evidence. An uncalibrated score must not be interpreted as a probability of success.

LLM judgments can propose missing branches or candidate mappings; direct observations and independently validated results remain separate evidence channels. A disagreement between structural and LLM evaluations is an evaluation residual, not automatically an error on either side.

## 7. Utilization and maturation contracts

The utilization contract specifies what a provisional transfer may do before it matures. Example execution modes are offline reasoning, simulation, shadow execution, bounded reversible trials, and validated deployment. These are permissions, not necessarily a universal linear sequence.

A trial is admissible only if its hard constraints, authorization, monitoring, stopping conditions, and risk budget are satisfied. High-consequence or irreversible actions may be prohibited regardless of expected information gain.

For calibrated outcome probabilities, a candidate trial-selection objective is:

```text
J(a) = E[task utility | a] + λ E[information value | a]
       - execution cost(a) - expected harm(a)
```

All terms must be expressed on compatible utility scales; lambda controls the value assigned to learning. The objective is evaluated only over admissible actions. Without calibrated probabilities, conservative bounds or ordinal comparisons may be more appropriate. Expected utility does not replace hard safety constraints.

The maturity contract separately defines the scope, acceptance tests, independent validation requirements, and stability criteria for promotion. Repeated success on the same training cases is not sufficient evidence of generalization.

## 8. Lifecycle and feedback architecture

![Growing Provisional Transfer Lifecycle](../figures/Fig-007-Growing-Provisional-Transfer-Lifecycle.png)

*Figure 7. Planned architecture: source retrieval, provisional proposal, governed trial, residual localization, adaptation, independent validation, and lifecycle relay. The figure is a planned repository asset.*

```text
Source Method Retrieval
        |
Target Mapping + Provisional Proposal
        |
Confidence / Risk / Authorization Gate
        |                         
        +-- inadmissible --> defer or reject
        |
Bounded Trial --> Raw Outcome Record
        |
Validation + Residual Localization
        |
        +-- refine --> CDE Delta --> revised proposal
        +-- split  --> narrower applicability branches
        +-- promote --> validated target method
        +-- retire --> preserved failure knowledge
```

Promotion is scoped and version-specific. A mature method may return to a provisional state when its operating context changes. Retirement preserves the record and the reason for retirement. Rollback restores a prior method version where feasible; it does not undo all real-world consequences.

## 9. Bottom-up example: scheduling transfer

Consider a source method that greedily merges compatible delivery routes to reduce vehicle count. The target scene is a synthetic school-transport scheduling problem. Both scenes involve route consolidation, but the target adds maximum ride-time constraints, pickup windows, and vehicle eligibility.

Assume the following illustrative trial results on one synthetic instance. These numbers are constructed for explanation, not measured results.

| Candidate | Vehicles | Maximum ride time | Violations |
|---|---:|---:|---:|
| Native feasible baseline | 10 | 35 min | 0 |
| Unmodified source method | 7 | 58 min | 3 |
| Delta 1: ride-time feasibility gate | 9 | 39 min | 1 |
| Delta 2: eligibility-aware merge gate | 9 | 39 min | 0 |

Assume a 40-minute maximum ride time and separate eligibility constraints. The first transferred method reduces vehicle count but is infeasible. Delta 1 addresses the ride-time residual; Delta 2 addresses a remaining eligibility residual. The last candidate is feasible on this illustrative instance and uses one fewer vehicle than the baseline.

This does not establish superiority over a competent native optimizer. The adaptation must be tested on held-out instances, including tighter time windows, different demand distributions, and scarce eligible vehicles. A fair comparison includes the computational and human costs of adaptation and the quality of the native baseline.

The knowledge acquired is not merely a final route plan. It includes a conditional method: route consolidation may be transferable when target-specific feasibility gates are applied. This conditional statement remains provisional until independently validated.

## 10. Active Rule Maturation through controlled transfer

Transfer intelligence can help a partner Rule SOS grow. Suppose an observational graph proposes a rule: a particular merge operation improves resource efficiency. The graph alone may not distinguish the effect of merging from differences in demand, capacity, or scheduling constraints.

A controlled transfer experiment can select comparable target instances, hold relevant constraints fixed, and compare the proposed operation against a baseline. Boundary cases can vary one candidate condition at a time where feasible. The outcomes supply direct support, counterevidence, or localized uncertainty to the Rule SOS.

```text
Growing Rule SOS --> residual / candidate condition
       ^                         |
       |                  Transfer experiment
       |                         |
       +------- validated outcome evidence
```

This is a candidate mechanism for Active Partner Intelligence Maturation (APIM). The partner does not merely consume a rule; it actively helps acquire evidence that can improve or falsify it. Conversely, refined rules can improve transfer retrieval and trial selection.

Controlled experiments are not universally possible, and a simulator establishes only simulator-scoped evidence unless external validity is separately supported. See [GRMI-008](GRMI-008-Active-Rule-Maturation-through-Controlled-Imitation-and-Transfer.md).

## 11. DGML-IFL Brain Unit relay

A provisional transfer may be distributed across specialized Brain Units:

| Brain Unit | Responsibility |
|---|---|
| Method repository / Servo | Retrieve source methods and prior transfer outcomes |
| Question generation | Identify the next informative residual |
| Method proposal | Produce mappings and candidate deltas |
| Execution | Run only authorized, bounded trials |
| Validation | Assess outcomes against independent contracts |
| IFL / evolution | Localize failures, propose revision, preserve history |

The proposal unit need not solve every downstream uncertainty before relay. It must, however, communicate unresolved conditions, confidence semantics, provenance, and execution restrictions. The receiving unit may decline the proposal or request clarification.

This organization supports asynchronous exploration without allowing exploratory branches to bypass the main execution policy. It also enables learning about which proposal and evaluation methods are effective in which scenes.

## 12. LLM-assisted transfer and delta governance

An LLM can contribute to source-method retrieval, semantic correspondence, hidden-condition discovery, adaptation proposals, evaluation critique, and experiment design. It can also inspect incoming transfer deltas before they enter the interpreted SOS graph.

The architecture separates three layers:

1. Raw observations and execution records.
2. SI and LLM interpretations, including uncertainty and disagreement.
3. Governed, versioned knowledge structures.

An LLM may recommend a new scope or edge interpretation, but it must not erase a valid observation that conflicts with its prior judgment. CDE governs accepted structural changes. Deterministic checks and independent validation govern executable changes. LLM assistance is invoked on demand when its expected contribution justifies its cost.

A recurring successful evaluation pattern may itself become a candidate method in an Evaluation Method SOS. This is a further research direction rather than a demonstrated learning capability.

## 13. Candidate algorithm

```text
function grow_transfer(target, budget, policy):
    candidates = retrieve_source_methods(target)
    queue = propose_mappings_and_deltas(candidates, target)
    while queue not empty and budget remains:
        p = select_candidate(queue)
        assessment = evaluate_typed_confidence(p)
        trial = propose_discriminating_trial(p, assessment)
        if not admissible(trial, policy, budget):
            archive_deferred(p, reason)
            continue
        outcome = execute_bounded(trial)
        append_raw_observation(outcome)
        report = validate(outcome, trial.contract)
        debit_budget(trial, outcome)
        residuals = localize(report, p)
        relay_evidence_to_relevant_rule_sos(report)
        if report.hard_violation:
            stop_and_contain(trial)
            archive_failure(p, report)
            continue
        if independent_maturity_gate(p, report):
            promote_scoped_version(p)
        else:
            revisions = propose_constrained_deltas(p, residuals)
            queue.add(admissible_revisions(revisions))
    return versioned_transfer_records_and_open_residuals
```

The pseudocode assumes execution-time monitors that can stop a trial as soon as a violation is detected, not merely after post-hoc validation. Budget includes compute, elapsed time, human effort, and permitted exposure. Duplicate candidate detection, finite branching, and explicit termination rules are necessary for implementation. No executable implementation is claimed here.

## 14. MVP and evaluation design

The first MVP should use a deterministic synthetic scheduling or constrained search environment with reproducible instances and known feasibility checks. It should avoid high-stakes deployment.

Compare four policies under matched budgets and identical target instances:

| Policy | Description |
|---|---|
| Native | Solve without source transfer |
| Mature-only | Reuse only methods already validated for the target scope |
| Fixed transfer | Apply a retrieved source method without adaptive learning |
| Growing transfer | Governed trials, residual-driven deltas, independent promotion |

Fixed transfer must remain sandboxed. All policies use the same hard feasibility requirements. Record initial source information, random seeds, trial budgets, stopping rules, and holdout partitions. Separate development cases from final evaluation cases.

Primary measures are feasible solution rate, target objective quality, total search and adaptation cost, time to first feasible solution, and cumulative utility under a common budget. Secondary measures include negative-transfer rate, residual localization accuracy on injected defects, held-out generalization, number of useful method deltas, and rule-evidence improvement.

Ablations should remove residual-directed trial selection, LLM assistance, or partner evidence relay one at a time. Report failed trials and uncertainty, not only successful examples. Compare against random admissible probing and a competent native solver. A result showing no advantage is a legitimate research outcome.

## 15. Testable hypotheses

| ID | Hypothesis | Falsification condition |
|---|---|---|
| GPTI-H1 | Residual-directed adaptation reduces target search cost relative to fixed transfer and random probing. | No reproducible improvement under matched budgets and comparable feasibility. |
| GPTI-H2 | Governed provisional utilization improves cumulative utility in selected time-constrained scenes. | Waiting or native solving consistently matches or exceeds utility after full costs. |
| GPTI-H3 | Explicit scope and delta contracts reduce negative transfer on held-out scenes. | No reduction in failure or an unacceptable increase in cost. |
| GPTI-H4 | Controlled transfer provides useful evidence for Rule SOS refinement. | Evidence fails to improve held-out rule discrimination or increases false confidence. |
| GPTI-H5 | On-demand LLM critique improves localization in semantically complex cases. | No net improvement after accounting for errors, latency, and cost. |

These hypotheses are conditional, not universal claims. Effect sizes, sample sizes, statistical analysis, and acceptance criteria should be fixed before confirmatory experiments.

## 16. Engineering invariants and open residuals

The proposed architecture preserves the following invariants:

- Source validity never automatically establishes target applicability.
- Every execution is authorized by a scene-specific contract.
- Hard constraints cannot be compensated by high aggregate scores.
- Raw outcomes, failures, and provenance remain preserved.
- Unknown evidence is not equivalent to counterevidence.
- Method revisions are versioned and traceable to residuals.
- Promotion requires independent validation within a declared scope.
- LLM judgments are distinguishable from direct observations.
- Trial and search budgets are finite and enforced.
- Partner maturation may refine, split, reject, or retire a rule; it need not increase its confidence.

Open research residuals include the selection of source-method granularity, the discovery of useful target mappings, the identifiability of failure causes, the valuation of information, the calibration of transfer confidence, and the cost of maintaining evolving applicability scopes. The relationship to transfer learning, case-based reasoning, analogical problem solving, safe exploration, and automated algorithm configuration requires systematic literature comparison. This paper does not claim novelty over all such approaches.

## 17. Repository integration and relay

The following companion files define the intended research interfaces. Links to assets not yet generated are planned repository links.

- [GRMI-002 — Shared Digital Kernel](GRMI-002-A-Shared-Digital-Kernel-for-Transfer-and-Syllogistic-Inference.md)
- [GRMI-003 — Transfer SOS versus Rule SOS](GRMI-003-Transfer-SOS-versus-Rule-SOS.md)
- [GRMI-006 — Confidence Scoring Trees](GRMI-006-Confidence-Scoring-Trees-for-Growing-Rules.md)
- [GRMI-009 — Growing Method Learning](GRMI-009-Growing-Method-Learning-and-Provisional-Method-Proposals.md)
- [SPEC-005 — Controlled Imitation and Transfer Experiment](../specs/SPEC-005-Controlled-Imitation-and-Transfer-Experiment.md)
- [SPEC-006 — Provisional Method Proposal and Validation](../specs/SPEC-006-Provisional-Method-Proposal-and-Validation.md)
- [SPEC-008 — Growing Intelligence Lifecycle and Relay](../specs/SPEC-008-Growing-Intelligence-Lifecycle-and-Relay.md)
- [EX-005 — Controlled Transfer for Active Rule Maturation](../examples/EX-005-Controlled-Transfer-for-Active-Rule-Maturation.md)
- [EXT-001 — Active Partner Intelligence Maturation](../extensions/EXT-001-Active-Partner-Intelligence-Maturation.md)
- [EXT-005 — Learning the Methods of Evaluation](../extensions/EXT-005-Learning-the-Methods-of-Evaluation.md)
- [Validation Roadmap](../research/VALIDATION-ROADMAP.md)

Potential cross-repository relays include IBMT for transfer mechanics, CEVI for equivalence contracts, SIF for structural composition, CDE for constrained evolution, AQSI for residual-directed questions, DGML-IFL for method-learning relay, and UIERU for partner intelligence evolution. These are conceptual integration proposals, not assertions of implemented interoperability.

## 18. Conclusion

Growing Provisional Transfer Intelligence treats an incompletely supported transfer as a governable learning object. It preserves the advantage of source-method reuse without assuming that source success guarantees target success. Controlled trials can discover missing conditions, expose negative transfer, and produce reusable adaptation knowledge. Their outcomes can also help partner Rule SOS structures mature.

The proposed transition is from transferring finished methods to learning methods through transfer. Its practical value depends on whether the information acquired justifies the cost and risk of acquisition, and whether the resulting methods survive independent validation.

> Transfer what is supported. Localize what is missing. Learn through bounded practice. Promote only what survives validation.

---

*GRMI research series — specification-first, residual-first, and open to collective learning and relay.*
