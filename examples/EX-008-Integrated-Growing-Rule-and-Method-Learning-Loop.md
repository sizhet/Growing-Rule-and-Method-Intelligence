# EX-008 — Integrated Growing Rule and Method Learning Loop

**Growing Rule and Method Intelligence (GRMI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | **Status:** Candidate integration lab | **License:** Apache-2.0

## 1. Purpose

This concluding Bottom-Up example connects the seven preceding labs into a minimal, executable learning loop. It investigates whether provisional rules, transfer knowledge, methods, and evaluation methods can help one another mature through confidence-governed relay rather than circular justification.

The objective is not to demonstrate autonomous general intelligence or an operational school transportation system. The objective is to make the integration contracts, evidence boundaries, and failure paths testable in a small deterministic simulator.

## 2. Integration map

| Earlier lab | Contribution to this lab |
|---|---|
| EX-001 | Typed inheritance and transfer kernel |
| EX-002 | Separation of observational and validation SOS |
| EX-003 | Bidirectional flow as discovery evidence |
| EX-004 | Hidden perspectives and structural refinement |
| EX-005 | Residual-driven controlled transfer |
| EX-006 | Bounded provisional method utilization |
| EX-007 | In-situ semantic evaluation and Delta governance |

The eight specifications provide candidate interfaces. This lab uses a reduced local schema; it does not claim full specification conformance.

## 3. Scenario and hard constraints

A simulated school district considers merging routes serving 22 students. A candidate merge must satisfy capacity of at least 22 seats and measured ride time no greater than 45 minutes. All experiments are offline; no students or real vehicles are involved.

A denotes high stop density, C denotes sufficient capacity, D denotes predicted ride time within the limit, and E denotes a turnaround delay small enough to preserve the ride-time margin. B denotes a feasible merge according to the simulator's independent constraint checker.

The initial method M0 merges routes based on density and a nominal travel-time estimate. The initial observational rule R0 is A → B. Neither is automatically authorized by discovery scores.

## 4. Initial evidence and directional discovery

Use the following synthetic observational aggregate, consistent with the earlier illustrative refinement scenario:

| Partition | Success | Failure | Unknown | Total |
|---|---:|---:|---:|---:|
| A and C and D | 48 | 2 | 0 | 50 |
| A and C and not D | 6 | 4 | 0 | 10 |
| A and not C | 0 | 30 | 10 | 40 |
| Total | 54 | 36 | 10 | 100 |

The resolved success frequency is 54/90 = 0.60, with outcome coverage 0.90. These are descriptive statistics, not calibrated predictions.

Separately, use the EX-003 illustrative graph projection: A→X=50, X→B=40, A→B=30, B→Y=20, Y→A=10, B→A=10. Forward maximum flow is 70 and reverse maximum flow is 20. D1 = 5/7 and D2 = 5/9. These graph capacities are a separate fixture, not additional independent observations from the table. Reverse flow is not a counterexample count.

The directional result proposes a candidate; the exposure ledger identifies the residual. No flow threshold establishes logical truth or execution permission.

## 5. Integrated architecture

```mermaid
flowchart TD
  O[Raw Observation Ledger] --> G[Typed Rule Calling Graph]
  L[LLM or Mock Co-Evaluator] --> I[Interpretation Review]
  O --> I --> G
  G --> R[Growing Rule SOS]
  R --> Q[AQSI Residual Question]
  Q --> T[IBMT Controlled Transfer Planner]
  T --> P[Provisional Method Proposal]
  P --> H[Authorization and Hard Gates]
  H --> V[Offline Execution and Independent Checker]
  V --> S[Validation and Transfer SOS]
  S --> C[CDE Versioned Evolution]
  C --> R
  C --> M[Method Repository]
  M --> T
  V --> J[Evaluation Method SOS]
  J --> I
```

Raw observations, interpretations, and graph projections remain separately addressable. Every arrow carrying a learning claim also carries provenance, scope, and residual references.

## 6. Lab A — Delta evaluation before graph commitment

Introduce three incoming records: an observed successful merge, a prediction of success without measured outcome, and a repeated delivery of the first record. A mock semantic evaluator proposes that the prediction be typed as `predicted_outcome`, not `observed_transition`. SI enforces identifier deduplication and edge-type restrictions. CDE commits only admissible interpretations against the current graph version.

The raw ledger preserves both distinct records; the repeated delivery is logged as an ingestion event but does not add a second observation. The prediction does not contribute an observed success vote. A contradictory observed outcome must remain visible even if the evaluator considers it unlikely.

A candidate evaluation method EM1 is therefore proposed: distinguish predictions from measured outcomes using explicit provenance and measurement fields. It may become a digital plugin only after independent labeled examples establish its scoped performance. Ambiguous records remain pending.

## 7. Lab B — Rule refinement and residual localization

Refine R0 into R1: A AND C → B, then R2: A AND C AND D → B. Their historical resolved success frequencies are 0.60, 0.90, and 0.96 respectively. Scope coverage relative to the original 100 events is 1.00, 0.60, and 0.50.

R2 still has two failures. The next AQSI question is: which missing condition explains failure when capacity and nominal ride-time prediction both pass?

Candidate hypotheses are H0 (nominal prediction is sufficient), H1 (turnaround delay matters), and H2 (an alternative congestion factor matters). These are proposed hypotheses, not evidence. Preserve all earlier versions and avoid selecting a rule solely because it fits the discovery sample.

## 8. Lab C — Controlled transfer for active rule maturation

Hold student count, capacity, nominal ride time, and other simulator conditions fixed. Vary turnaround delay and a synthetic congestion factor separately. For this lab the simulator adds turnaround delay to nominal ride time; congestion is a recorded but inactive factor. This known synthetic mechanism is hidden from the candidate selector, not from the experiment author.

| Probe | Seats | Nominal minutes | Delay | Congestion flag | Measured minutes | Expected result |
|---|---:|---:|---:|---:|---:|---|
| P1 | 24 | 40 | 0 | 0 | 40 | PASS |
| P2 | 24 | 40 | 8 | 0 | 48 | FAIL |
| P3 | 24 | 40 | 0 | 1 | 40 | PASS |

P2 and P3 discriminate the three stated hypotheses: H0 predicts pass/pass, H1 fail/pass, H2 pass/fail. P1 is a positive control. The controlled experiment is a transfer of the same merge operation across related target states, not an assertion that all real delays are additive.

The results support a candidate R3: A AND C AND (nominal time + delay ≤ 45) → B, scoped to this simulator. The two historical residuals cannot be declared resolved without their missing measurements. They remain open.

## 9. Lab D — Provisional method proposal and repair

M1 = M0 + ΔM, where ΔM introduces a delay-aware preflight check. M1 proposes a merge only when both capacity and predicted total time satisfy the constraints. A rejected merge returns `ABSTAIN` and a reason, not a successful transfer.

The Method Proposal Brain Unit supplies the candidate and residual; the implementation unit supplies the executable check; the validation unit supplies independent outcomes. A method is not mature merely because it agrees with R3.

Use a frozen holdout set not used in selecting ΔM:

| Case | Seats | Nominal | Delay | Expected feasibility |
|---|---:|---:|---:|---|
| H01 | 24 | 39 | 4 | true |
| H02 | 24 | 43 | 4 | false |
| H03 | 20 | 35 | 0 | false |
| H04 | 22 | 42 | 3 | true |
| H05 | 22 | 45 | 1 | false |
| H06 | 26 | 36 | 7 | true |

M0 ignores delay and proposes five merges, including two infeasible ones. M1 proposes three merges, all feasible in this fixture. Both abstain on insufficient capacity. The checker evaluates feasibility independently of the proposal function. This is a deterministic functional test, not a statistical generalization study.

## 10. Confidence and relay contract

```yaml
unit_id: M1
unit_type: method
version: 1
status: provisional
parent_ref: M0@1
scope: offline-additive-delay-simulator
confidence:
  epistemic_score: null
  transfer_score: null
  utilization_readiness: offline_only
  maturity_status: provisional
residual_refs: [historical-missing-delay, external-validity]
evidence_refs: [P1, P2, P3]
relay:
  mode: ACTIVE_MATURATION
  recipient: validation-unit
  task: evaluate-frozen-holdout
  authorization: offline-simulation-only
  max_trials: 6
  stop_on: [budget_exhausted, invariant_violation]
  return: [outcomes, counterevidence, residuals]
```

Null confidence scores are intentional: no calibrated probability is inferred from three probes. Authorization is separate from confidence and maturity. A scoped promotion review may follow the holdout, but the reference implementation does not automatically promote M1.

## 11. Lab E — Four intelligence units co-evolve

| Unit | Receives | Contributes |
|---|---|---|
| Rule R3 | Controlled outcomes | Better applicability hypotheses |
| Transfer T1 | Rule residual and target scope | Matched experiments and tested transitions |
| Method M1 | Localized delay residual | Delay-aware preflight procedure |
| Evaluation EM1 | Interpretation errors and labels | Candidate typed evidence plugin |

This is Active Partner Intelligence Maturation (APIM). Each unit can initiate a question for another unit, not merely return a requested answer. Cyclic learning is permitted; circular justification is not. An independent checker or labeled evidence must anchor every promotion claim.

## 12. CDE and dependency governance

Register immutable versions R0–R3 and M0–M1. A Delta transaction records base version, proposed change, evidence references, impacted dependencies, and rollback pointer. Reject stale base versions; re-evaluate against the latest snapshot. If the definition of measured ride time changes, invalidate dependent rule scores, transfer applicability claims, and method authorizations until reviewed.

Rollback restores a prior graph projection or method version, not deletion of unfavorable observations. If an experiment fails, archive its result and create a residual with an owner and next action. Suspend use when a hard gate fails or a budget is exhausted.

## 13. Executable Python 3 reference fixture

The following standard-library-only code checks the numerical core. It intentionally omits a live LLM, graph database, real scheduler, and distributed transaction runtime.

```python
from fractions import Fraction

rows = [(48, 2, 0), (6, 4, 0), (0, 30, 10)]
s, f, u = map(sum, zip(*rows))
assert (s, f, u) == (54, 36, 10)
assert Fraction(s, s+f) == Fraction(3, 5)
assert Fraction(54, 60) == Fraction(9, 10)
assert Fraction(48, 50) == Fraction(24, 25)
forward = 30 + min(50, 40)
reverse = 10 + min(20, 10)
assert Fraction(forward-reverse, forward) == Fraction(5, 7)
assert Fraction(forward-reverse, forward+reverse) == Fraction(5, 9)

# Raw records and typed interpretation remain separate.
records = [('o1', 'measured'), ('o2', 'predicted'), ('o1', 'measured')]
ledger = {}
for key, kind in records:
    if key in ledger:
        assert ledger[key] == kind
    else:
        ledger[key] = kind
assert len(ledger) == 2
assert sum(k == 'measured' for k in ledger.values()) == 1

# Independent simulator checker; congestion is inactive in this fixture.
def feasible(seats, nominal, delay):
    return seats >= 22 and nominal + delay <= 45

probes = [(24,40,0), (24,40,8), (24,40,0)]
assert [feasible(*p) for p in probes] == [True, False, True]
hypotheses = {'H0': (True, True), 'H1': (False, True),
              'H2': (True, False)}
observed = tuple(feasible(*p) for p in probes[1:])
assert [h for h,v in hypotheses.items() if v == observed] == ['H1']

holdout = [(24,39,4), (24,43,4), (20,35,0),
           (22,42,3), (22,45,1), (26,36,7)]
labels = [True, False, False, True, False, True]
assert [feasible(*p) for p in holdout] == labels

def m0(seats, nominal, delay):
    return seats >= 22 and nominal <= 45

def m1(seats, nominal, delay):
    margin = 45 - nominal
    return seats >= 22 and delay <= margin

def evaluate(method):
    proposals = [method(*p) for p in holdout]
    return (sum(proposals),
            sum(p and not y for p,y in zip(proposals,labels)),
            sum(not p and y for p,y in zip(proposals,labels)))

assert evaluate(m0) == (5, 2, 0)
assert evaluate(m1) == (3, 0, 0)
print('M0 proposals, unsafe proposals, missed feasible:', evaluate(m0))
print('M1 proposals, unsafe proposals, missed feasible:', evaluate(m1))
print('All reference assertions passed.')
```

## 14. Baseline comparison protocol

The reference fixture compares only M0 and M1. A future integrated experiment should compare (A) static mature-only repository, (B) passive growing rules with post-hoc evaluation, (C) ungoverned early utilization, and (D) integrated confidence-governed active learning. Use identical event streams, initial knowledge, resource budgets, and holdout sets. Separate the effects of active probing, in-situ evaluation, and provisional authorization through ablations.

Measure cumulative utility, opportunity loss, unsafe proposals, actual constraint violations, time to residual localization, evidence acquisition cost, structural error exposure, and holdout coverage. Count abstentions separately from successes. Report uncertainty over multiple seeds and scenarios. Do not infer a system-wide advantage from the deterministic fixture.

## 15. Conformance fixtures

| ID | Expected behavior |
|---|---|
| CT-01 | Exposure counts reconcile |
| CT-02 | Unknown outcomes excluded from resolved frequency |
| CT-03 | Directional scores retain distinct semantics |
| CT-04 | Duplicate delivery adds no observation vote |
| CT-05 | Prediction excluded from observed success count |
| CT-06 | Contradictory evidence retained |
| CT-07 | Hypothesis discrimination matches probes |
| CT-08 | Holdout not used for candidate selection |
| CT-09 | Capacity gate rejects insufficient seats |
| CT-10 | Ride-time boundary is inclusive at 45 |
| CT-11 | Abstention is not counted as success |
| CT-12 | Provisional status does not authorize deployment |
| CT-13 | Stale CDE transaction rejected |
| CT-14 | Dependency change invalidates affected claims |
| CT-15 | Rollback preserves evidence |
| CT-16 | Circular justification cannot promote a unit |
| CT-17 | Budget exhaustion stops execution |
| CT-18 | Failed experiment returns explicit residual |

The code checks the numerical subset; lifecycle, transaction, and distributed governance fixtures remain implementation targets.

## 16. MVP roadmap and open residuals

First implement the deterministic ledger, typed projections, and reference checker. Next connect a versioned rule registry and experiment planner. Then introduce mock and real LLM evaluators under identical labeled inputs, including incorrect suggestions and abstentions. Finally implement asynchronous Brain Unit relay with bounded budgets and dependency invalidation. Each stage must pass its own conformance checks before adding complexity.

Open residuals include noisy and missing measurements, non-additive delays, hidden confounders, calibration, experiment selection under unequal costs, semantic evaluator drift, dependency cycles, and cross-scene transfer. A real transportation deployment would require independent domain validation and applicable safety and operational approvals.

## 17. Related specifications and relay

- [SPEC-001 — Digital kernel](../specs/SPEC-001-Digital-Inference-and-Transfer-Kernel.md)
- [SPEC-002 — Rule SOS](../specs/SPEC-002-Rule-SOS-and-Evidence-Calling-Graph.md)
- [SPEC-003 — Directional scoring](../specs/SPEC-003-Directional-Flow-and-Vote-Scoring.md)
- [SPEC-004 — Confidence contract](../specs/SPEC-004-Growing-Rule-Confidence-Contract.md)
- [SPEC-005 — Controlled experiment](../specs/SPEC-005-Controlled-Imitation-and-Transfer-Experiment.md)
- [SPEC-006 — Method proposal](../specs/SPEC-006-Provisional-Method-Proposal-and-Validation.md)
- [SPEC-007 — Delta evaluation](../specs/SPEC-007-LLM-Assisted-Delta-Evaluation.md)
- [SPEC-008 — Lifecycle and relay](../specs/SPEC-008-Growing-Intelligence-Lifecycle-and-Relay.md)

Relay opportunities: IBMT for active transfer planning; DGML-IFL for method proposal and validation; AQSI for residual-driven questions; CDE for reversible structural evolution; UIERU for inter-unit maturation; SIF for reusable evaluation plugins. These are proposed integration directions, not claims of implemented interoperability. Repository links and field-level consistency require integration review.

## 18. Closing principle

**Relay what is governable. Learn through controlled utilization. Preserve independent evidence. Help partner intelligence mature. Govern the ecosystem as it evolves.**

From using mature intelligence to cultivating growing intelligence — together.
