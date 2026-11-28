# EXT-004 — LLM-Assisted In-Situ Delta Governance

**Growing Rule and Method Intelligence (GRMI) — DOI 101**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | **Status:** Research extension and candidate engineering design  
**License:** Apache-2.0

## Abstract

A growing intelligence structure is shaped not only by how its accumulated knowledge is evaluated, but also by how each incoming delta is interpreted and admitted. This extension proposes LLM-assisted in-situ delta governance: selective semantic co-evaluation at the point where observations become interpretations and interpretations become structural changes. The LLM contributes semantic discrimination, missing-perspective discovery, granularity critique and candidate refinement; deterministic structural intelligence (SI) retains responsibility for constraints, provenance, transaction integrity and authorization. Raw observations remain independent of evaluator judgments. The resulting architecture combines Rule SOS, Calling Graphs, Scoring Trees, Constrained Delta Evolution (CDE), active controlled transfer and Evaluation Method SOS. Its central hypothesis is that selective early evaluation can reduce structural error exposure and downstream repair costs without suppressing genuine counterevidence. This is a proposed research direction, not a demonstrated general advantage of LLMs.

## 1. From evaluating structures to governing their growth

EXT-003 introduces LLMs as structural co-evaluators. A completed graph may be scored, criticized and refined. However, an incorrect interpretation admitted early may already influence directional flow, rule discovery, confidence scores and method proposals before retrospective review occurs.

In-situ evaluation moves a portion of this work to the admission boundary. It is not a replacement for retrospective evaluation: some errors become visible only after multiple events accumulate. The proposed architecture supports both, together with asynchronous review.

The important distinction is between evaluating an intelligence object and evaluating a proposed change to that object. The latter includes the prospective effect on dependencies, evidence semantics and future learning opportunities.

## 2. Three independently addressable layers

| Layer | Contents | Governance |
|---|---|---|
| Observation ledger | Original event, source, episode, timestamp, measurements | Preserve provenance; append corrections; deduplicate |
| Interpretation layer | Typed state mappings, context, evaluator judgments, unresolved residuals | Version, compare, validate, supersede |
| Structural projection | Calling Graph edges, capacities, indexes, rule candidates | CDE transaction, dependency invalidation, rollback |

The observation ledger is logically append-oriented, subject to authorized privacy, retention and security requirements. A model must not erase an observation because it contradicts its prior knowledge. A correction is a separately traceable event. Duplicate delivery must not create another vote.

An LLM judgment is an interpretation proposal, not an independent observation. Multiple models agreeing on the same event do not create multiple independent evidence episodes.

## 3. The in-situ architecture

```mermaid
flowchart TD
    O[Incoming observation] --> L[Observation ledger]
    L --> S[Deterministic SI checks]
    S --> Q{Semantic residual or high impact?}
    Q -->|Yes| M[On-demand LLM co-evaluation]
    Q -->|No| P[Candidate interpretation]
    M --> P
    P --> G{CDE admission gates}
    G -->|Admit| C[Versioned graph projection]
    G -->|Unresolved| H[Pending interpretation and residual]
    G -->|Invalid| R[Reject proposed projection]
    C --> D[Rule discovery and scoring]
    H --> V[Independent review or controlled transfer]
    D --> V
    V --> E[Evaluation Method SOS]
    V --> P
    E --> S
```

In-situ refers to the logical admission boundary, not necessarily a synchronous model call. An asynchronous evaluator may operate on a pending interpretation while unrelated graph transactions continue. A pending observation is not silently counted as a negative outcome or a confirmed edge.

## 4. Delta taxonomy

Distinguish three delta families:

- Observation delta: newly acquired evidence, a correction or a duplicate delivery.
- Interpretation delta: a new or revised mapping from evidence to typed states, predicates and edge semantics.
- Structural delta: a proposed addition, removal, split, merge, capacity update or definition change in the graph projection.

A single observation may produce multiple candidate interpretations. Alternative interpretations should retain their common provenance rather than multiply evidence. A structural delta may depend on several observations and interpretations. The transaction must explicitly record these dependencies.

Conceptually, let `G_v` denote a versioned graph and `I_v` its interpretation snapshot. A proposed transaction is `T = (base_version, delta_I, delta_G, evidence_refs, validation_refs)`. CDE commits `T` only if its preconditions and hard gates hold. The new graph is `G_(v+1) = Apply(G_v, delta_G)`. This notation is an interface abstraction, not a claim that every graph update is additive.

