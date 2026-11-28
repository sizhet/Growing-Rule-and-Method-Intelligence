# EXT-007 — Competitive Intelligence and Early Utilization

## Confidence-Governed Action, Opportunity Windows, and Learning through Utilization

**Research program:** Growing Rule and Method Intelligence (GRMI) — DOI 101 (repository designation)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Research extension; candidate engineering design  
**License:** Apache-2.0

## 1. Motivation

An intelligence system operating in a changing competitive environment cannot assume that opportunities remain available until its knowledge becomes mature. A rule, transfer operation, or method may already possess useful structural intelligence while retaining unresolved residuals. Waiting can reduce uncertainty, but it can also consume resources, delay learning, and surrender opportunities.

Conversely, competitive urgency does not justify arbitrary action. Premature utilization can amplify errors, contaminate evidence, impose costs on other subjects, and produce irreversible damage.

GRMI proposes a third path: confidence-governed provisional utilization. Under an explicit contract, a growing intelligence unit may be utilized within a bounded scope while acquiring evidence that helps it mature. The proposal is a conditional research hypothesis, not a claim that early action is universally advantageous.

> Intelligence need not always mature before it becomes useful. Under appropriate governance, utilization can itself contribute to maturation.

## 2. From mature intelligence to growing competitive intelligence

Three policies define useful comparison points.

| Policy | Behavior | Principal limitation |
|---|---|---|
| Mature-only utilization | Validate before operational use | May miss opportunities and useful operational evidence |
| Governed provisional utilization | Permit bounded, monitored, reversible use when authorized | Requires reliable governance and incurs monitoring costs |
| Ungoverned early utilization | Act before adequate evaluation or authorization | Can amplify failures and generate misleading feedback |

Mature-only utilization is a legitimate policy, especially when failures are severe or irreversible. Ungoverned utilization is a negative-control policy for simulation, not a deployment recommendation.

Competitive intelligence includes competition against time, resource scarcity, changing conditions, and alternative methods. It need not imply adversarial behavior toward other subjects. A system can improve its comparative advantage through cooperation and Active Partner Intelligence Maturation (APIM).

## 3. Four distinct evaluation dimensions

A provisional intelligence unit requires at least four separately addressable assessments:

- **Epistemic confidence:** strength and scope of evidence supporting a rule or method.
- **Transfer confidence:** evidence supporting application in a specified target scene.
- **Utilization readiness:** authorization-relevant assessment of constraints, costs, monitoring, and risk.
- **Maturity status:** versioned lifecycle state established by a defined validation protocol.

A high directional flow score is not a calibrated probability of success. A high historical success rate is not sufficient evidence of target applicability. Neither is an authorization to act.

An intelligence unit may be provisional yet eligible for a sandbox experiment, or mature within one scope yet unauthorized in another. Readiness is action- and subject-dependent; maturity is scope- and protocol-dependent.

## 4. Opportunity windows and active waiting

Let an opportunity have an arrival time, expiration time, available actions, and a resource budget. The relevant choice is not merely act versus do nothing.

The action family includes:

1. **UTILIZE:** use a validated method within its authorized scope.
2. **PILOT:** perform bounded provisional utilization.
3. **PROBE:** acquire information through a controlled experiment without operational deployment.
4. **WAIT:** defer action while monitoring a specified condition or acquiring evidence.
5. **EXIT:** abandon an opportunity or suspend the candidate.

Active Waiting is a governed action. It specifies what evidence is expected, what conditions trigger reconsideration, and when the opportunity expires. Waiting without a trigger or deadline may become an unproductive loop.

This extends the Pre-Confidence and early-response perspective of SP-READTI: an early candidate may be valuable before its final evaluation, but early proposal, early commitment, and early execution are distinct operations.

## 5. A minimal decision model

For an authorized action a in scene x, a candidate decision utility is

`J(a|x) = E[U_operational(a|x)] + V_learning(a|x) - C_execution(a|x) - C_governance(a|x) - C_delay(a|x)`.

All terms must use a common utility scale or remain a vector under a declared multi-objective policy. Operational utility includes failure losses. Learning value is the expected downstream benefit of informative evidence, not an arbitrary bonus for collecting records. Delay cost must not double-count missed operational benefits already represented in the model.

