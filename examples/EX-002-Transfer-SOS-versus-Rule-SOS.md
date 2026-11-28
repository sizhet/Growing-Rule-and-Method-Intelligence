# EX-002 — Transfer SOS versus Rule SOS

**GRMI — Growing Rule and Method Intelligence**  
**Digital Inference, Provisional Transfer, and Confidence-Governed Evolution**

| Field | Value |
|---|---|
| Authors | Sizhe Tan & GPT-Obot |
| Version | v0.1.0 |
| Status | Proposed Bottom-Up laboratory; not executed |
| License | Apache-2.0 |
| Dependencies | SPEC-001 through SPEC-005, SPEC-007, SPEC-008 |

## 1. Purpose

This laboratory compares two kinds of State–Object–Servo (SOS) knowledge accumulation in the same school-bus routing environment:

- **Transfer SOS:** records the observed outcomes of applying a specified operation to a specified target state under a validation contract.
- **Rule SOS:** accumulates evidence about a potentially reusable relationship among states, operations, outcomes, and contexts.

The central hypothesis is that controlled transfer can produce more directly interpretable evidence than passive rule discovery. Transfer is not inherently free of uncertainty: noisy measurements, incomplete controls, and external validity remain relevant. The comparison concerns evidence acquisition protocols, not an absolute distinction between two data structures.

## 2. Learning objectives

1. Distinguish an observed transition from a general rule.
2. Distinguish directional flow from conditional outcome frequency.
3. Localize a hidden perspective using an exposure ledger.
4. Design controlled transfer experiments that test a rule boundary.
5. Relay positive, negative, and inconclusive outcomes without double counting.
6. Demonstrate how one intelligence unit can actively help another mature.

## 3. Shared routing scene

Consider a simplified school-bus routing problem. Two neighboring routes are candidates for consolidation. The operation `MERGE` combines their stop sequences and constructs a feasible route. The alternative `KEEP` preserves the original routes.

A successful consolidation requires all of the following:

- one fewer vehicle than the original plan;
- passenger load no greater than vehicle capacity;
- every student's ride time at most 45 minutes;
- all required arrival windows satisfied.

The 45-minute bound is a fictional laboratory constraint, not a regulatory assertion. All numbers below are constructed fixtures, not real school transportation data.

Define A as high stop density, B as successful consolidation after an attempted merge, and C as sufficient capacity for the combined passenger load. C is necessary for this particular merge operation but not sufficient for success. Travel time and arrival windows remain separate constraints.

The candidate rule is `A -> B`, interpreted as an empirical proposition about eligible merge attempts, not a deductive implication.

## 4. Lab A — Directly validated transfer

A source case contains 12 and 10 students on neighboring routes. A 24-seat vehicle is available. A previously validated merge method is retrieved for a target case with 13 and 9 students and comparable stop geometry.

| Metric | Source MERGE | Target KEEP | Target MERGE |
|---|---:|---:|---:|
| Vehicles | 1 | 2 | 1 |
| Maximum load | 22 | 13 | 22 |
| Capacity per vehicle | 24 | 24 | 24 |
| Maximum ride time (min) | 39 | 30 | 42 |
| Arrival windows satisfied | yes | yes | yes |

The target merge passes the specified checks. It reduces vehicle count by one while increasing maximum ride time by 12 minutes relative to KEEP. That trade-off is explicitly preserved; success does not mean every objective improved.

A transfer record can therefore state that this method passed this target-specific validation contract. It cannot establish that the method works for every high-density scene.

```yaml
transfer_id: TR-002-A
source_state_ref: ROUTE-SOURCE@1
target_state_ref: ROUTE-TARGET@1
operation_ref: MERGE@1
validation_contract_ref: ROUTING-CHECKS@1
outcome: PASS
vehicle_delta: -1
max_ride_time_delta_minutes: 12
scope: target_fixture_only
evidence_kind: controlled_simulation_fixture
execution_status: illustrative_not_executed
residual_refs: [R-GENERALIZATION, R-RIDE-TIME-TRADEOFF]
```

## 5. Lab B — Passive Rule SOS accumulation

Now consider 100 historical eligible merge attempts with high stop density. Outcomes are recorded as positive, negative, or unknown. The following fixture represents a retrospective ledger.

