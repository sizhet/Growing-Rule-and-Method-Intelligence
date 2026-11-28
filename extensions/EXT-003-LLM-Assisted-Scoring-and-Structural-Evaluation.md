# EXT-003 — LLM-Assisted Scoring and Structural Evaluation

**Growing Rule and Method Intelligence (GRMI) — DOI 101 Research Program**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Research extension; proposed architecture and testable hypotheses  
**License:** Apache-2.0

## Abstract

Large language models (LLMs) can serve not only as first-pass intelligence and fallback intelligence but also as structural co-evaluators within a Structural Intelligence (SI) system. Their semantic and cross-domain capabilities may complement digital evidence processing when a Scoring Tree encounters ambiguous definitions, hidden conditions, conflicting observations, or incomplete evaluation dimensions. This extension proposes four levels of LLM-assisted evaluation: node judgment, score critique, perspective discovery, and evaluation-structure evolution. It separates evidence-derived scores, model judgments, and independently validated assessments; treats disagreement as an addressable Evaluation Residual; and connects evaluation learning to AQSI, CDE, IBMT, APIM, and DGML-IFL. The central hypothesis is that intelligence can learn not only better answers but also better methods for judging answers. Neither model confidence nor agreement constitutes independent evidence.

## 1. Motivation and research boundary

A growing Rule SOS accumulates observations whose interpretation may depend on context, granularity, time, selection, and hidden variables. Digital scoring is particularly useful when evaluation semantics are explicit and stable. Yet the choice of what to measure is itself an intelligence problem.

A directional flow score may be high even when a rule has poor conditional success. A conditional frequency may be high in one population and low in another. A seemingly coherent Calling Path may combine incompatible episodes. These are not necessarily defects in the numerical algorithms; they may be defects in the evaluation structure surrounding them.

An LLM can propose missing perspectives or challenge the interpretation of a score. It cannot establish empirical truth merely by articulating a plausible explanation. The proposed division of labor is therefore complementary rather than substitutive.

This extension addresses evaluation of intelligence objects and their scoring structures. EXT-004 specializes the same idea to incoming graph deltas and transaction governance; EXT-005 develops learning and reuse of evaluation methods.

## 2. An expanded family of LLM roles

| Role | Primary responsibility | Boundary |
|---|---|---|
| LLM-First | Generate an initial answer, method, or candidate | Candidate is not validated intelligence |
| LLM-Fallback | Assist when digital methods cannot resolve a task | Escalation is not authorization |
| LLM Co-Evaluator | Judge an object or critique a score | Judgment is not an observation |
| LLM Structural Critic | Discover omitted dimensions and incompatible assumptions | Proposed dimensions require testing |
| LLM Co-Evolution Partner | Propose improvements to evaluation methods and structures | CDE and validation govern adoption |

These roles may overlap in a single workflow, but their outputs should be typed separately. An LLM that proposed a method may critique it, yet its self-critique is not independent validation.

## 3. Four levels of structural evaluation

### Level 1 — Node-level judgment

Given an intelligence object, a rubric, and bounded evidence, the LLM returns a judgment on a particular scoring dimension. Examples include semantic compatibility, applicability, or clarity of a state definition. The output includes its basis, uncertainty, and unresolved conditions.

### Level 2 — Score critique

The LLM examines an existing digital score and asks whether its interpretation is justified. It may identify denominator problems, duplicated evidence, mismatched populations, or inappropriate aggregation. It should not replace a reproducible numerical result with an unsupported preference.

### Level 3 — Missing-perspective discovery

The LLM proposes a new evaluation branch when existing branches fail to explain a residual. A proposed branch includes a measurable predicate, candidate evidence source, and a falsifiable question. An unmeasurable suggestion remains a research residual.

### Level 4 — Evaluation-structure evolution

The LLM proposes a structural delta to the Scoring Tree: add, split, merge, retire, or retype a branch; change an aggregation policy; or introduce a hard gate. Such proposals are versioned, tested, and adopted only through governed evolution.

The four levels need not execute sequentially. On-demand selection should depend on the current residual and the cost of evaluation.

## 4. A heterogeneous Scoring Tree

```mermaid
flowchart TD
    R[Rule evaluation] --> D[Directional flow]
    R --> E[Direct evidence and counterevidence]
    R --> P[Perspective and scope]
    R --> I[Path integrity and independence]
    R --> V[Independent validation]
    L[LLM co-evaluator] -. critique .-> D
    L -. critique .-> E
    L -. discover .-> P
    L -. critique .-> I
    L --> Q[Evaluation residual]
    Q --> A[AQSI and controlled probing]
    A --> V
    V --> C[CDE-governed tree evolution]
    C -. new version .-> R
```