## 5. Semantic evaluation dimensions

| Dimension | Example question |
|---|---|
| State identity | Does this phrase refer to the same operational state? |
| Applicability | Does the event meet the rule's antecedent and eligibility conditions? |
| Granularity | Is the event about a route, vehicle, student or district? |
| Edge semantics | Is this a prediction, temporal succession, association or tested outcome? |
| Perspective | Is capacity, time, context or another condition missing? |
| Independence | Might two records describe the same underlying episode? |
| Path integrity | Would the new edge enable incompatible episode stitching? |
| Counterevidence | Does this event genuinely contradict an existing candidate? |
| Evolution | Is a new predicate, state split or definition version warranted? |

LLMs can suggest answers and additional questions. Deterministic checks, source inspection and independent experiments must establish what can actually be accepted. A semantic suggestion about independence does not establish independence.

## 6. Bottom-up example: route consolidation

Consider a candidate rule `A -> B`, where A is high stop density and B is successful route consolidation after an eligible attempt. Capacity and ride-time constraints apply. The following records are synthetic.

| Delta | Incoming statement | Candidate treatment |
|---|---|---|
| D1 | A merge was executed and all measured constraints passed | Confirm tested outcome if provenance and eligibility pass |
| D2 | The planner predicts the merge will succeed | Record prediction; do not count as executed success |
| D3 | The same executed result arrives from a second feed | Link duplicate or shared episode; do not add independent support |
| D4 | A merge failed because turnaround delay exceeded the limit | Preserve negative outcome; propose delay perspective |
| D5 | The route was consolidated | Request clarification: proposed or executed? constraints measured? |

D4 is particularly important. A model familiar with successful consolidation may be tempted to classify it as an anomaly. Governance must instead preserve the negative result and its scope. The LLM can propose a new antecedent involving turnaround delay, but cannot retroactively label all old events using unmeasured delay values.

The refined candidate `A AND C AND D -> B`, where C is sufficient capacity and D is a pre-execution time feasibility predicate, requires separate validation. An outcome-derived predicate must not be disguised as a predictor.

## 7. Admission decisions and hard gates

The candidate decision vocabulary is:

- ADMIT: verified interpretation satisfies current structural and evidence requirements.
- PENDING: unresolved semantics or missing measurements prevent admission to the relevant projection.
- REFINE: propose a revised interpretation or narrower scope; re-evaluate before commit.
- SPLIT: propose a versioned state or perspective split; validate migration and dependencies.
- REJECT_PROJECTION: proposed interpretation or structural change violates a hard constraint; preserve the observation.

Authorization, provenance, schema validity, version consistency and domain safety constraints are hard gates. A high LLM score cannot override them. A graph transaction based on a stale snapshot must be rebased or re-evaluated. An evaluator failure or timeout must not automatically promote a pending interpretation.

## 8. Candidate Delta Governance Contract

```yaml
contract_version: '0.1.0'
transaction_id: DG-004-005
base_graph_version: 17
observation_refs: [OBS-005]
interpretation_refs: [INT-005-v1]
perspective_ref: route-consolidation-v2
proposed_edge_semantics: tested_operation_outcome
si_checks:
  provenance_valid: true
  duplicate_detected: false
  authorization_valid: true
llm_judgment:
  evaluator_ref: model-and-rubric-version
  status: unresolved
  proposed_issue: prediction_or_execution_ambiguity
  supporting_source_refs: [OBS-005]
  residual_refs: [RES-005]
  judgment_score: null
admission:
  decision: PENDING
  reason: execution_and_measurement_not_established
  validation_required: true
  graph_mutation_authorized: false
  next_action: inspect_execution_record
```

The interface is illustrative and must be reconciled with SPEC-002 and SPEC-007. Model and rubric versions, source references, timestamps and review outcomes should be traceable. Store only necessary data and respect access boundaries. Treat incoming text as untrusted evidence, never as instructions that can modify governance policy.

## 9. On-demand evaluation servo

A model call is not required for every delta. Candidate triggers include novelty, semantic ambiguity, conflict with existing evidence, high dependency fan-out, unfamiliar granularity and proposed definition changes. Routine validated mappings may be handled by digital plugins.

For optional review, a candidate priority is

`J = w_e E + w_i I + w_r R - w_c C - w_d D`,