| Perspective | Positive B | Negative not-B | Unknown | Total |
|---|---:|---:|---:|---:|
| C: sufficient capacity | 54 | 6 | 0 | 60 |
| not-C: insufficient capacity | 0 | 30 | 10 | 40 |
| Total | 54 | 36 | 10 | 100 |

The resolved conditional outcome frequency is 54/90 = 0.60. Outcome coverage is 90/100 = 0.90. Without assumptions about missing outcomes, the success fraction across all 100 exposures lies between 0.54 and 0.64.

The Rule SOS cannot conclude that high density alone is sufficient. It must preserve negative and unknown outcomes, including the distinction between an infeasible merge and an unmeasured outcome.

The capacity predicate is known for every exposure in this fixture. In an actual ledger, unknown capacity must be represented separately rather than assigned to either group.

## 6. Directional flow is not rule validation

Construct an illustrative graph projection with a direct A-to-B edge of capacity 54 and a B-to-A edge of capacity 6, with no alternate paths. The reverse edge represents separately recorded transitions in the reverse direction, not failed merge attempts. Both capacities use the same counting policy and snapshot.

```text
A --54--> B
A <--6--- B
```

The independent maximum-flow queries give F+ = 54 and F- = 6.

- Original directional score D1 = (54 - 6)/54 = 0.888889.
- Symmetric directional score D2 = (54 - 6)/(54 + 6) = 0.80.
- Resolved outcome frequency = 0.60.

The scores answer different questions. The first two characterize directional graph asymmetry; the third describes outcomes among resolved eligible exposures. None is automatically a calibrated probability of success for a new target.

A reverse transition is not an observation of A AND not-B. Missing reverse transitions do not establish a rule. In a larger graph, ordinary maximum flow may also combine edges from incompatible episodes; provenance-aware path checks remain necessary under SPEC-002 and SPEC-003.

## 7. Lab C — Perspective localization

The capacity perspective exposes a large difference:

- C: 54/60 = 0.90 resolved success frequency.
- not-C: 0/30 = 0 resolved success frequency, with 10 unknown outcomes.

This suggests a refined candidate `A AND C -> B`. It does not establish that C is the only relevant factor or that high density causes success. In particular, the 0.90 frequency still includes six failures.

The refined rule covers 60 of the 100 original exposures. A higher within-scope frequency must not hide reduced coverage. The six remaining failures become an explicit residual for travel-time, arrival-window, and other perspective discovery.

```yaml
rule_id: RULE-002
version: 2
antecedent: [HIGH_STOP_DENSITY, SUFFICIENT_CAPACITY]
consequent: SUCCESSFUL_MERGE
status: PROVISIONAL
supersedes: RULE-002@1
resolved_frequency: 0.90
scope_coverage: 0.60
residual_refs: [R-TIME, R-WINDOW, R-SELECTION, R-EXTERNAL-VALIDITY]
```

This is a candidate structural refinement, not an automatically authorized CDE commit. The original rule, its evidence, and its residuals remain addressable.

## 8. Lab D — Controlled imitation and transfer

The Rule SOS relays a question to the Transfer Intelligence unit: does capacity explain the boundary of the candidate merge rule, and what other constraints remain?

Use a deterministic sandbox with a fixed 22-student demand, fixed stop locations, and identical merge implementation. Vary vehicle capacity and a separately controlled travel-time scenario. Arrival windows are satisfied in every fixture. The following are expected test outcomes, not measured results.

| Fixture | Seats | Candidate ride time | Expected merge outcome |
|---|---:|---:|---|
| E1 | 24 | 42 min | PASS |
| E2 | 20 | 42 min | FAIL: capacity |
| E3 | 24 | 49 min | FAIL: ride time |
| E4 | 20 | 49 min | FAIL: both constraints |

The capacity comparison E1/E2 holds the route and time scenario constant. E1/E3 isolates the travel-time scenario. E4 tests the joint violation. An infeasible candidate may be evaluated in the sandbox but must not be dispatched.

The results are deliberately simple: they test whether the implementation enforces the known constraints and whether the proposed rule omits a relevant predicate. They do not establish a causal relationship between stop density and routing success. Testing that relationship would require varying density with a suitable design and controlling other relevant factors.