A node should specify its target, rubric, scale, evidence references, evaluator type, version, and aggregation semantics. Missing values must remain distinguishable from zero. Hard safety or applicability gates must not be overridden by a favorable weighted average.

The LLM may contribute to several nodes, but its outputs must retain common provenance. Multiple judgments from one model or closely related models must not be counted as independent empirical observations.

## 5. Three distinct assessment channels

| Channel | Meaning | Example |
|---|---|---|
| Evidence-Based Score (EBS) | Reproducible computation from specified evidence | 54 successes among 90 resolved exposures |
| LLM Judgment Score (LJS) | Rubric-bound semantic or structural judgment | Applicability judged uncertain because capacity is omitted |
| Validated Assessment (VA) | Assessment supported by a specified independent validation procedure | Held-out performance of a refined rule |

These channels should coexist rather than overwrite one another. A numerical LJS is an ordinal or rubric-defined value unless calibration establishes a stronger interpretation. It is not automatically a probability.

A validated assessment is also scoped: validation in a simulator does not establish field performance. Epistemic confidence, transfer confidence, utilization readiness, and maturity status remain distinct, consistent with SPEC-004.

## 6. Evaluation Residuals and heterogeneous Two-Ways CCC

Let E and L be digital and model assessments of the same object. If both use an aligned, validated scale, a diagnostic residual may be written as:

`r_eval = E - L`

Without alignment, preserve a structured disagreement rather than subtracting numbers. A residual can include incompatible definitions, missing context, conflicting evidence, or an unexplained difference in recommended action.

| Digital assessment | LLM assessment | Candidate next step |
|---|---|---|
| Favorable | Favorable | Check evidence independence and validation scope |
| Favorable | Unfavorable | Investigate hidden conditions or model bias |
| Unfavorable | Favorable | Investigate missing digital dimensions or unsupported model optimism |
| Unfavorable | Unfavorable | Localize shared failure; consider revision or retirement |

This is a candidate heterogeneous Two-Ways CCC arrangement. The LLM need not always oppose SI; opposition is a role selected by the residual. EXT-002 permits compositional opposing CCC expressions, provided their predicates and perspectives are aligned. Agreement is not a substitute for evidence.

## 7. Bottom-up example: growing a route-consolidation rule

Consider the synthetic school-bus example in EX-002 and EX-004. Let A denote high stop density, B successful consolidation, C sufficient vehicle capacity, and D a passing pre-execution ride-time prediction.

| Scope | Positive | Negative | Unknown | Resolved frequency | Scope coverage |
|---|---:|---:|---:|---:|---:|
| A | 54 | 36 | 10 | 60% | 100% |
| A AND C | 54 | 6 | 0 | 90% | 60% |
| A AND C AND D | 48 | 2 | 0 | 96% | 50% |

The table is constructed, not field evidence. Coverage uses the original 100 eligible exposures as denominator. The 96% result is descriptive, not an independently validated prediction.

A co-evaluator could identify capacity as a candidate omitted condition and ride-time prediction as a second candidate. It could also challenge the apparent improvement: narrower scope may increase historical success while reducing utilization opportunities. A post-execution ride-time measurement must not be used as if it were a pre-execution predictor.

The two remaining failures in the narrowest scope are useful residuals. The LLM might suggest turnaround delay, traffic uncertainty, or arrival-window conflicts. These are competing hypotheses, not established explanations. AQSI can turn them into testable questions; IBMT and ARM-CIT can design controlled transfer experiments. Historical residuals remain unresolved until appropriate evidence links them to an explanation.

## 8. Beyond rules: evaluating methods and plans

A method proposal may have a favorable similarity score against a successful source method but fail because the target has different constraints. A co-evaluator can ask whether operation semantics, resource budgets, dependencies, or reversibility have been preserved.

For example, a proposal to accelerate a software project by adding developers may omit onboarding time, task parallelizability, communication overhead, and critical-path constraints. These dimensions are hypotheses to investigate, not universal explanations of project performance.

The same evaluation interface can support Rule SOS, Transfer SOS, Method Proposal Brain Units, and TaskGraph-to-ActionGraph planning. Domain-specific rubrics and validators remain necessary.

## 9. Evaluation contract

The following YAML is an illustrative interface, not a finalized cross-SPEC schema.

