# EX-005 — Controlled Transfer for Active Rule Maturation

**Project:** Growing Rule and Method Intelligence (GRMI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Synthetic bottom-up laboratory; proposed validation protocol  
**License:** Apache-2.0

## 1. Purpose

This example operationalizes Active Rule Maturation through Controlled Imitation and Transfer (ARM-CIT). A Transfer Intelligence Unit actively helps a Rule Intelligence Unit acquire informative evidence, rather than waiting for naturally occurring events. The objective is not to manufacture supporting evidence, but to design conditions under which competing interpretations can be distinguished.

The lab connects GRMI-008, SPEC-004, SPEC-005 and SPEC-008. It continues the school-route consolidation scenario of EX-002 and EX-004. All numerical inputs are synthetic; no student transportation operation is authorized by this example.

## 2. Starting Rule and residual

Let A denote high stop density, C sufficient vehicle capacity, D a pre-execution ride-time prediction within the limit, and B a successful route consolidation satisfying all required constraints.

The discovery history is:

| Rule | Resolved successes | Resolved failures | Unknown | Scope coverage |
|---|---:|---:|---:|---:|
| R0: A → B | 54 | 36 | 10 | 100% |
| R1: A AND C → B | 54 | 6 | 0 | 60% |
| R2: A AND C AND D → B | 48 | 2 | 0 | 50% |

R2 has a descriptive success frequency of 0.96 in the selected historical subset. This is not a calibrated probability of future success. Two remaining failures motivate a new question: does the prediction omit a turnaround delay, and does that delay interact with the available time margin?

The historical records do not establish the answer. A new perspective is a hypothesis, not an observation.

## 3. Lab A — Competing interpretations

Fix the passenger count at 22, capacity at 24, and maximum actual ride time at 45 minutes. Hold route geometry, stop sequence, and all other modeled constraints constant within each matched comparison. Let P be predicted ride time and Z an added turnaround delay, in minutes.

Consider three candidate models:

- H0: actual ride time equals P; Z has no effect.
- H1: actual ride time equals P + Z.
- H2: actual ride time equals P + 2Z.

These models are intentionally simple. They are not exhaustive hypotheses about real transportation. The reference simulator uses H1 as its hidden oracle. In a real experiment, an independent measurement process would replace the oracle, and an outcome inconsistent with all models would open a new residual.

The pass predicate is actual ride time ≤ 45 and capacity ≥ 22. Prediction D must be recorded before execution; it must not be reconstructed from the outcome.

## 4. Lab B — Controlled transfer candidates

The source method consolidates a known feasible route. IBMT retrieves structurally comparable target states and proposes controlled changes in P and Z. The experiment changes one factor at a time within matched pairs wherever possible.

| ID | P | Z | H0 pass | H1 pass | H2 pass | Cost units |
|---|---:|---:|---|---|---|---:|
| E1 | 40 | 0 | yes | yes | yes | 1 |
| E2 | 40 | 2 | yes | yes | yes | 1 |
| E3 | 43 | 2 | yes | yes | no | 1 |
| E4 | 44 | 2 | yes | no | no | 1 |
| E5 | 43 | 0 | yes | yes | yes | 1 |
| E6 | 44 | 0 | yes | yes | yes | 1 |
| E7 | 39 | 3 | yes | yes | yes | 1 |
| E8 | 42 | 1 | yes | yes | yes | 1 |

E3 and E4 are discriminating experiments. E5 and E6 provide matched zero-delay controls. The remaining cases can support replication or check instrumentation, but do not distinguish these three models using the binary endpoint alone.

The candidate pool is fixed before the comparison. Every strategy receives the same pool and unit cost. In the synthetic comparison, matched controls are not charged separately because the simulator is deterministic and the baseline is specified. A real experiment MUST account for controls, replication, measurement and setup costs.

## 5. Lab C — Residual-driven experiment selection

Use a uniform distribution over surviving hypotheses as a toy planning prior, not as a calibrated belief. For experiment e, partition the hypotheses by predicted binary outcome. The expected information gain under a deterministic, noiseless model is the binary entropy of the predicted pass fraction q:

`I(e) = -q log2(q) - (1-q) log2(1-q)`

Terms with zero probability contribute zero. With three hypotheses, E3 and E4 each offer approximately 0.9183 bits. All other initial candidates offer zero bits. Select the largest information gain per cost, breaking ties by experiment ID. After observing E3 PASS, H2 is eliminated. E4 then provides one bit and its FAIL outcome eliminates H0. H1 survives.

This is identification within a specified model class, not proof that H1 is universally correct. A richer observation of actual minutes could distinguish models more efficiently; the binary endpoint is deliberately retained to illustrate the value of targeted experiment selection under a coarse measurement interface.

A general SPEC-005 planning plugin may use `J(e) = wI I(e) + wL L(e) + wU U(e) - wC C(e) - wR R(e)`, with normalized and documented components. Hard constraints are checked before ranking. The toy lab uses only information gain per cost and a fixed admissible pool; it does not claim to validate the full scoring tree.

## 6. Three comparison strategies

1. **Passive Observation:** consume a fixed illustrative event stream E1, E2, E5, E6, E7, E8, E3, E4. No active selection is permitted.
2. **Random Controlled Transfer:** choose a uniformly random permutation of the same eight experiments without replacement. Stop when one model remains or the budget expires.
3. **Residual-Driven Controlled Transfer:** select the most discriminating remaining admissible experiment using the current hypothesis set.

The passive stream is deliberately low-information at the beginning; it is not an empirical model of natural event arrivals. Passive observation may have lower acquisition cost than active intervention in reality. Therefore report event counts and modeled costs separately, and do not infer a universal economic advantage from this fixture.

For the H1 oracle, both E3 and E4 are required to distinguish H1 from the other two models. The passive fixture needs eight observations. The active strategy needs two. For random selection, the stopping position is the maximum of two uniformly selected distinct positions among eight. Its expected value is 2(8+1)/3 = 6. Under a budget of four, the random probability of identification is C(4,2)/C(8,2) = 3/14. These are exact properties of the fixture, not measured field performance.

## 7. Lab D — Rule refinement and independent validation

After discovery, propose R3: A AND C AND (P + Z ≤ 45) → B, within the simulator's declared scope. This is a candidate sufficient condition under the simplified modeled constraints. In a real setting, other constraints may remain unmodeled.

Reserve a disjoint holdout pool:

| ID | P | Z | Actual time under H1 | Expected result |
|---|---:|---:|---:|---|
| V1 | 41 | 3 | 44 | PASS |
| V2 | 42 | 3 | 45 | PASS |
| V3 | 43 | 3 | 46 | FAIL |
| V4 | 45 | 0 | 45 | PASS |
| V5 | 45 | 1 | 46 | FAIL |

Check both predicted success and predicted failure. A failure of the consolidation is not necessarily a failure of the rule prediction. V3 and V5 are outside R3's sufficient-condition scope; their outcomes test the stronger simulator classifier, not the logical converse of R3. Keep discovery and holdout evidence separate. A holdout generated by the same simulator is only internal model conformance, not independent real-world validation. Promotion to an operational mature rule remains unauthorized.

## 8. Experiment and evidence contracts

Illustrative integration payload (field names require alignment with the final SPEC schemas):

```yaml
experiment_id: E4
rule_ref: R2@1
residual_ref: turnaround-delay-hypothesis
mode: boundary_probing
source_state_ref: route-baseline-44
controlled_delta:
  turnaround_delay_minutes: 2
fixed_context:
  passengers: 22
  capacity: 24
  predicted_ride_minutes: 44
  ride_limit_minutes: 45
hypothesis_refs: [H0, H1, H2]
endpoint: consolidation_pass
execution_environment: synthetic_simulator
budget_units: 1
stop_on: [budget_exhausted, constraint_violation, invalid_measurement]
authorization: simulation_only
validation_policy: frozen_endpoint_and_oracle
```

```yaml
evidence_id: synthetic-E4-result
experiment_ref: E4
acquisition_plane: controlled_validation
observed_actual_minutes: 46
outcome: fail
violated_constraint: ride_time
model_consistency: [H1, H2]
provenance: deterministic_fixture_H1
independence_group: simulator-fixture-v1
status: synthetic_only
```

A physical experiment would need independent authorization, appropriate safety review, measurement provenance and rollback or termination conditions. No live trial is required for this MVP.

## 9. Reference implementation

The following Python 3 code uses only the standard library. It exhaustively enumerates random orders rather than estimating their average by Monte Carlo.

```python
from itertools import permutations
from math import log2

pool = {
    'E1': (40, 0), 'E2': (40, 2), 'E3': (43, 2),
    'E4': (44, 2), 'E5': (43, 0), 'E6': (44, 0),
    'E7': (39, 3), 'E8': (42, 1),
}

def predict(h, state):
    p, z = state
    return p + h*z <= 45

def observe(state):
    return predict(1, state)

def update(hs, state, outcome):
    return tuple(h for h in hs if predict(h, state) == outcome)

def information(hs, state):
    q = sum(predict(h, state) for h in hs)/len(hs)
    return -sum(x*log2(x) for x in (q, 1-q) if x > 0)

def run_order(order, budget=8):
    hs = (0, 1, 2)
    trace = []
    for key in order[:budget]:
        outcome = observe(pool[key])
        hs = update(hs, pool[key], outcome)
        trace.append(key)
        if len(hs) <= 1:
            break
    return hs, trace

def active(budget=8):
    hs = (0, 1, 2)
    remaining = set(pool)
    trace = []
    while len(hs) > 1 and remaining and len(trace) < budget:
        key = min(remaining, key=lambda k: (-information(hs, pool[k]), k))
        if information(hs, pool[key]) == 0:
            break
        remaining.remove(key)
        hs = update(hs, pool[key], observe(pool[key]))
        trace.append(key)
    return hs, trace

passive_order = ('E1','E2','E5','E6','E7','E8','E3','E4')
assert run_order(passive_order) == ((1,), list(passive_order))
assert active() == ((1,), ['E3','E4'])
assert active(1)[0] == (0,1)
assert active(0) == ((0,1,2), [])
assert information((0,1,2), pool['E1']) == 0
assert abs(information((0,1,2), pool['E3']) - 0.918295834) < 1e-8
orders = list(permutations(pool))
lengths = [len(run_order(o)[1]) for o in orders]
assert sum(lengths)/len(lengths) == 6
identified = sum(len(run_order(o,4)[0]) == 1 for o in orders)
assert abs(identified/len(orders) - 3/14) < 1e-12
holdout = [(41,3),(42,3),(43,3),(45,0),(45,1)]
assert [predict(1,s) for s in holdout] == [True,True,False,True,False]
assert update((0,1,2), (40,0), False) == ()
print('Reference assertions passed; random mean =', sum(lengths)/len(lengths))
```

## 10. Expected comparison results

| Strategy | Observations to identify H1 | Identification within four observations |
|---|---:|---:|
| Passive fixed stream | 8 | no |
| Random permutation | 6 (exact mean) | 21.43% |
| Residual-driven | 2 | yes |

Do not pool these results with historical rule frequencies. They measure experiment-selection performance on a constructed hypothesis-discrimination task. They do not measure real-world rule accuracy, causal effect or competitive advantage.

## 11. Multi-plane feedback and APIM

```mermaid
flowchart TD
 A[Observational Rule SOS] --> B[Residual Localization]
 B --> C[AQSI Experiment Question]
 C --> D[IBMT Controlled Transfer Proposal]
 D --> E{Authorization and Budget}
 E -->|Approved| F[Controlled Execution]
 E -->|Denied| G[Preserve Residual]
 F --> H[Independent Outcome Review]
 H --> I[Validation SOS]
 H --> J[Transfer SOS]
 I --> K[CDE Rule Refinement]
 K --> A
 J --> D
```

The Rule Unit supplies a localized question and competing interpretations. The Transfer Unit supplies comparable states, feasible operations and controlled deltas. The Validation Unit records the outcome and limitations. The Rule Unit revises its scope, while the Transfer Unit learns which experiments are informative. The same outcome may be referenced by multiple planes, but MUST NOT be counted as multiple independent observations. This is Active Partner Intelligence Maturation (APIM), not circular justification.

## 12. CDE lifecycle

Preserve R2 and its evidence snapshot. Propose R3 as a new version with explicit predicate changes, scope, residuals and dependency references. Evaluate the candidate on the holdout, then commit the version only under the applicable governance policy. Do not erase counterexamples to R2. Invalidate dependent scores when definitions change. If later evidence contradicts R3, suspend affected utilization contracts and reopen localization. A rollback restores a prior structural version, not a false history of observations.

## 13. Conformance fixtures

| ID | Test | Expected behavior |
|---|---|---|
| CT-01 | Fixed capacity and passengers | Matched comparisons preserve both |
| CT-02 | Pre-execution prediction | Frozen before outcome |
| CT-03 | E3 under H1 | PASS; H2 excluded |
| CT-04 | E4 under H1 | FAIL; H0 excluded |
| CT-05 | Zero information experiment | Not preferred by active selector |
| CT-06 | Tie in information score | Deterministic ID tie break |
| CT-07 | Zero budget | No execution |
| CT-08 | One-experiment budget | Unresolved hypotheses preserved |
| CT-09 | Random enumeration | Mean stopping count equals 6 |
| CT-10 | Four-observation random budget | Identification fraction 3/14 |
| CT-11 | Outcome contradicts every model | Open new residual; no forced winner |
| CT-12 | Exact time boundary | 45 passes; 46 fails |
| CT-13 | Holdout leakage | Reject contaminated validation claim |
| CT-14 | Duplicate evidence relay | Deduplicate by provenance |
| CT-15 | Unauthorized physical experiment | Reject execution |
| CT-16 | Structural revision | Preserve old evidence and invalidate dependencies |

The reference code checks the numerical subset. The remaining fixtures specify expected system behavior and require integration tests.

## 14. MVP validation roadmap

Stage 1: reproduce deterministic calculations. Stage 2: introduce measurement noise, unknown outcomes, unequal costs, delayed feedback and additional hypotheses; replace hard elimination with an explicitly justified uncertainty update. Stage 3: compare active selection against random, passive, and simple uncertainty-sampling baselines across preregistered scenario families and seeds. Stage 4: evaluate independent simulator or archived operational datasets with appropriate governance. Report uncertainty intervals, total costs, time to localization, false promotion rate, scope coverage and unresolved residuals. Include cases where active selection performs worse than passive acquisition.

## 15. Open residuals and relay

The hypothesis set may omit the true mechanism. A wrong simulator may produce internally consistent but externally invalid evidence. Intervention costs and risks may dominate information gain. State matching may conceal confounding variables. Binary endpoints may discard valuable continuous measurements. LLM-proposed perspectives may be useful but require independent checking. Active experiments can create selection bias; they must not be pooled blindly with natural event frequencies.

Relay these residuals to [EX-004](EX-004-Hidden-Perspectives-and-Rule-Refinement.md), [SPEC-005](../specs/SPEC-005-Controlled-Imitation-and-Transfer-Experiment.md), [SPEC-008](../specs/SPEC-008-Growing-Intelligence-Lifecycle-and-Relay.md), and the planned [APIM extension](../extensions/EXT-001-Active-Partner-Intelligence-Maturation.md). Repository-relative links are intended for the planned GRMI layout and have not been checked against a complete checkout.

## 16. Closing principle

> Do not manufacture evidence for a rule. Design the conditions that allow evidence to challenge it. Use controlled transfer to help partner intelligence mature.

From using mature intelligence to cultivating growing intelligence.