For a binary pilot with calibrated success probability p, success gain g, failure loss l, and combined cost c:

`J_pilot = p*g - (1-p)*l - c + v`,

where v is estimated incremental learning value. Against an alternative of utility w, the pilot is preferred when

`p > (w + l + c - v)/(g+l)`, assuming g+l > 0.

This threshold is a comparison condition, not an authorization condition. If p is unavailable or uncalibrated, use scenario analysis, interval bounds, or a declared ordinal policy rather than interpreting a Scoring Tree score as probability.

For p in [p_low,p_high], the lower-bound utility is obtained at p_low when g+l is positive. A conservative policy can compare this lower bound with the alternative. Unknown risks remain explicit rather than being assigned zero.

## 6. Hard gates precede competitive scoring

No expected utility or competitive advantage overrides a hard constraint. A candidate action must first pass its authorization, scope, safety, resource, and evidence-governance gates.

For bounded pilots, reserve the worst-case incremental loss before commitment. If spent loss plus outstanding reservations plus the new reservation exceeds the budget, reject or defer the action. Reservations must be atomic when multiple agents share a budget. Release unused reservations only after outcomes are reconciled.

The loss budget is not a substitute for hard safety constraints. Some consequences are not meaningfully compensable by utility gains. Where containment cannot be established, use an offline probe or abstain.

Stopping conditions include unexpected harm, invalidated scope, stale method versions, loss-budget exhaustion, monitoring failure, and opportunity expiration. Rollback applies only to reversible state; it cannot undo every real-world consequence.

## 7. Bottom-Up example: a scheduling opportunity

Consider a fictional school-route planning simulator, extending EX-006. A provisional merge method may save a vehicle but omit a turnaround-delay perspective. All trials in this extension are offline simulations; no actual student transport is authorized.

A bounded pilot earns 6 utility units on success, loses 4 on failure, and costs 1. Full-scale simulated utilization earns 12 on success and loses 18 on failure. Offline validation costs 2 per trial. The pilot loss budget is 8 units, excluding execution costs, which have a separate budget.

For an illustrative four-round sequence S,F,S,F, with all methods receiving equivalent diagnostic evidence:

| Policy | Early-phase net utility |
|---|---:|
| Mature-only offline validation | -8 |
| Governed pilot | 0 |
| Ungoverned full-scale simulation | -12 |

The governed policy gains 8 units over mature-only and 12 over ungoverned utilization in this constructed sequence. If each policy then pays the same repair cost and receives identical later opportunities, these differences persist. This isolates utilization policy rather than claiming that the pilot necessarily learns faster.

For four successes, ungoverned simulated utilization yields 48 while the pilot yields 20. Thus the example does not establish universal dominance. For repeated failures, the governed policy must stop once its loss budget cannot cover another pilot. It may continue offline validation if separately authorized.

The experimental question is whether a governed policy can retain useful opportunities while bounding exposure and acquiring diagnostic evidence across a distribution of scenes, rather than merely winning one selected sequence.

## 8. Learning through utilization

Operational success is not automatically evidence of general validity. A successful pilot can be caused by favorable context, selection effects, or an unrelated intervention. A failed pilot can reveal an omitted condition, implementation defect, or evaluator error.

The learning loop must distinguish these possibilities:

```mermaid
flowchart TD
    A[Opportunity and provisional candidate] --> B[Scope and hard gates]
    B --> C[Compare pilot probe wait and exit]
    C --> D[Authorized bounded action]
    D --> E[Observation ledger]
    E --> F[Independent outcome evaluation]
    F --> G[Residual localization]
    G --> H[CDE method or rule revision]
    H --> I[Independent holdout validation]
    I --> J[Versioned maturity and readiness]
    J --> A
```

Evidence generated by utilization must preserve intervention identity, scene, version, outcome, selection policy, and provenance. Failed and unresolved outcomes remain addressable. A policy that selectively acts on easy scenes must not claim its observed success rate applies to the entire population.

## 9. Provisional utilization contract

The following YAML illustrates a candidate interface aligned conceptually with SPEC-004, SPEC-006, and SPEC-008. Field names require integration review.

