# EX-006 — Provisional Method Learning under Competition

**Growing Rule and Method Intelligence (GRMI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | **Status:** Synthetic executable example | **License:** Apache-2.0

## 1. Purpose

This lab examines whether a promising but immature method can create competitive value before full maturation, while producing evidence that accelerates subsequent learning. It connects GRMI-004 and GRMI-009 to SPEC-004, SPEC-006 and SPEC-008. The hypothesis is conditional: bounded early utilization may outperform waiting when opportunities expire, failures are reversible, and execution yields informative evidence. It is not a universal preference for early action.

## 2. Scenario and assumptions

A scheduling service receives eight successive opportunities to consolidate school-bus routes. All operations in this example are simulated; no student or actual vehicle is exposed to experimental risk. Each opportunity expires at the end of its round. The incumbent method is safe and yields zero *incremental* utility. A candidate consolidation method can yield 12 utility units on success or lose 18 on failure. These units are arbitrary, not monetary estimates.

The candidate is initially incomplete: its turnaround-delay handling has not been validated. A bounded pilot can limit the loss to 4 units, capture 6 units on success, and costs 1 unit regardless of outcome. A separate offline test costs 2 units and captures no opportunity value. All three strategies start with the same candidate, access to the same simulator and the same eight opportunities.

## 3. Lab A — Method proposal and contract

The Method Proposal Brain Unit retrieves an existing method M0 and proposes M1 = M0 + Delta, where Delta introduces route consolidation but leaves turnaround-delay handling as an explicit residual. The initial heuristic confidence score is 0.72; it is not a calibrated probability. Illustrative utilization and maturity review thresholds are 0.65 and 0.85. Neither threshold alone authorizes execution.

```yaml
proposal_id: M1-v1
parent_method: M0
method_delta: route_consolidation
confidence:
  epistemic_score: 0.72
  transfer_score: null
  maturity_status: PROVISIONAL
residuals:
  - id: R-turnaround
    question: Does turnaround delay invalidate the predicted merge?
    owner: falsification_and_iteration
utilization_contract:
  environment: simulator_only
  max_pilot_loss: 4
  cumulative_pilot_loss_budget: 8
  max_pilot_rounds: 4
  hard_gates: [capacity, ride_time, reversibility, independent_review]
  fallback: M0
validation_contract:
  minimum_diagnostic_observations: 4
  require_repair: true
  require_independent_holdout: true
  holdout_fixture: H1
  promotion_scope: synthetic_fixture_family
```

The loss budget covers adverse pilot outcomes; execution fees are accounted for separately. A production contract would also reserve worst-case outstanding exposure, include all relevant costs and require appropriate authorization. Unknown hard-gate status blocks execution.

## 4. Lab B — Three competing policies

**Mature-only (MO):** run four offline diagnostic tests, repair the method and complete a separate holdout review before deployment. Opportunities during testing expire.

**Governed provisional (GP):** run four bounded pilots if all gates and remaining budgets permit. Capture diagnostic evidence from each pilot, repair the method and perform the same independent holdout review. A failed pilot triggers residual review before another pilot is authorized.

**Ungoverned early (UE):** deploy the incomplete method at full scale from the first round. For fairness, it receives the same diagnostic observations and the same repair and holdout opportunity after round four. Its distinguishing feature is the absence of bounded early exposure, not an artificial inability to learn. It is a simulation comparator only.

All policies pay the same 3-unit repair and holdout cost at the end of round four. In this fixture, the repair succeeds and the holdout passes. A failed holdout would block mature deployment for governed policies. The fixture assumes offline tests and pilots reveal equivalent diagnostic information; this is an experimental assumption, not an established result.

## 5. Shared fixture and accounting

The pre-repair potential outcomes for rounds 1–4 are success, failure, success, failure. After repair, the shared potential outcomes for rounds 5–8 are success, success, failure, success. The remaining failure illustrates that scoped maturity is not infallibility. It is treated as an ordinary bounded-in-model outcome rather than a hard-gate violation; a real system must distinguish the two and suspend when required.

The holdout H1 is a separate fixture, not one of the eight scored opportunities. Its successful outcome is stipulated for this deterministic example. The simulator's independent validator is logically separated from the proposer; organizational independence is not demonstrated.

| Round | Potential outcome | MO net | GP net | UE net |
|---:|---|---:|---:|---:|
| 1 | Success | -2 | 5 | 12 |
| 2 | Failure | -2 | -5 | -18 |
| 3 | Success | -2 | 5 | 12 |
| 4 | Failure; repair/review | -5 | -8 | -21 |
| 5 | Success | 12 | 12 | 12 |
| 6 | Success | 12 | 12 | 12 |
| 7 | Failure | -18 | -18 | -18 |
| 8 | Success | 12 | 12 | 12 |
| **Total** | | **7** | **15** | **3** |

The totals are computed by the reference implementation below. Net utility includes execution costs and repair/review costs. Do not subtract expired opportunity value again: it is already absent from realized utility.

## 6. Lab C — Competitive advantage and its boundary

Let s and f denote the numbers of successful and failed early opportunities, n=s+f. With pilot reward g, pilot loss l, pilot fee c, offline test cost t, full-scale reward G and loss L, the early-phase differences are:

```
GP - MO = s*g - f*l - n*c + n*t
GP - UE = s*(g-G) + f*(L-l) - n*c
```

These identities require identical downstream performance and common repair costs. GP beats MO when the incremental pilot return plus avoided offline costs is positive. GP beats UE when avoided failure losses exceed forgone upside and pilot fees. With the fixture parameters, GP gains 8 units over MO and 12 over UE. If all early opportunities succeed, UE can outperform GP; if pilot failures are sufficiently costly or offline tests are much cheaper, MO can outperform GP.

For a hypothetical calibrated success probability p, expected pilot utility per round is p*g - (1-p)*l - c. It exceeds offline testing utility -t when p > (l+c-t)/(g+l), provided g+l>0. Here the threshold is 0.30. This calculation does not establish authorization, does not include differences in information quality, and MUST NOT substitute the heuristic score 0.72 for p.

## 7. Lab D — Learning and relay

The pilot's failure evidence is returned to the Validation SOS and Transfer SOS with the original method version, context and episode ID. The Rule SOS receives a typed interpretation suggesting turnaround delay as a missing condition. AQSI requests a matched test; ARM-CIT can design it under SPEC-005. The Falsification and Iteration Brain Unit proposes a repair, M2 = M1 + Delta_turnaround. The Engineering Implementation Brain Unit implements the repair, and an independent validation role reviews H1 before scoped promotion.

The fixture compresses repair and review into one end-of-round event. It does not claim that four observations are generally sufficient. A repair must create a new version; historical failures remain attached to M1 and cannot be silently relabeled as M2 successes. The repository records the new method, its validation scope, unresolved residuals and dependencies.

```mermaid
flowchart TD
 A[Method Repository] --> B[Problem Slicing]
 B --> C[Method Proposal]
 C --> D{Contract gates pass?}
 D -->|No| E[Fallback or offline probing]
 D -->|Yes| F[Bounded implementation]
 F --> G[Independent validation and archive]
 G --> H[Falsification and iteration]
 H --> C
 G --> I{Promotion review}
 I -->|Pass| A
 I -->|Fail| H
```

## 8. Confidence and lifecycle governance

Keep epistemic confidence, transfer confidence, utilization readiness and maturity status separate. The candidate's score may remain unchanged after a pilot if evidence is inconclusive. A failure can reduce confidence while increasing knowledge. Promotion requires scope-specific validation and resolution of blocking residuals; no automatic numerical increment is specified. CDE transactions preserve version lineage and invalidate dependent assessments when relevant definitions change.

Pilot execution is stopped if the next worst-case loss would exceed the remaining budget, the pilot count is exhausted, a hard gate fails, or an independent reviewer suspends the contract. The incumbent remains available. In a concurrent system, budget reservations must be atomic; the sequential fixture does not implement concurrency.

## 9. Executable Python 3 reference

The following dependency-free code implements the accounting fixture and basic budget gates. Save the code as `ex006.py` and run `python3 ex006.py`. It is not a route optimizer or a production governance engine.

```python
from itertools import product

EARLY = (True, False, True, False)
LATE = (True, True, False, True)

def pilot_allowed(loss_used, count, gates=True, budget=8, loss=4):
    return gates is True and count < 4 and loss_used + loss <= budget

def simulate(policy, early=EARLY, late=LATE, holdout=True):
    assert policy in ('MO', 'GP', 'UE')
    ledger = []
    loss_used = count = 0
    for ok in early:
        if policy == 'MO':
            net = -2
        elif policy == 'GP':
            if pilot_allowed(loss_used, count):
                count += 1
                loss_used += 0 if ok else 4
                net = (6 if ok else -4) - 1
            else:
                net = -2  # authorized offline diagnostic fallback
        else:
            net = 12 if ok else -18
        ledger.append(net)
    ledger[-1] -= 3  # repair and independent holdout cost
    for ok in late:
        if holdout:
            ledger.append(12 if ok else -18)
        else:
            ledger.append(0)  # incumbent fallback, all policies
    return ledger, sum(ledger), loss_used

if __name__ == '__main__':
    for policy in ('MO', 'GP', 'UE'):
        print(policy, simulate(policy))
    mo, gp, ue = [simulate(p)[1] for p in ('MO', 'GP', 'UE')]
    assert (mo, gp, ue) == (7, 15, 3)
    assert gp - mo == 8 and gp - ue == 12
    assert simulate('GP')[2] == 8
    assert not pilot_allowed(8, 2)
    assert not pilot_allowed(0, 4)
    assert not pilot_allowed(0, 0, None)
    assert not pilot_allowed(0, 0, False)
    assert simulate('GP', holdout=False)[0][4:] == [0]*4
    assert simulate('UE', early=(True,)*4)[1] > simulate('GP', early=(True,)*4)[1]
    assert all(simulate('GP', early=e)[2] <= 8 for e in product((False, True), repeat=4))
    print('Reference assertions passed.')
```

## 10. Conformance fixtures

| ID | Condition | Expected result |
|---|---|---|
| CT-01 | Initial score exceeds utilization threshold | Review, not automatic authorization |
| CT-02 | Unknown hard gate | Block pilot |
| CT-03 | Worst-case loss exceeds remaining budget | Offline fallback or stop |
| CT-04 | Pilot count exhausted | No further pilot |
| CT-05 | Pilot failure | Preserve outcome and localize residual |
| CT-06 | Same episode relayed twice | Deduplicate evidence |
| CT-07 | Repair proposed | New method version |
| CT-08 | Holdout fails | No mature deployment |
| CT-09 | Holdout passes but blocking residual remains | No promotion |
| CT-10 | Mature method receives serious counterevidence | Suspend and review |
| CT-11 | Dependency version invalidated | Re-evaluate affected contracts |
| CT-12 | All early opportunities succeed | UE may have higher utility |
| CT-13 | All early opportunities fail | Pilot budget remains bounded |
| CT-14 | LLM suggests higher confidence without evidence | Record judgment separately |
| CT-15 | Opportunity expires during offline testing | No captured opportunity utility |
| CT-16 | Circular partner endorsement | Reject as independent validation |

The Python reference covers accounting and selected gate fixtures only. The remaining fixtures are system-level acceptance criteria, not executed tests.

## 11. Baseline comparison protocol

Extend the deterministic example into a preregistered simulation. Use shared scenario seeds and identical initial method repositories. Vary opportunity arrival rate, deadline, failure severity, pilot informativeness, offline test informativeness, repair latency, environmental drift and resource budgets. Include incumbent-only and adaptive offline/pilot selection baselines. Separate discovery scenarios from held-out evaluation scenarios. Record paired utility differences and uncertainty intervals across independent scenario seeds, not across correlated events within a single episode.

Primary metrics: cumulative incremental utility, worst-case loss, budget violations, time to scoped maturity, missed opportunities, cost per localized residual and held-out performance. Secondary metrics: evidence independence, calibration where probabilities are available, number of invalidated dependencies and computation cost. Report unsuccessful trials and abstentions, not only successful promotions.

## 12. Active partner maturation

The proposal unit supplies a promising candidate and a precise residual; implementation supplies controlled execution capability; validation supplies independent outcome evidence; the repository supplies comparable prior methods. Each partner can actively create learning opportunities for the others. Evaluation methods themselves can be learned by recording which diagnostic tests predicted held-out performance. Partner agreement alone is not evidence of correctness.

## 13. Open residuals and relay

Open questions include how to estimate the information value of a pilot before execution, how to choose risk budgets under uncertain tail losses, how to account for correlated failures and competition-induced drift, and how to decide whether a residual should trigger repair, scope restriction or retirement. The simulator assumes a known repair and equal diagnostic value across strategies; relaxing these assumptions is a priority for the next relay. Real deployment would require domain-specific safety and operational validation.

## 14. Related GRMI assets

- [GRMI-004 — Competitive Value](../papers/GRMI-004-The-Competitive-Value-of-Provisional-Intelligence.md)
- [GRMI-009 — Growing Method Learning](../papers/GRMI-009-Growing-Method-Learning-and-Provisional-Method-Proposals.md)
- [SPEC-006 — Provisional Method Proposal](../specs/SPEC-006-Provisional-Method-Proposal-and-Validation.md)
- [SPEC-008 — Lifecycle and Relay](../specs/SPEC-008-Growing-Intelligence-Lifecycle-and-Relay.md)
- [EX-005 — Active Rule Maturation](EX-005-Controlled-Transfer-for-Active-Rule-Maturation.md)
- [EX-008 — Integrated Loop](EX-008-Integrated-Growing-Rule-and-Method-Learning-Loop.md)

## 15. Closing principle

**Do not wait for maturity when bounded learning is justified. Do not confuse competitive urgency with authorization. Capture the opportunity, preserve the evidence, and mature the method through independent validation.**

From using mature intelligence to cultivating growing intelligence.
