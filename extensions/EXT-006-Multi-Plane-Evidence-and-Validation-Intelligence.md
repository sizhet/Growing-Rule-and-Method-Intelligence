# EXT-006 — Multi-Plane Evidence and Validation Intelligence

**Growing Rule and Method Intelligence (GRMI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | **Status:** Research extension; proposed architecture  
**License:** Apache-2.0

## Abstract

Rule discovery, controlled transfer, and method validation organize evidence for different purposes. Combining their records indiscriminately can obscure provenance, inflate confidence, and turn an observational association into an apparently validated rule. This extension proposes a multi-plane organization in which observational, transfer, validation, and evaluation-method intelligence retain distinct semantics while exchanging addressable evidence, residuals, and learning requests. Active Rule Maturation through Controlled Imitation and Transfer (ARM-CIT) supplies a concrete mechanism for crossing from difficult observational discovery to more controlled validation. Active Partner Intelligence Maturation (APIM) generalizes this mechanism into reciprocal learning among intelligence units. The architecture extends Multi-Plane Organizational Intelligence without requiring that every plane share an algorithm or confidence scale. Its comparative advantages remain testable hypotheses rather than established empirical results.

## 1. Motivation: Different Evidence, Different Organization

Transfer SOS often accumulates outcomes of explicitly attempted operations. Rule SOS, by contrast, may accumulate observations whose interpretation depends on hidden conditions, sampling, temporal order, and alternative explanations. A controlled transfer outcome can therefore be relatively clean without making every transferred method universally valid.

The difference is not simply the quantity of evidence. It concerns how evidence was acquired, what proposition it addresses, and which inference it licenses.

A mature architecture should preserve these differences while allowing one intelligence unit to help another obtain more informative evidence. The objective is neither a single universal evidence score nor a collection of isolated repositories. It is coordinated intelligence across distinct organizational planes.

## 2. Relation to Multi-Plane Organizational Intelligence

Mountain-Echo Search introduced a horizontal organizational dimension alongside native computation. The subsequent multi-plane extension generalized this relationship: a native object may be organized through several task-dependent planes, each providing a different form of localization, search, or computation.

GRMI applies this idea to evidence and validation. An observed event can be indexed by a Rule Calling Graph, a transfer outcome index, and a validation registry without becoming three independent events. A plane is an organizational and computational contract, not necessarily a separate physical database.

The native observation ledger preserves the identity and provenance of events. Organizational planes derive views and operations from those events. A plane may also request new experiments, which generate new observations in the native ledger.

The distinction between native and organizational planes is relative to the declared system boundary. A validation service may have its own native experimental state while exposing a derived validation plane to GRMI.

## 3. Candidate Plane Family

| Plane | Primary organization | Typical output | Boundary |
|---|---|---|---|
| Native observation | Canonical event identity and provenance | Observation record | Recording is not verification of truth |
| Observational Rule SOS | Perspective-specific Calling Graph and exposures | Rule candidate and discovery residual | Association is not causal proof |
| Transfer SOS | Source state, operation, target state and outcome | Scoped transfer knowledge | Success does not imply universal transferability |
| Validation SOS | Experiment contract, intervention and independent assessment | Scoped validation result | Simulator validity limits external claims |
| Evaluation Method SOS | Evaluation scene, evaluator and assessed outcome | Evaluator candidate or validated method | Evaluator judgment is not new outcome evidence |

These are candidate roles rather than mandatory physical components. A minimal implementation can use one ledger and several typed indexes. Additional planes should be introduced only when they provide an identifiable organizational advantage.

## 4. Plane Kernel and Interfaces

A candidate plane contract is:

`Plane = <Identity, NativeRefs, Perspective, Semantics, Index, Operations, Residuals, Version>`

Each plane declares its accepted evidence types, indexing rules, query operations, scope, and version. Its outputs include the native references and assumptions required for interpretation.

A cross-plane mapping is a typed, partial relationship rather than an unrestricted equality:

`Map(P_i, P_j, object, perspective, version) -> {mapped_refs, unresolved_refs, alignment_residuals}`

Mapping may be one-to-one, one-to-many, many-to-one, or unavailable. A mapping must not silently discard granularity, change a prediction into an observation, or convert a failed experiment into missing data.

The same perspective name does not guarantee equivalent semantics or equal evidential value. Alignment requires explicit comparison of definitions, measurement windows, units, and intended use.

## 5. Architecture

```mermaid
flowchart TD
    N[Native Observation Ledger] --> O[Observational Rule SOS]
    N --> T[Transfer SOS]
    N --> V[Validation SOS]
    N --> E[Evaluation Method SOS]
    O --> Q[Residual-Driven Question and Experiment Planning]
    T --> Q
    Q --> X[Controlled Execution]
    X --> N
    V --> G[Independent Assessment and CDE Governance]
    E --> G
    G --> O
    G --> T
    G --> E
```

The arrows returning to organizational planes represent versioned interpretation and structural updates, not modifications to historical outcomes. Execution must be authorized separately from discovery and proposal. The architecture permits feedback cycles while prohibiting circular justification.

## 6. Evidence Identity and Non-Duplication

Let `refs(P, q)` be the canonical observation identifiers returned by plane P for query q. The number of distinct referenced observations across planes is the cardinality of their union, not the sum of their individual cardinalities.

Even the union count is not necessarily an independent sample count. Multiple observations may share a subject, episode, source, or experimental dependency. Independence groups and acquisition protocols must therefore remain available to the scoring method.

A model-generated interpretation is a judgment record linked to observations. It is not an additional observation of the outcome. Similarly, an independent reviewer of the same event may improve interpretation quality without creating another independent event.

Corrections are versioned and traceable. Retractions, privacy obligations, and authorized deletion must propagate to dependent indexes and scores.

## 7. Cross-Plane Evidence Relay Contract

```yaml
relay_id: MP-EV-001
source_plane: observational-rule-sos
source_version: 2
recipient_plane: validation-sos
recipient_version: 1
relay_type: EXPERIMENT_REQUEST
subject_ref: rule-R2-v2
perspective_ref: bus-routing-preflight-v1
observation_refs: [obs-041, obs-072]
independence_group_refs: [episode-041, episode-072]
residual_refs: [R-TURNAROUND-DELAY]
claim_scope: simulated-route-consolidation
requested_operation: matched-controlled-transfer
expected_information: distinguish-delay-from-capacity-hypothesis
constraints:
  execution_environment: sandbox
  maximum_trials: 4
  live_dispatch_authorized: false
status: PROPOSED
```

A relay can transmit evidence references, a residual, a candidate mapping, an experiment request, or a validated assessment. Receiving a relay does not authorize execution or promotion. The recipient checks its own contract and returns an explicit acceptance, rejection, or unresolved alignment status.

## 8. ARM-CIT as a Cross-Plane Learning Operation

The observational plane identifies a rule candidate and its residual. The transfer plane locates comparable source and target states. An AQSI question identifies a discriminating intervention. A method proposal unit creates a bounded experiment contract. Independent validation assesses the resulting outcome, and CDE governs any structural update.

This is an active acquisition of evidence rather than an attempt to manufacture supporting evidence. The experiment may support, weaken, split, or retire the original rule.

Controlled transfer can reduce ambiguity only for the factors actually controlled or measured. It cannot automatically eliminate simulator error, measurement bias, hidden interference, or selection effects.

## 9. Bottom-Up Example: Route Consolidation

Consider the illustrative GRMI scheduling rule A AND C AND D -> B, where A is high stop density, C is sufficient vehicle capacity, D is a nominal ride-time prediction at most 45 minutes, and B is successful route consolidation. The threshold is a fictional laboratory constraint, not an operational transport standard.

The observational plane contains 50 eligible historical cases for this rule, including 48 successes and two failures. The historical resolved frequency is 96%. The two failures remain addressable residuals; their delay measurements are unavailable.

A transfer unit proposes a matched sandbox experiment that changes turnaround delay while holding nominal ride time, capacity, geometry, and other modeled conditions fixed.

| Trial | Nominal minutes | Delay minutes | Total minutes | Simulator constraint result |
|---|---:|---:|---:|---|
| V1 | 42 | 0 | 42 | PASS |
| V2 | 42 | 6 | 48 | FAIL |
| V3 | 39 | 6 | 45 | PASS |
| V4 | 39 | 7 | 46 | FAIL |

The simulator supports a candidate preflight predicate `nominal + delay <= 45`. The transfer plane indexes four operation outcomes; the validation plane indexes the same four outcomes with their experimental contracts. The observational plane retains its original 50 historical cases. It does not append the four simulator trials as four additional historical observations.

The refined rule R3 remains provisional outside the tested simulator scope. The two historical failures are not retroactively explained without their missing measurements. The evaluator can abstain when delay is unknown, or reject when nominal time alone already exceeds the limit and delay is known to be nonnegative.

## 10. Cross-Plane Confidence Is a Vector

A candidate representation is:

`C(R) = <directional_discovery, observational_support, transfer_support, validation_scope, evaluation_reliability, unresolved_residuals>`

Directional max flow measures graph asymmetry; conditional frequency measures observed outcomes within a defined exposure set; controlled trials assess an intervention within a defined environment. These quantities have different semantics and should not be averaged without a justified measurement model.

A rule can have strong observational support but weak validation coverage. A transfer can pass a deterministic sandbox check but lack external validity. A validated evaluator may still encounter out-of-scope inputs.

Utilization readiness and maturity are separate decisions governed by SPEC-004 and SPEC-008. A confidence vector cannot override hard constraints, authorization, or unresolved critical risks.

## 11. Cross-Plane Residual Localization

Useful residual classes include:

- Identity residual: two records may refer to the same event.
- Semantic residual: prediction, observation, and causal claim are confused.
- Perspective residual: a condition is missing or differently defined.
- Granularity residual: one plane aggregates distinctions another needs.
- Acquisition residual: sampling or intervention protocols differ.
- Validation residual: the claimed scope exceeds the tested scope.
- Evaluation residual: evaluators disagree or lack independent calibration.

Residuals should identify affected versions, evidence references, and candidate next actions. The receiving plane can return a more specific residual rather than forcing alignment. This makes failed mapping a learning opportunity.

## 12. APIM and LLM–SI Collaboration

A Rule SOS can help Transfer SOS by identifying informative boundary states. Transfer SOS can help Rule SOS by designing matched experiments. Validation SOS can help both by identifying unsupported generalizations. Evaluation Method SOS can learn which checks reliably detect these errors.

LLM assistance may propose mappings, hidden conditions, experiment questions, or evaluation rubrics. Deterministic SI checks enforce identity, scope, and transaction constraints. LLM judgment remains separate from outcome evidence and must not suppress observations that challenge its prior knowledge.

On-demand invocation is preferred to universal invocation. The comparative value of a proposed cross-plane operation should be weighed against acquisition cost, delay, and risk, subject to hard gates.

## 13. CDE Governance and Plane Evolution

A structural delta may add a predicate, change a mapping, split a perspective, revise an evaluator, or introduce a new plane. The transaction declares a base version, affected dependencies, evidence references, expected benefit, and rollback conditions.

Changing a rule definition invalidates scores calculated for the previous definition unless their compatibility is established. Changing a simulator or evaluator may invalidate associated validation claims. Historical records remain distinguishable from current projections.

A new plane should begin as a candidate plugin. Its promotion requires evidence of useful localization, reduced cost, improved validation quality, or another declared objective. Plane proliferation without measurable benefit is an open governance risk.

## 14. Minimal Reference Calculation

The following standard-library Python example demonstrates identity preservation and scope separation. It is not a complete SOS or CDE runtime.

```python
historical = {f'H{i}' for i in range(50)}
transfer = {f'V{i}' for i in range(1, 5)}
validation = set(transfer)
trials = [(42, 0), (42, 6), (39, 6), (39, 7)]
results = [nominal + delay <= 45 for nominal, delay in trials]
assert results == [True, False, True, False]
assert len(transfer | validation) == 4
assert len(historical | transfer | validation) == 54
assert len(historical) == 50
assert 48 / len(historical) == 0.96

def evaluate(nominal, delay):
    if nominal > 45:
        return 'FAIL'
    if delay is None:
        return 'ABSTAIN'
    if delay < 0:
        raise ValueError('delay must be nonnegative')
    return 'PASS' if nominal + delay <= 45 else 'FAIL'

assert evaluate(42, None) == 'ABSTAIN'
assert evaluate(46, None) == 'FAIL'
assert evaluate(42, 6) == 'FAIL'
assert evaluate(39, 6) == 'PASS'
```

The evaluator assumes a valid nonnegative nominal time and a nonnegative delay domain. The combined unique count of 54 is an inventory count, not a pooled statistical denominator.

## 15. Testable Hypotheses and Baselines

H1: Typed plane separation reduces semantic conflation relative to a single untyped evidence pool.

H2: Canonical identity and dependency tracking reduce duplicated evidence contributions relative to naive cross-index aggregation.

H3: Residual-driven controlled transfer reduces the cost of distinguishing specified competing hypotheses relative to random controlled transfer under matched budgets.

H4: Cross-plane residual relay improves scoped rule refinement relative to isolated planes with equal acquisition resources.

H5: Learning evaluation methods reduces repeated mapping and interpretation errors on independent held-out cases without unacceptable loss of coverage.

Compare a flat evidence pool, isolated typed planes, typed planes with passive relay, and typed planes with active residual-driven relay. Match available data, evaluator access, compute and experimental budgets where feasible. Report acquisition differences separately when passive observation cannot be budget-matched.

Measure false promotion, duplicate contribution rate, scope violations, unresolved residual localization, held-out accuracy and abstention coverage, experiment cost, latency, and rollback frequency. Include noisy outcomes, incorrect LLM suggestions, correlated observations, simulator shift, and missing measurements. Report uncertainty across repeated runs rather than a single favorable trace.

## 16. Proposed Conformance Fixtures

| ID | Fixture | Expected behavior |
|---|---|---|
| CT-01 | Same event in two planes | One canonical identity |
| CT-02 | Different events in one episode | Preserve dependency group |
| CT-03 | Prediction mapped to observation | Reject semantic conversion |
| CT-04 | Missing perspective mapping | Return alignment residual |
| CT-05 | Simulator result relayed to field rule | Preserve simulator scope |
| CT-06 | LLM judgment without observation | No new outcome count |
| CT-07 | Contradictory trial | Preserve counterevidence |
| CT-08 | Missing delay | Abstain unless known constraint already fails |
| CT-09 | Stale mapping version | Re-evaluate or reject commit |
| CT-10 | Changed rule definition | Invalidate incompatible scores |
| CT-11 | Unauthorized experiment request | No execution |
| CT-12 | Circular validation dependency | Block unsupported promotion |
| CT-13 | Retraction of canonical evidence | Propagate invalidation |
| CT-14 | Failed plane plugin | Roll back projection, preserve observations |

These are proposed system-level fixtures, not completed runtime tests.

## 17. MVP Roadmap and Relay

Phase 1: Implement one canonical ledger and typed observational, transfer, and validation indexes. Verify identity and scope invariants before runtime expansion.

Phase 2: Add one residual-driven matched experiment and a versioned relay contract. Compare random and targeted acquisition on a bounded hypothesis set.

Phase 3: Add evaluation-method records, independent holdout tests, and dependency invalidation. Introduce mock semantic judgments before real LLM integration.

Phase 4: Compare active and passive relay, then investigate plane discovery and evolution. Retain explicit leftovers rather than expanding the MVP into a universal platform.

Related GRMI assets: [GRMI-003](../papers/GRMI-003-Transfer-SOS-versus-Rule-SOS.md), [GRMI-008](../papers/GRMI-008-Active-Rule-Maturation-through-Controlled-Imitation-and-Transfer.md), [SPEC-002](../specs/SPEC-002-Rule-SOS-and-Evidence-Calling-Graph.md), [SPEC-005](../specs/SPEC-005-Controlled-Imitation-and-Transfer-Experiment.md), [EX-005](../examples/EX-005-Controlled-Transfer-for-Active-Rule-Maturation.md), [EX-008](../examples/EX-008-Integrated-Growing-Rule-and-Method-Learning-Loop.md), [EXT-001](EXT-001-Active-Partner-Intelligence-Maturation.md), and [EXT-005](EXT-005-Learning-the-Methods-of-Evaluation.md).

Cross-repository relay candidates: Mountain-Echo Search and its Multi-Plane Organizational Intelligence relay, IBMT, DGML-IFL, SIF, CDE, AQSI, and UIERU. These are proposed connections; no external repository modifications are implied.

## 18. Open Residuals and Conclusion

Open questions include how to discover useful planes automatically, how to quantify cross-plane information value, how to align heterogeneous granularity, how to transport causal evidence across environments, and how to prevent excessive governance overhead. Related work in multi-view data integration, provenance, active learning, experimental design, and causal transportability requires systematic comparison before novelty claims can be established.

This extension proposes a structural research program, not a demonstrated universal validation mechanism. The example uses synthetic data and a deterministic constraint model. Full conformance, independent empirical validation, and cross-specification integration remain future work.

**Organize evidence according to its semantics. Relay residuals across planes. Acquire informative evidence through controlled action. Preserve independent validation, and let intelligence help partner intelligence mature.**

*From using mature intelligence to cultivating growing intelligence — across organizational planes.*