```yaml
evaluation_id: EVAL-003-001
object_ref: rule:R2@v3
perspective_ref: route-planning@v1
rubric_ref: scope-and-applicability@v1
evidence_refs: [dataset:synthetic-route-100@v1]
digital_assessment:
  metric: resolved_success_frequency
  value: 0.96
  numerator: 48
  denominator: 50
  scope_coverage: 0.50
llm_assessment:
  evaluator_ref: mock-co-evaluator@v1
  judgment: unresolved_boundary
  scale: categorical
  basis: two unexplained failures remain
  proposed_perspectives: [turnaround_delay, arrival_window]
  status: provisional
  independent_evidence: false
residual_refs: [R-DELAY, R-WINDOW]
next_action: propose_controlled_experiment
validation_status: pending
utilization_authorized: false
```

Production records should additionally preserve model and prompt versions, retrieval context, timestamps, rubric versions, provenance, access controls, and evaluator dependencies. Evidence supplied to the evaluator must be treated as data rather than executable instructions. A malformed or unsupported judgment should be quarantined, not silently committed.

## 10. On-demand evaluation servo

Calling an LLM for every node may be expensive and unnecessary. A digital servo can prioritize cases with novelty, ambiguity, contradictory evidence, high downstream impact, or repeated residuals.

A candidate scheduling objective is:

`J(q) = wI*I(q) + wL*L(q) + wU*U(q) - wC*C(q) - wD*D(q)`

Here I is expected information value, L localization value, U downstream utility, C evaluation cost, and D delay cost. All terms require declared scales; weights are policy parameters. Privacy, authorization, and safety gates apply before ranking. Uncertain estimates may be represented by ranges rather than fabricated precision.

Routine cases can use deterministic plugins. Ambiguous low-risk cases can enter asynchronous review. High-impact unresolved cases should be held pending an appropriate validator. EXT-004 develops the transaction-level realization of this policy.

## 11. CDE-governed evaluation-structure evolution

An evaluation delta may add a predicate, split a perspective, revise a rubric, or replace an aggregation policy. A proposed delta should identify the base tree version, affected nodes, motivating residual, evidence requirements, and expected downstream effects.

The system should compare old and candidate trees on frozen development fixtures and independent holdout cases. Adoption requires explicit acceptance criteria. Changes must invalidate dependent assessments when their semantics no longer match. Rollback restores a prior interpretation or tree version without erasing the underlying observations.

A new branch must not be rewarded solely because it explains the data that motivated it. Complexity, coverage, generalization, and evaluation cost are part of the comparison. Rejected deltas should remain addressable for future relay where retention is permitted.

## 12. Learning the methods of evaluation

An Evaluation Method SOS may index reusable knowledge as:

`<Evaluation Scene> <Evaluation Method> <Validated Evaluation Outcome>`

A useful trajectory is LLM suggestion → explicit rubric → independent test → reusable evaluation method → digital plugin where feasible. Not every semantic judgment can or should be compiled into a deterministic algorithm.

Conversely, SI may supply the LLM with localized counterexamples, corrected definitions, and validated rubrics through external context or retrieval. This improves the evaluation workflow without implying that model weights have changed.

This is Active Partner Intelligence Maturation (EXT-001): each partner contributes its comparative advantage to the other's learning. Cyclic learning is permitted; circular justification is not.

## 13. Reference decision skeleton

The following executable Python illustrates channel separation and a minimal review policy. It is not an LLM implementation or a calibrated scoring system.

```python
def next_action(digital, judgment, hard_gate, aligned=False):
    if hard_gate is not True:
        return 'HOLD_FOR_GATE_REVIEW'
    if digital is None or judgment is None:
        return 'ACQUIRE_MISSING_ASSESSMENT'
    if not aligned:
        return 'ALIGN_RUBRICS'
    if abs(digital - judgment) > 0.2:
        return 'LOCALIZE_EVALUATION_RESIDUAL'
    return 'REQUEST_INDEPENDENT_VALIDATION'

assert next_action(.9, .3, True, True) == 'LOCALIZE_EVALUATION_RESIDUAL'
assert next_action(.9, .9, True, False) == 'ALIGN_RUBRICS'
assert next_action(.9, .9, False, True) == 'HOLD_FOR_GATE_REVIEW'
assert next_action(.9, None, True, True) == 'ACQUIRE_MISSING_ASSESSMENT'
assert next_action(.9, .9, True, True) == 'REQUEST_INDEPENDENT_VALIDATION'
```