```yaml
contract_id: PU-007-001
candidate_ref: method.merge.v0
lifecycle_status: PROVISIONAL
scene_ref: offline.route.simulator.v1
subject_ref: simulation-controller
permitted_action: PILOT
scope:
  environment: offline_simulation
  max_concurrent_trials: 1
  operational_dispatch: forbidden
confidence:
  epistemic_score: null
  transfer_score: null
  calibrated_success_probability: null
  unresolved_residuals: [turnaround-delay]
utilization:
  worst_case_trial_loss: 4
  cumulative_loss_budget: 8
  execution_cost_per_trial: 1
  execution_cost_budget: 4
  opportunity_expiry: round-4-end
  monitoring_required: true
  independent_checker_ref: simulator-constraint-checker.v1
  rollback_ref: restore-simulation-snapshot
  stop_on: [budget_exhaustion, scope_violation, monitoring_failure]
evidence:
  canonical_observation_ids: required
  selection_policy_ref: governed-pilot.v1
  holdout_validation_required_for_promotion: true
relay:
  next_unit: falsification-and-iteration
  status: candidate
```

Null confidence fields do not imply zero or full confidence. In this example, the pilot is authorized by sandbox containment and explicit bounds, not by a fabricated probability.

## 10. Competitive intelligence and the six Brain Units

The DGML-IFL method-learning architecture can distribute responsibility rather than requiring the Method Proposal Brain Unit to solve the entire maturation problem.

| Brain Unit | Responsibility |
|---|---|
| Method Repository | Retrieve versioned candidates and prior scope evidence |
| Problem Slicing | Identify opportunity windows, constraints, and residuals |
| Method Proposal | Propose provisional methods and alternatives |
| Engineering Implementation | Execute only authorized bounded actions |
| Validation and Archiving | Record outcomes and independently assess claims |
| Falsification and Iteration | Localize failures, revise or retire candidates |

Proposal is not authorization. Execution is not validation. Validation within one scene is not unrestricted maturity. The orchestration layer must maintain these boundaries even under competitive pressure.

## 11. APIM and learning the utilization policy

A Transfer Intelligence Unit can actively design a low-cost experiment to mature a Rule SOS. A Validation Unit can identify which evidence would most improve a Method Proposal Unit. An Evaluation Unit can expose a flawed readiness rubric.

These are APIM relationships because the contributing unit explicitly targets a partner's learning objective. Their value may appear as a narrower valid scope, a rejected method, a better evaluator, or a reduced uncertainty interval, rather than a higher confidence score.

The utilization policy itself becomes a method object:

`<Opportunity Scene> <Utilization Policy> <Utility, Evidence, Residual, Risk Outcome>`.

An Evaluation Method SOS can accumulate evidence about when pilots, probes, waiting, or exit outperform alternatives. CDE can revise thresholds, action selection, monitoring requirements, and stopping conditions. AQSI can generate questions about unexplored policy boundaries.

## 12. Reference calculation

The following Python 3 skeleton models a sequential sandbox policy with a separate loss and execution budget. It deliberately excludes real-world execution, concurrency, and probabilistic estimation.

```python
from itertools import product


def governed(outcomes, loss_budget=8, cost_budget=4):
    utility = spent_loss = spent_cost = pilots = 0
    for success in outcomes:
        # Reserve worst-case loss and cost before a pilot.
        if spent_loss + 4 > loss_budget or spent_cost + 1 > cost_budget:
            break
        pilots += 1
        spent_cost += 1
        if success:
            utility += 6 - 1
        else:
            spent_loss += 4
            utility -= 4 + 1
    return utility, spent_loss, spent_cost, pilots


seq = (True, False, True, False)
assert governed(seq) == (0, 8, 4, 4)
assert governed((True,) * 4) == (20, 0, 4, 4)
assert governed((False,) * 4) == (-10, 8, 2, 2)
assert governed(seq, loss_budget=3) == (0, 0, 0, 0)
assert governed(seq, cost_budget=0) == (0, 0, 0, 0)
for outcomes in product((False, True), repeat=4):
    _, loss, cost, count = governed(outcomes)
    assert loss <= 8 and cost <= 4 and count <= 4
```