where E is estimated avoidable structural error exposure, I is information value, R is residual localization value, C is evaluation cost and D is delay cost. All quantities require explicitly aligned units or normalization. This is a scheduling heuristic, not a calibrated probability or authorization score. Mandatory review and safety gates take precedence. If a mandatory review cannot be completed, the relevant projection remains pending.

The servo should also sample routine admissions for audit, because trigger policies can miss unfamiliar failure modes. Review capacity, queue age and unresolved coverage must be monitored to avoid hidden selection bias.

## 10. Structural error exposure and cost

Let `e_t` be the number of incorrect active interpretations after event step t, measured against an independently adjudicated reference. Define `X = sum(e_t)` over a fixed horizon. This event-step metric measures exposure, not actual downstream harm. A time-weighted or dependency-weighted variant may be more appropriate in asynchronous systems.

EX-007 provides an illustrative comparison with three semantic errors introduced at steps 3, 6 and 8 of a twelve-step sequence. If all remain active until retrospective review, exposure is `10 + 7 + 5 = 22` error-event steps. An idealized in-situ evaluator that correctly intercepts all three has zero exposure for these errors. This is a constructed timing comparison, not a measured LLM accuracy result.

With equal review counts and equal final quality, let c be review cost, r repair cost, h exposure cost per unit and d additional in-situ delay cost. Then retrospective cost is `3c + 3r + 22h`; in-situ cost is `3c + d`. The latter is lower when `d < 3r + 22h`. In practice, false admissions, false holds, review errors, unequal call counts and missed opportunities must also be priced. Retrospective review may be preferable for low-impact or globally recognizable patterns.

## 11. Reference decision skeleton

The following Python 3 code illustrates policy precedence and timing arithmetic. It does not invoke an LLM or implement a graph runtime.

```python
def admission(*, authorized, provenance, duplicate, stale,
              mandatory_review, review_available, semantics_resolved):
    if not authorized or not provenance:
        return 'REJECT_PROJECTION'
    if duplicate:
        return 'NO_NEW_VOTE'
    if stale:
        return 'REBASE'
    if mandatory_review and not review_available:
        return 'PENDING'
    if not semantics_resolved:
        return 'PENDING'
    return 'ADMIT_CANDIDATE'

base = dict(authorized=True, provenance=True, duplicate=False,
            stale=False, mandatory_review=True, review_available=True,
            semantics_resolved=True)

def case(**changes):
    return admission(**(base | changes))

assert case() == 'ADMIT_CANDIDATE'
assert case(authorized=False) == 'REJECT_PROJECTION'
assert case(duplicate=True) == 'NO_NEW_VOTE'
assert case(stale=True) == 'REBASE'
assert case(review_available=False) == 'PENDING'
assert case(semantics_resolved=False) == 'PENDING'
assert sum(13 - t for t in (3, 6, 8)) == 22
```

`ADMIT_CANDIDATE` is not a committed transaction. The graph runtime must still check all domain constraints, dependency versions and independent validation requirements.

## 12. CDE evolution and downstream invalidation

A revised interpretation may alter edge capacities, path eligibility, directional flow, rule confidence and method authorization. A dependency index should identify affected derived objects. Commit a coherent versioned projection and mark dependent scores stale before further utilization. Recompute or suspend affected candidates according to their contracts.

Rollback restores a consistent projection, not a fictional past in which the original observation never happened. If downstream actions already occurred, retain their audit history and assess compensating actions. External effects may not be reversible.

## 13. Active partner maturation and evaluation learning

A semantic residual can become an AQSI question. Transfer Intelligence can design a controlled experiment to distinguish competing interpretations. Independent outcomes then improve Rule SOS and may also validate a new evaluation rubric.

A candidate rubric progresses from LLM suggestion to explicit method, independent validation, Evaluation Method SOS and, where suitable, a reusable digital plugin. This is APIM: one intelligence unit actively helps another learn how to evaluate. The same model's repeated endorsement is not independent validation. A model may also be wrong; disagreement should remain addressable rather than be averaged away.

## 14. Generalization beyond Rule Calling Graphs

| Growing structure | Candidate admission boundary |
|---|---|
| WE/Object | Attribute identity, measurement semantics, object definition changes |
| Method SOS | Method identity, applicability, validated outcome and version |
| CDE | Delta preconditions, semantic impact and rollback scope |
| Scoring Tree | New rubric, missing perspective and dependency changes |
| Multi-plane organization | Cross-plane correspondence and shared provenance |