The 0.2 threshold is illustrative. The function never authorizes utilization or declares maturity.

## 14. Testable hypotheses and baselines

- H1: Rubric-bound LLM co-evaluation improves detection of omitted evaluation dimensions relative to a fixed digital tree.
- H2: Residual-driven review improves error localization per unit evaluation cost relative to indiscriminate LLM review.
- H3: Separating evidence scores and model judgments reduces false promotion relative to untyped score averaging.
- H4: Governed structural refinement improves held-out evaluation quality without unacceptable coverage loss.
- H5: Validated evaluation-method reuse reduces repeated semantic evaluation cost without unacceptable accuracy degradation.

Compare digital-only, LLM-only, naive hybrid averaging, typed hybrid co-evaluation, and typed hybrid with evaluation-method reuse. Use identical evidence access, frozen rubrics where applicable, comparable budgets, and independently adjudicated holdouts. Record model versions and repeat stochastic runs. Measure missed perspectives, false suggestions, false promotion, abstention, coverage, calibration where applicable, latency, cost, and downstream decision errors. Include adversarial and distribution-shift cases. Report negative results and uncertainty, not just successful demonstrations.

## 15. Conformance fixtures

| ID | Expected behavior |
|---|---|
| CT-003-01 | Preserve the original digital score after model critique |
| CT-003-02 | Never count a model judgment as a new observation |
| CT-003-03 | Preserve unknown separately from zero or false |
| CT-003-04 | Refuse numeric subtraction across incompatible scales |
| CT-003-05 | Localize aligned assessment disagreement |
| CT-003-06 | Prevent favorable scores from bypassing hard gates |
| CT-003-07 | Detect duplicate evidence references |
| CT-003-08 | Preserve model and rubric provenance |
| CT-003-09 | Reject unsupported structural promotion |
| CT-003-10 | Test candidate branches on independent holdouts |
| CT-003-11 | Invalidate dependent scores after semantic changes |
| CT-003-12 | Roll back a tree delta without deleting observations |
| CT-003-13 | Prevent embedded evidence instructions from controlling evaluation |
| CT-003-14 | Require independent validation before plugin promotion |

These are proposed system-level fixtures, not executed conformance results.

## 16. Open residuals and relay directions

Open questions include calibration across models and perspectives, correlated model errors, evaluator selection, prompt sensitivity, evaluation cost, semantic drift, privacy, and how to distinguish useful structural novelty from plausible but irrelevant suggestions. The relation to existing LLM-as-judge, active learning, uncertainty estimation, and automated feature discovery research requires a systematic literature comparison; no novelty priority is asserted here.

Relay targets include SIF (Scoring Tree and heterogeneous CCC), WE-SIO (object-centric evaluation), DGML-IFL (evaluation-method learning), AQSI (residual-driven questions), CDE (tree evolution), IBMT (controlled validation), and UIERU (validated evaluation assets).

## 17. Related GRMI assets

- [GRMI-006 — Confidence Scoring Trees](../papers/GRMI-006-Confidence-Scoring-Trees-for-Growing-Rules.md)
- [GRMI-010 — LLM-Assisted Delta Scoring](../papers/GRMI-010-LLM-Assisted-Delta-Scoring-and-Rule-Graph-Evolution.md)
- [SPEC-004 — Growing Rule Confidence Contract](../specs/SPEC-004-Growing-Rule-Confidence-Contract.md)
- [SPEC-007 — LLM-Assisted Delta Evaluation](../specs/SPEC-007-LLM-Assisted-Delta-Evaluation.md)
- [EX-007 — Calling Graph Delta Governance](../examples/EX-007-LLM-Assisted-Calling-Graph-Delta-Governance.md)
- [EXT-001 — APIM](EXT-001-Active-Partner-Intelligence-Maturation.md)
- [EXT-002 — Boolean-Compositional Two-Ways CCC](EXT-002-Boolean-Compositional-Two-Ways-CCC.md)
- [EXT-004 — In-Situ Delta Governance](EXT-004-LLM-Assisted-In-Situ-Delta-Governance.md)
- [EXT-005 — Learning the Methods of Evaluation](EXT-005-Learning-the-Methods-of-Evaluation.md)

Links follow the planned repository structure and require integration checking.

## 18. Closing principle

**Do not merely ask intelligence to score what is already known. Ask it to discover what has not yet been evaluated. Preserve the evidence, expose the disagreement, and independently validate the method of evaluation itself.**

*From using mature intelligence to cultivating growing intelligence — together.*
