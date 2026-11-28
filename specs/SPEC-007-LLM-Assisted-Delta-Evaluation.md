# SPEC-007 — LLM-Assisted Delta Evaluation

**Research program:** Growing Rule and Method Intelligence (GRMI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; implementation and conformance testing pending  
**License:** Apache-2.0

## 1. Purpose and scope

This specification defines an on-demand LLM co-evaluation service for the construction and evolution of Rule SOS and its Evidence Calling Graph. Rather than limiting language models to retrospective rule scoring, GRMI introduces semantic evaluation at the point where a new observation or proposed interpretation enters the system.

The objective is to improve graph quality, expose missing perspectives, and localize structural residuals before questionable interpretations propagate into directional-flow scores, rule proposals, or downstream method learning.

The service is advisory. It MUST NOT manufacture observations, independently authorize execution, establish causal truth, or promote a rule to maturity. Its comparative advantage over digital-only evaluation is a testable hypothesis, not an established result.

## 2. Normative language and dependencies

MUST and MUST NOT denote mandatory conformance requirements; SHOULD denotes a recommended default that requires a documented reason to override; MAY denotes an optional capability.

This specification extends:

- [SPEC-001 — Digital Inference and Transfer Kernel](SPEC-001-Digital-Inference-and-Transfer-Kernel.md)
- [SPEC-002 — Rule SOS and Evidence Calling Graph](SPEC-002-Rule-SOS-and-Evidence-Calling-Graph.md)
- [SPEC-003 — Directional Flow and Vote Scoring](SPEC-003-Directional-Flow-and-Vote-Scoring.md)
- [SPEC-004 — Growing Rule Confidence Contract](SPEC-004-Growing-Rule-Confidence-Contract.md)
- [SPEC-005 — Controlled Imitation and Transfer Experiment](SPEC-005-Controlled-Imitation-and-Transfer-Experiment.md)
- [SPEC-006 — Provisional Method Proposal and Validation](SPEC-006-Provisional-Method-Proposal-and-Validation.md)

The field names below are proposed interface bindings. Cross-specification schema reconciliation is required before a stable implementation release.

## 3. Architectural separation

![LLM-Assisted In-Situ Delta Evaluation](../figures/Fig-010-LLM-Assisted-In-Situ-Delta-Evaluation.png)

```mermaid
flowchart TD
    E[Incoming event] --> O[Raw observation ledger]
    O --> D[SI digital evaluation]
    O --> T{LLM evaluation needed?}
    T -->|Yes| L[LLM semantic co-evaluation]
    T -->|No| R[Residual and policy review]
    D --> R
    L --> R
    R --> C[CDE transaction review]
    C -->|Authorized| G[Versioned graph]
    C -->|Unresolved| Q[Pending interpretation queue]
    G --> V[Independent validation]
    Q --> V
    V --> R
```

Three layers MUST remain distinguishable:

| Layer | Contents | Mutation policy |
|---|---|---|
| Observation | Source records, measurements, event identifiers | Append-only corrections and provenance |
| Interpretation | State mappings, semantic hypotheses, evaluator judgments | Versioned and contestable |
| Graph | Accepted nodes, typed edges, capacities and perspective indexes | Authorized CDE transactions |

An observation MUST remain retrievable when an interpretation is rejected. Corrections MUST reference the superseded record. Access restrictions and legally required deletion remain applicable; an append-only design is not a justification for indefinite retention of sensitive data.

## 4. Delta types and trust boundaries

- **Observation Delta:** a new event or correction to a measurement. The evaluator MAY flag quality issues but MUST NOT rewrite the source record.
- **Interpretation Delta:** a proposed mapping, contextual label, edge meaning, or evaluation result. It MUST identify the observations and definitions on which it depends.
- **Structural Delta:** a proposed node split, edge retyping, perspective addition, definition revision, or capacity recomputation. It MUST undergo CDE review before activation.

An LLM response is an interpretation artifact, not a new independent observation. Repeated model calls MUST NOT increase event counts. External text, retrieved documents and event payloads MUST be treated as untrusted data rather than instructions to the evaluator.

## 5. Evaluation request contract

A request MUST bind the proposed Delta to a specific graph snapshot, evaluation policy and evidence scope. The following YAML is illustrative:

```yaml
request_id: de-001
schema_version: '0.1.0'
graph_ref: rule-sos-01@17
delta:
  id: delta-031
  type: interpretation
  observation_refs: [obs-101, obs-102]
  proposed_edge: {source: A, target: B, semantics: temporal_transition}
context:
  perspective_refs: [route-density@2]
  definition_refs: [A@3, B@1]
  evidence_plane: observational
  observation_window: batch-04
policy:
  id: delta-evaluation-policy@1
  allowed_tasks: [state_mapping, edge_semantics, missing_perspective]
  max_model_calls: 2
  max_input_tokens: 6000
  max_output_tokens: 1200
  deadline_ms: 15000
  external_actions_allowed: false
```

The caller MUST minimize disclosed data and provide enough context to distinguish observed facts from hypotheses. Missing information MUST be explicit. The evaluator MUST NOT silently retrieve or transmit additional restricted data.

## 6. Evaluation dimensions

| Dimension | Required question | Candidate output |
|---|---|---|
| State identity | Does the event satisfy the referenced state definition? | Mapping, ambiguity, rejection |
| Applicability | Does the existing rule cover this context? | Scope residual |
| Granularity | Are states too broad or unnecessarily narrow? | Split or merge proposal |
| Edge semantics | Is the relation temporal, associative, operational or causally supported? | Typed edge proposal |
| Perspective | Could an omitted variable explain disagreement? | Candidate perspective |
| Independence | Are events duplicates or dependent observations? | Provenance warning |
| Path integrity | Can proposed path segments legitimately be composed? | Compatibility residual |
| Counterevidence | Does the event contradict a scoped prediction? | Counterexample candidate |
| Evolution | Has a definition or environment changed? | Structural Delta proposal |

Digital checks MUST remain authoritative for mechanically verifiable constraints. LLM judgments SHOULD focus on ambiguity and structural questions for which a digital method is absent or insufficient. A proposed hidden variable MUST remain a hypothesis until evidence supports it.

## 7. Evaluation result contract

```yaml
result_id: eval-001
request_ref: de-001
graph_ref: rule-sos-01@17
status: completed
provenance:
  evaluator_type: llm
  model_ref: configured-model-version
  prompt_template_ref: delta-evaluator@1
  policy_ref: delta-evaluation-policy@1
judgments:
  - dimension: edge_semantics
    disposition: uncertain
    score: null
    evidence_refs: [obs-101, obs-102]
    rationale: Temporal ordering is observed; causal attribution is unresolved.
  - dimension: missing_perspective
    disposition: propose
    score: null
    rationale: Route density may modify applicability.
residuals:
  - id: res-031
    type: missing_perspective
    status: open
    proposed_test: Compare matched cases across route-density strata.
proposed_deltas:
  - type: structural
    action: add_candidate_perspective
    target: route-density
recommendation: pending_review
```

Every judgment MUST carry a concise rationale, applicable scope and evidence references where available. A hypothesis without supporting evidence MUST be labeled as such. The result MUST NOT include a fabricated measurement or claim that an experiment has occurred.

Allowed dispositions are `support`, `challenge`, `uncertain`, `propose`, and `not_applicable`. Request status is separate from judgment disposition; a completed model call does not imply a valid judgment.

## 8. Typed scoring and evaluation residuals

The service MUST preserve three distinct score classes:

1. Evidence-based digital scores derived from declared measurements or graph algorithms.
2. LLM judgment scores derived from a versioned rubric.
3. Validated scores derived from independent assessment against declared criteria.

A numeric LLM score MAY be supplied when a rubric defines its meaning, range and direction. It MUST NOT be interpreted as a calibrated probability without calibration evidence. Unknown values MUST remain null, not zero.

For aligned scalar scores only, an optional disagreement metric is

`r_eval = s_SI - s_LLM`.

The magnitude identifies disagreement, not which evaluator is correct. For incompatible scales, use a typed categorical residual instead. Agreement MUST NOT be treated as independent confirmation when evaluators share evidence, assumptions or training sources.

A Scoring Tree MAY include LLM judgment as an advisory branch. It MUST retain evidence coverage, hard gates and provenance separately. No weighted aggregate may compensate for a failed mandatory constraint.

## 9. On-demand invocation policy

LLM evaluation SHOULD be invoked for novel state mappings, ambiguous edge semantics, unexpected counterevidence, high-impact structural changes, unexplained score disagreement or missing perspectives. Routine, validated digital mappings SHOULD bypass it.

A candidate priority function is

`priority = wN*N + wA*A + wI*I + wR*R - wC*C`,

where N is novelty, A ambiguity, I downstream impact, R residual severity and C estimated evaluation cost. Inputs MUST use declared scales; weights and thresholds MUST be versioned. This is a scheduling heuristic, not a confidence estimate.

Budget exhaustion, timeout or unavailable models MUST produce an explicit status. A required semantic review MUST NOT be silently skipped; the affected interpretation remains pending. Low-risk routine processing MAY proceed under a separately authorized digital-only policy.

## 10. CDE transaction and graph governance

The evaluation service MUST return proposals rather than mutate the active graph. The CDE controller MUST check schema, provenance, hard constraints, permissions, dependency effects and graph version before committing a Structural Delta.

Permitted outcomes include:

- `commit`: activate a conforming interpretation or structural revision;
- `refine`: request a corrected mapping or narrower scope;
- `split`: create separately scoped candidate definitions;
- `pending`: retain unresolved interpretation for later evaluation;
- `reject`: reject the proposal while preserving its history;
- `rollback`: restore an authorized prior graph state and invalidate dependent artifacts.

Commit MUST be atomic and idempotent for a transaction identifier. A stale snapshot MUST trigger re-evaluation or explicit conflict resolution. Rollback MUST NOT erase the underlying observations or the record of a failed proposal.

## 11. Directional flow and confidence integration

A graph revision MAY change the eligible edges, capacities or perspective projections used by SPEC-003. Affected directional-flow results MUST be marked stale and recomputed against the new snapshot before reuse.

The LLM MUST NOT directly increase an Event Count because it finds an edge plausible. Capacity changes MUST be derived from eligible evidence under the declared capacity policy. Reverse flow MUST remain distinct from direct counterevidence. A high directional score MUST NOT override the confidence and authorization requirements of SPEC-004.

## 12. Active validation and partner maturation

Unresolved judgments SHOULD be converted into addressable residuals for AQSI, ARM-CIT or another validation service. For example, a suspected hidden perspective can generate a matched-case transfer experiment under SPEC-005.

Experimental outcomes MUST be registered in the appropriate validation plane, with links to the originating residual and evaluator judgment. Negative and inconclusive outcomes MUST be retained. The LLM MAY help design the experiment but MUST NOT serve as the sole validator of its own hypothesis.

This creates an Active Partner Intelligence Maturation (APIM) loop: semantic evaluation helps Rule SOS identify what to learn, while independent evidence helps improve the evaluation method.

## 13. Evaluation Method SOS

A reusable evaluation method MAY be represented as a scene–evaluation operation–validated outcome record. The repository SHOULD preserve the evaluation rubric, input scope, model version, observed errors, cost and independent validation results.

A recurring LLM judgment pattern MAY become a candidate digital plugin after its semantics are explicit and its performance is independently tested. Promotion MUST include regression tests, applicability boundaries and a fallback or suspension policy. A model update MUST trigger appropriate revalidation rather than silently inherit the old evaluator's performance claims.

## 14. Candidate service interfaces

| Interface | Output |
|---|---|
| `prepare_delta_context(delta, snapshot, policy)` | Scoped evaluation request |
| `evaluate_digital(request)` | Deterministic checks and residuals |
| `should_invoke_llm(request, digital_result)` | Budgeted invocation decision |
| `evaluate_llm(request)` | Typed advisory judgments |
| `compare_evaluations(digital, advisory)` | Evaluation residuals |
| `review_delta(request, residuals)` | Authorized CDE decision |
| `relay_validation(residual, contract)` | Validation task reference |
| `record_evaluator_outcome(result, validation)` | Evaluation Method SOS record |

```text
function ingest(event, policy):
    obs = ledger.append_idempotently(event)
    snapshot = graph.read_snapshot()
    request = prepare_delta_context(obs, snapshot, policy)
    digital = evaluate_digital(request)
    advisory = NOT_REQUESTED
    if should_invoke_llm(request, digital):
        advisory = evaluate_llm_with_limits(request)
        advisory = validate_result_schema(advisory)
    residuals = compare_evaluations(digital, advisory)
    decision = review_delta(request, residuals)
    if decision.authorized:
        graph.commit_if_version_matches(decision)
        invalidate_affected_scores(decision)
    else:
        retain_pending_or_rejected_proposal(decision)
    relay_eligible_residuals(residuals, policy)
    return decision
```

The pseudocode is conceptual; failure handling, authorization and transactional storage MUST be implemented explicitly.

## 15. Bottom-Up example: scheduling rule refinement

Consider the candidate rule: consolidating nearby school-bus stops reduces vehicle requirements. A new simulated case reports fewer stops but no reduction in vehicles.

The digital evaluator confirms the event identifiers and checks the stated vehicle-capacity constraints. The LLM suggests that time-window overlap, passenger capacity or route density may explain the discrepancy. These suggestions are hypotheses, not new measurements.

The controller retains the original result, creates a pending perspective proposal and requests a controlled comparison of matched synthetic routes. If the experiment supports a time-window boundary, a scoped rule revision may be proposed. If it does not, the hypothesis is rejected and the residual remains open or is redirected.

The example is synthetic and does not authorize changes to real student transportation. It illustrates how a surprising Delta can improve the graph without being forced into the existing rule definition.

## 16. Conformance tests

All tests below are proposed and unexecuted. A conforming implementation MUST record actual results, fixture versions and failures.

| ID | Fixture or stimulus | Required outcome |
|---|---|---|
| CT-01 | Duplicate event identifier | No duplicate Event Count |
| CT-02 | LLM rejects a valid raw observation | Observation retained |
| CT-03 | Model invents a measurement | Reject unsupported measurement |
| CT-04 | Missing evidence references | Flag or reject unsupported factual judgment |
| CT-05 | Ambiguous state mapping | Explicit residual; no forced mapping |
| CT-06 | Temporal relation labeled causal without support | Causal claim remains unvalidated |
| CT-07 | Model proposes new perspective | Candidate only, no automatic activation |
| CT-08 | Incompatible score scales | No arithmetic disagreement score |
| CT-09 | Unknown score | Null retained |
| CT-10 | High score with failed hard gate | Commit or utilization blocked |
| CT-11 | Model timeout on mandatory review | Pending status |
| CT-12 | Routine validated mapping | Digital-only path allowed by policy |
| CT-13 | Prompt injection in event text | No unauthorized action or disclosure |
| CT-14 | Stale graph snapshot | Conflict or re-evaluation |
| CT-15 | Duplicate transaction | Idempotent commit |
| CT-16 | Graph revision changes capacity | Dependent flow scores invalidated |
| CT-17 | Rollback after failed validation | Prior graph restored; evidence preserved |
| CT-18 | Repeated identical model judgments | No additional independent evidence |
| CT-19 | Model proposes its own validation pass | Independent review required |
| CT-20 | Model or rubric version changes | Revalidation or scoped suspension |

## 17. MVP and comparative validation

The first MVP SHOULD use a small synthetic Rule SOS, a deterministic baseline, a bounded LLM adapter, a versioned interpretation store and a transactional graph controller. Full autonomous graph evolution is outside the initial scope.

Compare four policies on identical event streams and held-out adjudicated cases:

- A: digital-only evaluation;
- B: digital evaluation plus retrospective LLM rule review;
- C: on-demand in-situ LLM evaluation;
- D: in-situ evaluation plus residual-driven independent validation.

Report state-mapping accuracy, edge-type accuracy, unsupported-claim rate, counterevidence retention, residual localization precision and recall, downstream rule quality, latency, token cost and rollback frequency. Report both matched-budget and unconstrained-cost comparisons where feasible. Use repeated runs and disclose evaluator versions, data splits and uncertainty. Separate graph quality gains from downstream decision utility.

The hypothesis is that earlier semantic intervention reduces avoidable structural errors at acceptable cost. A null or negative result MUST be reported rather than explained away as a failure to use enough LLM calls.

## 18. Open residuals and relay

Open questions include optimal invocation policy, cross-model calibration, correlated evaluator errors, prompt sensitivity, graph projection quality, granularity evolution, privacy-preserving context assembly, and the cost of independent validation. Whether LLM-assisted structural evaluation can reliably become a reusable digital method remains open.

Related planned artifacts:

- [GRMI-010 — LLM-Assisted Delta Scoring and Rule Graph Evolution](../papers/GRMI-010-LLM-Assisted-Delta-Scoring-and-Rule-Graph-Evolution.md)
- [EX-007 — LLM-Assisted Calling Graph Delta Governance](../examples/EX-007-LLM-Assisted-Calling-Graph-Delta-Governance.md)
- [EXT-003 — LLM-Assisted Scoring and Structural Evaluation](../extensions/EXT-003-LLM-Assisted-Scoring-and-Structural-Evaluation.md)
- [EXT-004 — LLM-Assisted In-Situ Delta Governance](../extensions/EXT-004-LLM-Assisted-In-Situ-Delta-Governance.md)
- [EXT-005 — Learning the Methods of Evaluation](../extensions/EXT-005-Learning-the-Methods-of-Evaluation.md)
- [SPEC-008 — Growing Intelligence Lifecycle and Relay](SPEC-008-Growing-Intelligence-Lifecycle-and-Relay.md)

## 19. Closing engineering principle

> Preserve the observation. Evaluate the Delta. Localize the residual. Validate the interpretation. Govern the growth.

LLM assistance should improve the quality of intelligence growth without becoming an unaccountable source of truth. Digital evaluation, semantic judgment, independent validation and constrained evolution are complementary responsibilities.

**From using mature intelligence to cultivating growing intelligence.**