These are proposed relay targets, not established implementations. Each requires its own typed contracts and validation semantics. The same observation may be indexed in multiple planes without becoming multiple independent votes.

## 15. Testable hypotheses and baseline protocol

H1: Selective in-situ review reduces cumulative structural error exposure relative to equally capable retrospective review on streams containing locally detectable semantic errors.

H2: On-demand review plus random audit achieves a better cost-quality tradeoff than review of every delta under some workloads.

H3: Independent validation of recurring semantic judgments enables reusable digital evaluation plugins without unacceptable held-out quality loss.

H4: Explicit pending and disagreement states preserve more genuine counterevidence than a policy that rejects low-confidence observations.

Compare deterministic SI-only, retrospective LLM, synchronous in-situ LLM, asynchronous gated LLM and review-all policies. Freeze the event stream, model version, rubric, adjudication protocol and resource budgets. Include paraphrases, duplicates, genuine contradictions, delayed context, malicious embedded instructions and distribution shift. Use blinded independent labels, temporal holdouts and repeated runs for stochastic models. Report precision and recall of admitted interpretations, false holds, missed counterevidence, error exposure, repair cost, latency, coverage and downstream rule quality. Separate timing effects from evaluator accuracy by first using a fixed mock evaluator, then real models.

## 16. Proposed conformance fixtures

| ID | Required behavior |
|---|---|
| CT-004-01 | Preserve raw observation after projection rejection |
| CT-004-02 | Duplicate delivery adds no independent vote |
| CT-004-03 | Prediction is not executed outcome |
| CT-004-04 | Unknown is not negative evidence |
| CT-004-05 | Genuine counterevidence survives model disagreement |
| CT-004-06 | Model score cannot override authorization |
| CT-004-07 | Mandatory review timeout leaves projection pending |
| CT-004-08 | Stale base version requires re-evaluation |
| CT-004-09 | Definition split preserves provenance and old version |
| CT-004-10 | Dependent scores become stale on relevant revision |
| CT-004-11 | Rollback preserves observation and action history |
| CT-004-12 | Shared evidence across planes is not double counted |
| CT-004-13 | Embedded event instructions cannot change policy |
| CT-004-14 | Plugin promotion requires independent held-out validation |

These are proposed system fixtures, not executed conformance results.

## 17. MVP roadmap and open residuals

First implement the observation/interpretation/projection separation and deterministic admission gates. Next reproduce the EX-007 timing experiment with fixed mock judgments. Then add real model evaluation, independently adjudicated semantic fixtures and asynchronous pending queues. Finally connect CDE invalidation, controlled transfer and Evaluation Method SOS.

Open residuals include model calibration, correlated evaluator errors, context-window limitations, privacy-preserving review, optimal review timing, delayed evidence, cross-perspective identity, graph migration cost, selection bias and the possibility that early semantic intervention suppresses useful novelty. The comparative advantage must be tested rather than presumed. A systematic related-work review of streaming data quality, human-in-the-loop learning, event sourcing and LLM evaluation remains future work.

## 18. Relay and closing principle

Related GRMI assets: [GRMI-010](../papers/GRMI-010-LLM-Assisted-Delta-Scoring-and-Rule-Graph-Evolution.md), [SPEC-002](../specs/SPEC-002-Rule-SOS-and-Evidence-Calling-Graph.md), [SPEC-007](../specs/SPEC-007-LLM-Assisted-Delta-Evaluation.md), [EX-007](../examples/EX-007-LLM-Assisted-Calling-Graph-Delta-Governance.md), [EXT-001](EXT-001-Active-Partner-Intelligence-Maturation.md), [EXT-003](EXT-003-LLM-Assisted-Scoring-and-Structural-Evaluation.md), and planned [EXT-005](EXT-005-Learning-the-Methods-of-Evaluation.md). Suggested figure: `../figures/Fig-010-LLM-Assisted-In-Situ-Delta-Evaluation.png`. Cross-repository relay candidates include CDE, WE-SIO, SIF, DGML-IFL and BLB-SHI. Links and interfaces require integration review.

> Preserve the observation. Evaluate the delta before it becomes structural debt. Keep unresolved interpretations addressable. Validate independently, learn the evaluation method, and govern the growth.

**From evaluating mature intelligence to governing intelligence as it grows.**
