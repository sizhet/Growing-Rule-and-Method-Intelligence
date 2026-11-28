# EXT-005 — Learning the Methods of Evaluation

**Subtitle:** From LLM-Assisted Judgment to Growing Evaluation Method Intelligence  
**Research program:** Growing Rule and Method Intelligence (GRMI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Research extension; candidate engineering architecture  
**License:** Apache-2.0

## Abstract

An intelligent system needs not only methods for solving problems but also methods for evaluating its solutions, evidence, rules, transfers, and structural changes. Evaluation methods are often treated as fixed infrastructure. This extension proposes that they become first-class objects of method learning. LLM-assisted evaluation can reveal missing perspectives, implicit rubrics, and weaknesses in existing digital evaluators. Through explicit representation, independent validation, controlled transfer, and constrained evolution, useful evaluation methods may become reusable digital capabilities. An Evaluation Method SOS (State–Object–Servo) indexes such capabilities by evaluation scene, applicability, evidence, residual, and validated performance. The objective is not to eliminate semantic judgment, but to develop an adaptive division of labor between semantic and digital intelligence. This proposal connects GRMI, DGML-IFL, IBMT, CDE, AQSI, and Active Partner Intelligence Maturation (APIM). Its comparative advantages remain hypotheses to be tested.

## 1. Motivation: the evaluator is also a learning object

A method may fail because its execution is incorrect, because its applicability was misunderstood, or because the evaluator asks the wrong question. The third failure can persist even when execution and measurement are precise.

For example, a route-consolidation method may be scored by vehicle reduction while its evaluator neglects passenger ride time. Increasing the precision of the vehicle-count score does not repair the missing perspective. The evaluation method itself must evolve.

GRMI distinguishes three learning targets:

| Target | Learning question | Typical result |
|---|---|---|
| Task method | How should this problem be solved? | A new operation or method delta |
| Evaluation method | How should a proposed solution be judged? | A new rubric, predicate, or checker |
| Evaluation governance | When and how should evaluators be selected, tested, or revised? | A new evaluation policy |

These levels are functional roles, not an obligation to construct an infinite hierarchy of evaluators. A small MVP can use a fixed independent test oracle and explicit human-approved acceptance criteria.

## 2. From implicit judgment to explicit method

An LLM may recognize that a proposed rule ignores context without having an immediately executable digital algorithm for that judgment. Its response is a candidate source of evaluation knowledge, not proof that the proposed criterion is correct.

A candidate maturation path is:

1. Observe a useful semantic judgment and retain its input, output, and context.
2. Extract an explicit rubric or candidate predicate.
3. Identify required inputs, units, scope, exceptions, and unknown states.
4. Construct positive, negative, boundary, and adversarial fixtures.
5. Independently compare the candidate with an existing evaluator.
6. Register the validated scope and unresolved residuals.
7. Implement a digital plugin when the method is sufficiently explicit and stable.
8. Monitor drift and reopen learning when the plugin fails outside its established boundary.

Not every judgment should become code. Some require open-world interpretation, expert review, or new observations. A hybrid evaluator can retain these capabilities as on-demand semantic services.

## 3. Evaluation Method SOS

The proposed SOS indexes evaluation scenes rather than merely storing a list of evaluators.

A scene includes the object under evaluation, the evaluation objective, the available evidence, the relevant perspective, the consequence of error, and the required granularity. A method is retrieved through these properties and its validated applicability rather than through textual similarity alone.

Conceptually:

`<Evaluation Scene> <Evaluation Method> <Assessment Outcome>`

An assessment outcome includes the judgment, evidence references, abstentions, cost, and later validation results. It does not automatically constitute a correct assessment.

```yaml
method_id: EM-RIDE-002
version: 0.1.0
status: PROVISIONAL
scene:
  object_type: route_merge_proposal
  objective: ride_time_constraint_screening
  perspective: passenger_ride_time
  granularity: individual_passenger
required_inputs:
  - nominal_ride_minutes
  - turnaround_delay_minutes
  - limit_minutes
output_type: three_valued_predicate
method:
  operation: compare_sum_to_limit
  unknown_policy: ABSTAIN
scope:
  environment: deterministic_sandbox
  assumption: delay_is_additive_and_measured_before_decision
validation:
  status: pending_independent_holdout
  evidence_refs: []
residuals:
  - stochastic_delay
  - measurement_uncertainty
  - passenger_specific_delay
fallback: semantic_review_or_additional_measurement
```

A production record also needs provenance, rubric version, dependencies, test-set identity, measured error rates, cost, and a retirement policy. Field names here are illustrative and require reconciliation with the GRMI specifications.

## 4. Heterogeneous evaluation and disagreement

Evidence-based scores, LLM judgments, and independently validated assessments have different meanings. A semantic judgment is not a measured probability. Agreement between several models does not establish independent evidence, especially when they share training data or prompts.

An Evaluation Residual is an addressable discrepancy between assessments, between a prediction and a later observation, or between the current rubric and the actual decision objective.

A useful residual record identifies the disputed predicate, the competing interpretations, the relevant evidence, the expected resolution procedure, and the consequences of remaining unresolved.

Numeric score subtraction is meaningful only after aligning scales, scope, direction, and semantics. Otherwise the discrepancy should be represented categorically. Unknown is not false; disagreement is not automatically an error by either evaluator.

## 5. Four levels of evaluation learning

| Level | Learning object | Example |
|---|---|---|
| L1 | Score parameters | Adjust a calibrated threshold |
| L2 | Evaluation operation | Replace a nominal-time checker with a delay-aware checker |
| L3 | Evaluation structure | Add a missing branch to a Scoring Tree |
| L4 | Evaluation selection and governance | Learn when to invoke semantic review or request measurement |

L3 may involve Boolean-Compositional Two-Ways CCC, variable granularity, or multiple perspectives. Logical predicates and continuous confidence scores must remain typed. L4 may use an on-demand Servo that chooses between digital evaluation, LLM assistance, controlled probing, and abstention.

## 6. Bottom-up example: learning a better route evaluator

This example extends the synthetic route-consolidation setting of EX-004, EX-005, and EX-008. It concerns a sandbox, not authorization to dispatch real school vehicles.

The existing evaluator E0 checks whether nominal ride time is at most 45 minutes. A semantic critic proposes that turnaround delay should be included. The candidate E1 checks nominal time plus delay against the same limit. The threshold is illustrative, not a regulatory assertion.

The following six fixtures are newly constructed for this extension; they are not claimed to be the same holdout cases used in EX-008.

| Case | Nominal | Delay | Reference outcome | E0 | E1 |
|---|---:|---:|---|---|---|
| H1 | 35 | 4 | PASS | PASS | PASS |
| H2 | 40 | 5 | PASS | PASS | PASS |
| H3 | 42 | 6 | FAIL | PASS | FAIL |
| H4 | 46 | 0 | FAIL | FAIL | FAIL |
| H5 | 38 | 2 | PASS | PASS | PASS |
| H6 | 41 | unknown | UNRESOLVED | PASS | ABSTAIN |

The reference outcomes are stipulated by a deterministic additive-time simulator for this demonstration. They are not independently collected real-world measurements. On five resolved fixtures E0 has four correct classifications and one false acceptance; E1 has five correct classifications. E1 abstains on the unresolved fixture. Abstention is tracked separately rather than counted as a correct resolved classification.

This example demonstrates the mechanism of evaluator revision, not statistical superiority. A real holdout must be isolated from rubric development, and its labels must come from an independent measurement or validated oracle rather than the candidate checker itself.

## 7. Reference evaluator

The following Python 3 skeleton implements the example. It is deliberately narrow: invalid or missing required measurements trigger abstention, and the evaluator does not grant operational authorization.

```python
from math import isfinite

def valid(x):
    return (isinstance(x, (int, float)) and not isinstance(x, bool)
            and isfinite(x) and x >= 0)

def evaluate(nominal, delay=None, limit=45, revised=True):
    if not valid(nominal) or not valid(limit):
        return "ABSTAIN"
    if revised and not valid(delay):
        return "ABSTAIN"
    total = nominal + delay if revised else nominal
    return "PASS" if total <= limit else "FAIL"

fixtures = [(35,4,"PASS"), (40,5,"PASS"), (42,6,"FAIL"),
            (46,0,"FAIL"), (38,2,"PASS"), (41,None,"ABSTAIN")]
resolved = [f for f in fixtures if f[2] != "ABSTAIN"]
assert sum(evaluate(n,d,revised=False)==y for n,d,y in resolved)==4
assert sum(evaluate(n,d)==y for n,d,y in resolved)==5
assert evaluate(41,None)=="ABSTAIN"
assert evaluate(40,5)=="PASS"
assert evaluate(40,5.01)=="FAIL"
assert evaluate(40,-1)=="ABSTAIN"
assert evaluate(float("nan"),0)=="ABSTAIN"
```

## 8. DGML-IFL integration

The six Brain Unit roles can be applied to evaluation methods themselves:

| Brain Unit | Evaluation learning responsibility |
|---|---|
| Method Repository | Retrieve existing evaluators and validation records |
| Problem Slicing | Isolate the disputed assessment and its context |
| Method Proposal | Propose a rubric, checker, or structural delta |
| Engineering Implementation | Implement a versioned candidate evaluator |
| Validation and Archiving | Compare against independent reference outcomes |
| Falsification and Iteration | Localize failures, revise, split, or retire |

A proposal unit need not deliver a mature evaluator. It must deliver a governable candidate with scope, uncertainty, and validation requirements. A separate validation role must not accept the candidate merely because its proposer endorses it.

```mermaid
flowchart TD
    A[Evaluation residual] --> B[Question generation and SOS retrieval]
    B --> C[LLM and SI method proposal]
    C --> D[Explicit rubric and implementation]
    D --> E[Independent validation]
    E --> F{Acceptance gates met?}
    F -->|Yes| G[Versioned Evaluation Method SOS]
    F -->|No| H[Localize and revise or retire]
    H --> B
    G --> I[On-demand evaluation servo]
    I --> A
```

## 9. Active learning of evaluation methods

AQSI can generate questions such as: Which cases distinguish two competing evaluators? Which missing measurement would resolve their disagreement? Which boundary case could falsify the proposed rubric?

IBMT and ARM-CIT can then transfer an existing evaluation method into a controlled neighboring scene, vary a selected condition, and compare its assessments with independently measured outcomes. A failed transfer may reveal a valuable applicability boundary.

This is APIM in a new role: task intelligence can actively help evaluation intelligence mature by creating informative test conditions, while evaluation intelligence helps task intelligence discover and repair weaknesses. Shared observations retain canonical identities across SOS indexes; repeated indexing must not multiply evidence.

## 10. On-demand evaluation Servo

A candidate prioritization function for an evaluation-learning experiment e is:

`J(e) = wI*I(e) + wL*L(e) + wH*H(e) - wC*C(e) - wD*D(e)`

I is expected information gain, L residual-localization value, H avoidable downstream harm, C resource cost, and D delay cost. Terms require explicit normalization or compatible utility units. Weights are policy choices, not learned truths. Hard safety, privacy, authorization, and resource gates precede ranking.

The Servo should compare the expected benefit of immediate semantic review, asynchronous review, digital evaluation, additional measurement, and abstention. Its own selection policy is a candidate L4 evaluation method, subject to bounded validation rather than unrestricted recursive self-modification.

## 11. CDE-governed evaluator evolution

An evaluator delta may change a threshold, add a predicate, replace an aggregation operation, refine a perspective, or change a dependency. Each proposed delta references its base version, affected scope, rationale, evidence, test results, and rollback plan.

A commit must preserve the previous version and invalidate dependent assessments when their meaning or inputs change. Historical assessments remain traceable to the evaluator that produced them. Re-evaluation is a new versioned event, not a silent rewrite of history.

A lifecycle can reuse GRMI's DISCOVERED, PROVISIONAL, VALIDATING, MATURE, SUSPENDED, SUPERSEDED, and RETIRED states. Maturity is scoped and revocable. A mature checker in a deterministic simulator is not necessarily mature in a noisy operational environment.

## 12. Preventing circular justification and evaluator capture

Evaluation learning introduces risks beyond ordinary task learning. An evaluator can be optimized to agree with its proposer rather than with reality; a method can exploit a proxy metric; a revised rubric can hide failures by narrowing its scope; and an LLM can confidently propose a plausible but unsupported criterion.

Required governance includes frozen holdouts, versioned rubrics, explicit coverage and abstention metrics, independent reference outcomes, negative fixtures, dependency tracking, and human review where consequences warrant it. Test-set leakage, correlated judges, and distribution shift remain explicit residuals. Raw observations must not be discarded merely because they challenge a preferred evaluator.

**Cyclic learning is permitted. Circular justification is not.**

## 13. Baselines and validation protocol

Compare fixed digital evaluation, LLM-only evaluation, fixed hybrid evaluation, and growing hybrid evaluation under matched data, task exposure, and resource budgets. Include a growing hybrid ablation without independent validation to quantify the cost of evaluator capture in a safe sandbox.

Use disjoint development and holdout scenes, repeated seeds for stochastic experiments, and out-of-distribution tests. Report false acceptance, false rejection, coverage, abstention, calibration where probabilistic claims are made, evaluation cost, latency, downstream utility, and regression after updates. Report conditional error among resolved assessments alongside overall coverage so abstention cannot artificially inflate apparent quality.

## 14. Testable hypotheses

- H1: Residual-driven evaluator learning reduces held-out assessment errors relative to a fixed evaluator at comparable coverage and cost.
- H2: Validated digitalization of recurring semantic judgments reduces repeated LLM calls without unacceptable loss of assessment quality.
- H3: On-demand evaluator selection improves cost-adjusted assessment utility relative to always-on semantic review.
- H4: Controlled transfer reveals evaluator applicability boundaries more efficiently than untargeted probing under matched budgets.
- H5: Independent validation and dependency invalidation reduce persistent downstream errors relative to ungoverned evaluator evolution.

Each hypothesis can fail. No comparative advantage is established by the six deterministic fixtures.

## 15. Proposed conformance fixtures

| ID | Required behavior |
|---|---|
| CT-005-01 | Missing measurement yields abstention |
| CT-005-02 | Invalid measurement cannot produce a pass |
| CT-005-03 | Exact threshold boundary is explicit |
| CT-005-04 | Semantic judgment remains separate from observation |
| CT-005-05 | Incompatible score scales are not subtracted |
| CT-005-06 | Candidate cannot self-certify maturity |
| CT-005-07 | Holdout leakage blocks promotion |
| CT-005-08 | Scope mismatch invokes fallback or abstention |
| CT-005-09 | Duplicate evidence does not increase independent support |
| CT-005-10 | Evaluator version changes invalidate affected assessments |
| CT-005-11 | Rollback restores the prior projection without erasing history |
| CT-005-12 | Coverage loss is reported alongside accuracy gain |
| CT-005-13 | Budget exhaustion stops optional evaluation calls |
| CT-005-14 | Adverse evidence can suspend a mature evaluator |

These are proposed system-level fixtures, not completed conformance tests.

## 16. MVP roadmap and open residuals

Stage 1: implement the typed predicate and deterministic fixtures. Stage 2: add a versioned Evaluation Method SOS and independent holdout harness. Stage 3: introduce real LLM rubric proposals with recorded prompts, model versions, and blinded evaluation. Stage 4: add controlled transfer and on-demand selection. Stage 5: introduce CDE dependency invalidation and evaluate the integrated loop.

Open residuals include rubric extraction from implicit LLM capability, calibration under distribution shift, evaluator disagreement without a reliable oracle, uncertain measurement, correlated evidence, cross-perspective comparability, and the stopping boundary of meta-evaluation. Evaluation learning should be prioritized by measurable downstream value rather than by the number of new evaluators created.

## 17. Relay opportunities

| Program | Proposed relay |
|---|---|
| DGML-IFL / MET | Evaluation methods as first-class method-learning objects |
| SIF | Growing heterogeneous Scoring Trees and evaluator plugins |
| IBMT | Controlled transfer of evaluation methods |
| AQSI | Residual-driven evaluation questions |
| CDE | Versioned evaluator evolution and invalidation |
| BLB-SHI | Semantic-to-digital evaluation capability relay |
| UIERU / APIM | Mutual maturation of task and evaluation intelligence |

Related GRMI documents: `EXT-001-Active-Partner-Intelligence-Maturation.md`, `EXT-002-Boolean-Compositional-Two-Ways-CCC.md`, `EXT-003-LLM-Assisted-Scoring-and-Structural-Evaluation.md`, `EXT-004-LLM-Assisted-In-Situ-Delta-Governance.md`, `../specs/SPEC-007-LLM-Assisted-Delta-Evaluation.md`, and `../examples/EX-008-Integrated-Growing-Rule-and-Method-Learning-Loop.md`. Repository integration and cross-program links require verification. Related-work comparison with active learning, meta-learning, learned evaluators, and measurement theory remains planned.

## 18. Conclusion

Evaluation is not merely a terminal operation applied to intelligence. It is itself a capability that can be discovered, tested, transferred, refined, and retired. LLMs may contribute semantic discovery; SI may contribute explicit structure, reproducibility, and controlled evolution. Neither substitutes for independent evidence.

> Do not merely learn better answers. Learn better ways to evaluate answers. Preserve the evidence, expose the evaluator's residuals, and independently validate the methods by which intelligence judges itself.

**From learning methods to learning the methods of evaluation — from fixed evaluators to growing, governable evaluation intelligence.**