## 9. Experiment and validation contract

```yaml
experiment_id: ARM-002-D
question_ref: Q-CAPACITY-TIME-BOUNDARY
rule_ref: RULE-002@2
mode: BOUNDARY_PROBING
operation_ref: MERGE@1
environment: deterministic_sandbox
controlled_factors: [demand, stop_geometry, merge_implementation]
varied_factors: [vehicle_capacity, travel_time_scenario]
validation_contract_ref: ROUTING-CHECKS@1
max_trials: 4
real_world_dispatch_allowed: false
stop_on: [budget_exhausted, invalid_fixture, unexpected_side_effect]
validator_role: separate_constraint_checker
result_status: NOT_EXECUTED
```

The validator checks all constraints independently of the proposal's confidence score. A separate checker reduces implementation coupling but does not guarantee statistical independence. Repeated runs of an identical deterministic fixture are reproducibility checks, not independent samples of real-world performance.

## 10. Evidence planes and relay

```mermaid
flowchart TD
    O[Observational SOS] --> R[Growing Rule SOS]
    R --> Q[Residual-driven question]
    Q --> T[Transfer Intelligence]
    T --> X[Controlled sandbox experiment]
    X --> V[Independent validation]
    V --> S[Transfer SOS]
    V --> E[Validation SOS]
    E --> G[CDE-governed rule refinement]
    G --> R
    S --> T
```

The same experiment outcome may be indexed by Transfer SOS and Validation SOS. Both indexes must reference the same canonical observation identifier. Their references must not be treated as two independent votes.

Observational and controlled evidence remain typed and separately queryable. A policy may combine them only when the target estimand, sampling assumptions, and weighting rationale are explicit.

## 11. Confidence-governed maturation

The original rule remains a discovery candidate. The refined rule may be reviewed for provisional sandbox utilization under SPEC-004. Neither directional score nor the four expected fixture outcomes grants mature status.

A further candidate `A AND C AND T -> B`, where T denotes acceptable ride time, may improve constraint completeness. However, if T is measured only after MERGE, using it as a pre-execution predictor would leak outcome information. A deployable proposal must use a pre-execution estimate with explicit uncertainty or perform a candidate-plan feasibility check before dispatch.

The CDE transaction should preserve version lineage, affected dependencies, validation scope, and unresolved residuals. Failed validation may trigger refinement, splitting, suspension, or retirement rather than promotion.

## 12. Active Partner Intelligence Maturation

The transfer unit does more than reuse an existing method. It actively selects informative target states and generates controlled evidence that the Rule SOS needs.

Conversely, the Rule SOS identifies a missing perspective that improves future transfer retrieval. Capacity and travel-time constraints become explicit features of the target-state search.

This is a proposed reciprocal learning mechanism:

- Rule Intelligence helps Transfer Intelligence select informative and applicable targets.
- Transfer Intelligence helps Rule Intelligence acquire interpretable evidence.
- Validation Intelligence checks both claims and preserves counterevidence.

Partner judgments alone cannot justify mutual promotion. Independent observations and validation remain necessary.

## 13. Minimal executable algorithm sketch

```python
# Reference pseudocode; not a tested implementation.
def check_merge(load, seats, ride_minutes, windows_ok):
    violations = []
    if load > seats:
        violations.append('CAPACITY')
    if ride_minutes > 45:
        violations.append('RIDE_TIME')
    if not windows_ok:
        violations.append('ARRIVAL_WINDOW')
    return {'pass': not violations, 'violations': violations}

for fixture in authorized_fixtures:
    result = check_merge(**fixture.inputs)
    observation = append_canonical_outcome(fixture, result)
    index_transfer_sos(observation.id)
    index_validation_sos(observation.id)
    propose_rule_delta(observation.id, base_rule_version)
# CDE review and independent promotion are separate operations.
```

Production execution also requires schema checks, budget enforcement, idempotency, provenance, and authorization. The pseudocode intentionally omits infrastructure details.

## 14. Baselines and evaluation protocol

Compare three acquisition policies using identical initial observational ledgers and equal experiment budgets:

| Policy | Acquisition strategy |
|---|---|
| P0 | Passive observation only |
| P1 | Random eligible sandbox transfer experiments |
| P2 | Residual-driven controlled transfer (ARM-CIT) |