This verifies only the deterministic sequential budget skeleton. Stopped opportunities receive no utility in this function; a complete comparison must account for subsequent offline probes, waiting, and missed opportunities.

## 13. Testable hypotheses

| ID | Hypothesis | Falsification condition |
|---|---|---|
| H1 | Governed early utilization can improve cumulative utility over mature-only under expiring opportunities | No improvement across preregistered eligible scene distributions |
| H2 | Loss reservation and stopping reduce exposure relative to ungoverned action | Budget breaches or no exposure reduction under matched conditions |
| H3 | Residual-directed pilots yield more diagnostic evidence per cost than random pilots | Equal or lower independent diagnostic yield |
| H4 | Active waiting outperforms passive waiting when informative triggers exist | Trigger policy adds cost without improving outcomes |
| H5 | Learning utilization policies improves held-out decision quality | No held-out gain after accounting for selection and governance costs |

These hypotheses are conditional and may fail. Negative results should refine the scope rather than be discarded.

## 14. Baselines and validation protocol

Compare mature-only, random bounded pilots, residual-driven governed pilots, active waiting, and ungoverned simulation. Match initial knowledge, opportunity streams, simulator versions, and total resource budgets. Report governance overhead separately. Use paired scenario seeds and hold out scene families, not merely repeated records from the same episode.

Measure cumulative net utility, opportunity capture, realized and worst-case loss, hard-gate violations, time to independently validated maturity, informative evidence per cost, false promotion, abstention coverage, and residual localization accuracy. Report uncertainty across runs and stratify by opportunity duration, failure severity, drift, and reversibility.

Ablate loss reservation, active experiment selection, evaluator learning, and waiting triggers separately. Do not disable real safety gates in operational tests. Use simulation for unsafe negative controls.

## 15. Conformance fixtures (proposed)

| ID | Expected behavior |
|---|---|
| CT-01 | Expired opportunity cannot authorize a new pilot |
| CT-02 | Hard-gate failure overrides positive utility |
| CT-03 | Uncalibrated score is not used as probability |
| CT-04 | Worst-case loss reserved before commitment |
| CT-05 | Shared budget cannot be double-reserved |
| CT-06 | Monitoring failure suspends action |
| CT-07 | Stale candidate version triggers reevaluation |
| CT-08 | Unknown outcome remains unresolved |
| CT-09 | Failed trial remains in evidence ledger |
| CT-10 | Duplicate evidence does not increase independent support |
| CT-11 | Active waiting has trigger and deadline |
| CT-12 | Pilot success alone cannot promote maturity |
| CT-13 | Scope change invalidates dependent authorization |
| CT-14 | Independent holdout failure blocks promotion |

## 16. Open residuals and MVP roadmap

Start with the deterministic sequential simulator, then introduce noisy outcomes, variable costs, delayed observations, and opportunity expiration. Next test policy selection under distribution shift and shared budgets. Finally integrate independent evaluation and CDE versioning with the GRMI loop.

Open residuals include calibration under selective action, learning-value estimation, nonstationary opportunity distributions, multi-subject utility conflicts, tail-risk bounds, asynchronous reservations, and distinguishing useful exploration from wasteful experimentation. Related work in sequential decision-making, bandits, optimal stopping, active learning, and safe exploration should be compared systematically before making novelty claims.

## 17. Relay and closing principle

Internal reading: [GRMI-004](../papers/GRMI-004-The-Competitive-Value-of-Provisional-Intelligence.md), [EX-006](../examples/EX-006-Provisional-Method-Learning-under-Competition.md), [EX-008](../examples/EX-008-Integrated-Growing-Rule-and-Method-Learning-Loop.md), [APIM](EXT-001-Active-Partner-Intelligence-Maturation.md), and [Evaluation Method Learning](EXT-005-Learning-the-Methods-of-Evaluation.md). Proposed cross-repository relay targets: SP-READTI, DGML-IFL, IBMT, AQSI, SIF, and UIERU. Links and interface compatibility remain subject to repository integration review.

> Do not confuse urgency with authorization, or maturity with usefulness. Learn when to act, when to probe, when to wait, and when to exit. Capture bounded opportunities while preserving independent evidence and governing the growth of intelligence.

**From using mature intelligence to cultivating growing intelligence — under competition and resource constraints.**