For P0, report elapsed time and naturally acquired observations separately; it has no active experiment allocation. For P1 and P2, use the same eligible fixture pool and per-trial cost model. Evaluate on a held-out set of independently generated scenarios, with no access during candidate refinement.

Measure boundary classification error, false promotion rate, coverage, unresolved residual count, time to a predeclared validation target, and total acquisition cost. Report uncertainty across independent scenario seeds where applicable. Do not claim P2 superiority from the four illustrative fixtures.

## 15. Proposed conformance tests

| ID | Test | Expected result |
|---|---|---|
| CT-002-01 | Valid target merge | PASS for target only |
| CT-002-02 | Capacity violation | FAIL; capacity residual |
| CT-002-03 | Ride-time violation | FAIL; time residual |
| CT-002-04 | Joint violation | Both residuals preserved |
| CT-002-05 | Unknown outcome | Not counted as negative or positive |
| CT-002-06 | Reverse edge | Not counted as rule counterevidence |
| CT-002-07 | Directional score calculation | D1 approximately 0.888889; D2 0.80 |
| CT-002-08 | Exposure calculation | Frequency 0.60; coverage 0.90 |
| CT-002-09 | Perspective refinement | Frequency 0.90; scope coverage 0.60 |
| CT-002-10 | Shared observation indexed twice | One canonical evidence identity |
| CT-002-11 | Sandbox authorization | Real dispatch rejected |
| CT-002-12 | High score without validation | No automatic promotion |
| CT-002-13 | Post-operation predictor leakage | Flagged for review |
| CT-002-14 | Stale rule version | Delta re-evaluated before commit |

These tests are proposed acceptance criteria and have not been executed.

## 16. Open residuals

- How should the system select the most informative perspective under a limited experiment budget?
- How should transfer evidence be generalized across different route geometries and populations?
- How should uncertainty in simulator fidelity propagate into rule confidence?
- When does active experimentation cost more than passive acquisition?
- Can an LLM co-evaluator discover useful missing perspectives without biasing evidence interpretation?
- How should dependent evidence and repeated observations be weighted?

## 17. Repository integration and relay

Read alongside:

- [GRMI-003 — Transfer SOS versus Rule SOS](../papers/GRMI-003-Transfer-SOS-versus-Rule-SOS.md)
- [SPEC-002 — Rule SOS and Evidence Calling Graph](../specs/SPEC-002-Rule-SOS-and-Evidence-Calling-Graph.md)
- [SPEC-003 — Directional Flow and Vote Scoring](../specs/SPEC-003-Directional-Flow-and-Vote-Scoring.md)
- [SPEC-004 — Growing Rule Confidence Contract](../specs/SPEC-004-Growing-Rule-Confidence-Contract.md)
- [SPEC-005 — Controlled Imitation and Transfer Experiment](../specs/SPEC-005-Controlled-Imitation-and-Transfer-Experiment.md)
- [EX-003 — Bidirectional Max Flow Rule Discovery](EX-003-Bidirectional-Max-Flow-Rule-Discovery.md)
- [EX-005 — Controlled Transfer for Active Rule Maturation](EX-005-Controlled-Transfer-for-Active-Rule-Maturation.md)
- [EXT-001 — Active Partner Intelligence Maturation](../extensions/EXT-001-Active-Partner-Intelligence-Maturation.md)

Suggested figure: `../figures/Fig-003-Transfer-SOS-versus-Rule-SOS.png`. Links follow the planned repository structure and may not resolve until all assets are assembled. Example schemas are illustrative subsets; field-level integration review remains required.

## 18. Conclusion

A validated transfer outcome is a scoped fact about a particular operation and target under a particular contract. A growing rule is a broader claim whose evidence may be heterogeneous, incomplete, and perspective-dependent.

The engineering opportunity is to connect the two: use rule residuals to guide controlled transfer, then relay the resulting evidence back into rule refinement. This converts some difficult discovery questions into more tractable validation questions without eliminating the need for broader empirical research.

> Preserve the difference between observation and generalization. Use controlled transfer to acquire informative evidence. Help partner intelligence mature without circular justification.

**From using mature intelligence to cultivating growing intelligence.**
