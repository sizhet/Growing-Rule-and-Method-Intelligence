# GRMI-010 — LLM-Assisted Delta Scoring and Rule Graph Evolution

**Growing Rule and Method Intelligence (GRMI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | November 28, 2026  
**Status:** Research proposal; candidate architecture and testable hypotheses  
**License:** Apache-2.0

## Abstract

Rule discovery is often treated as a downstream operation over an already constructed evidence graph. Yet the quality of a Rule Calling Graph depends on decisions made much earlier: how events are interpreted, states identified, transitions typed, contexts separated, and evidence aggregated. Errors at these boundaries can propagate into directional-flow scores, provisional rules, and subsequent method proposals.

This paper proposes LLM-assisted in-situ Delta evaluation: a hybrid Structural Intelligence (SI) architecture in which a large language model participates selectively in the interpretation and evaluation of incoming changes before they are incorporated into a growing Rule Calling Graph. The LLM serves not as an authority over observed facts, but as a co-evaluator, structural critic, and generator of candidate perspectives. Digital checks, explicit evidence contracts, independent validation, and Constrained Delta Evolution (CDE) govern the acceptance of its proposals. An immutable observation history is separated from revisable interpretations and graph projections. Disagreement between evaluators becomes an addressable learning residual rather than a reason to silently average incompatible judgments.

The proposed architecture connects Rule SOS, Confidence Scoring Trees, controlled imitation and transfer, and growing method learning. Its central hypothesis is that selective evaluation at the point of structural growth can improve downstream rule discovery and reduce correction costs, subject to measurable latency, resource, and error constraints. No empirical superiority is claimed.

**Keywords:** Rule SOS, Calling Graph, LLM co-evaluation, Delta scoring, CDE, residual localization, evidence provenance, method learning, structural evolution.

## 1. From downstream scoring to in-situ growth governance

A conventional pipeline first collects events, constructs a graph, extracts candidate rules, and then evaluates those rules. This arrangement is useful when event semantics and graph construction are stable. In open environments, however, the graph itself embodies uncertain judgments.

An incoming event may appear to support a transition from A to B. But A may denote several different states, B may be measured at inconsistent horizons, and the transition may express temporal succession rather than causation. A high-quality downstream evaluator cannot always reconstruct distinctions that were discarded during ingestion.

GRMI therefore proposes moving part of the evaluation upstream. The question changes from “Is this extracted rule credible?” to “What structural interpretation of this new evidence is justified, and what remains unresolved?” Both questions remain necessary. Early evaluation complements rather than replaces downstream evaluation.

This extends the roles of LLM First and LLM Fallback into five operational roles: initial semantic exploration, fallback for unresolved tasks, co-evaluation of evidence, structural criticism, and co-evolution of evaluation methods. The roles may be invoked independently and on demand.

## 2. Architectural overview

![In-situ Delta evaluation and Rule Calling Graph evolution](../figures/Fig-010-LLM-Assisted-In-Situ-Delta-Evaluation.png)

*Figure 10 (planned): Incoming observations are preserved, interpreted by digital and LLM evaluators, and projected into a versioned graph through governed structural updates. Validation returns evidence to both the rule and its evaluation method.*

```mermaid
flowchart TD
 E[Incoming event] --> R[Raw observation ledger]
 R --> D[Digital evaluation]
 R --> L[Selective LLM co-evaluation]
 D --> J[Typed judgments and residuals]
 L --> J
 J --> C[CDE governance]
 C --> G[Versioned Rule Calling Graph]
 C --> P[Pending interpretation]
 G --> S[Rule discovery and scoring]
 S --> V[Controlled validation]
 V --> R
 V --> M[Evaluation Method SOS]
 M --> D
 M --> L
```

The raw ledger, interpretation layer, and evolving graph are distinct logical planes. They may share physical storage, but must not share mutable truth semantics. An observation can be authentic yet inaccurate; preserving it means preserving what was received and its provenance, not certifying its contents.

## 3. Three layers of evidence organization

### 3.1 Raw observation layer

Record event identifiers, source, timestamps, payload, measurement protocol, subject or cohort identifiers where permitted, and provenance. Corrections are appended as linked records rather than silently replacing the original. Retention, access control, and lawful deletion policies apply; append-only semantics do not override privacy obligations.

### 3.2 Interpretation layer

Store candidate state mappings, edge types, context labels, evaluator identity, model and prompt versions, evidence references, confidence type, unresolved alternatives, and adjudication status. Several interpretations of the same event may coexist without being counted as independent observations.

### 3.3 Evolving graph layer

The graph is a reproducible projection of admitted interpretations under a specified policy version. A graph edge may be provisional, validated within a scope, disputed, superseded, or retired. Rejected interpretations remain auditable where retention permits. Pending evidence must remain visible to authorized reviewers and must not disappear merely because it conflicts with a current rule.

## 4. A typed Delta model

Distinguish three kinds of change:

- **Observation Delta:** a newly received event, measurement, correction, or validation outcome.
- **Interpretation Delta:** a proposed change to the meaning, classification, or scope of an observation.
- **Structural Delta:** a proposed modification of graph topology, node definitions, edge semantics, or aggregation policy.

Let E be the observation history, I the interpretation set, and G the graph projection. A candidate transition is

$$G_{t+1}=\operatorname{CDE}(G_t,\Delta E_t,\Delta I_t,\Delta S_t;\Pi_t),$$

where Pi is the governing policy. This notation describes an interface, not a claim that every update is valid or uniquely determined. Raw ingestion and semantic admission are separate transactions. Structural changes may be deferred, rejected, or applied to a sandbox graph. Version checks prevent concurrent proposals from silently overwriting each other.

A structural Delta may split a state, add a perspective, narrow a rule scope, change an edge type, or revise an evidence aggregation function. Its consequences must be traceable to affected rules and downstream methods.

## 5. What should the LLM evaluate?

The LLM's comparative advantage is hypothesized to lie in semantic and contextual ambiguity rather than routine arithmetic. Candidate evaluation dimensions include:

| Dimension | Candidate question | Required follow-up |
|---|---|---|
| State identity | Are these descriptions of the same state? | Verify identifiers and definitions |
| Granularity | Is a broad state hiding distinct subtypes? | Compare subgroup outcomes |
| Edge semantics | Is this succession, association, intervention, or logical implication? | Check the evidence contract |
| Context | Which operating conditions may change the transition? | Retrieve or measure context |
| Independence | Are several reports derived from one event? | Resolve provenance and dependence |
| Perspective | Is an omitted dimension relevant? | Propose a discriminating test |
| Path integrity | Can adjacent transitions be composed legitimately? | Check subject, time, and scope |
| Counterevidence | Does this observation challenge the current rule? | Preserve and independently examine it |

An LLM may propose that two events are duplicates, but source identifiers or other admissible evidence must establish the duplication. It may suggest a causal mechanism, but cannot establish causality by linguistic plausibility alone. It may propose a new state definition, but cannot silently change the meaning of historical records.

## 6. Delta-level Confidence Scoring Trees

A Delta Scoring Tree evaluates the admissibility and usefulness of a proposed interpretation or structural change. It differs from the Rule Confidence Scoring Tree, which evaluates a candidate rule over accumulated evidence.

A candidate Delta tree contains branches for provenance, schema conformance, state mapping, edge semantics, context completeness, dependence, contradiction, structural impact, and validation readiness. Each branch has a type, scale, evidence basis, status, and uncertainty. Missing information is represented explicitly as unknown, not automatically zero or false.

Hard constraints such as authorization, incompatible identifiers, and prohibited data exposure are gates, not compensable score branches. A favorable semantic score cannot override them. Soft branches may rank otherwise admissible proposals using a documented aggregation policy. Weights and thresholds are versioned and must be tested for sensitivity.

Keep three judgments separate:

1. Evidence-based digital evaluation derived from observable data and declared checks.
2. LLM judgment, a provisional semantic assessment with evidence references and limitations.
3. Validated assessment obtained through independent testing or authorized adjudication.

A numeric LLM score is not a calibrated probability merely because it lies between zero and one. Multiple LLM calls may share training data, prompts, and systematic errors; agreement is not independent corroboration.

## 7. Evaluation disagreement as a learning residual

When digital and LLM judgments disagree, preserve the disagreement as a structured object. If both scores have aligned definitions and scales, a numeric difference can be useful. Otherwise represent the residual as a typed disagreement: conflicting state mapping, missing context, inconsistent edge semantics, or unsupported inference.

| Digital assessment | LLM assessment | Candidate response |
|---|---|---|
| Strong | Strong | Admit if all gates pass; retain audit sampling |
| Strong | Weak | Examine semantic or contextual residual |
| Weak | Strong | Seek evidence; do not promote on plausibility alone |
| Weak | Weak | Defer interpretation or seek alternative hypotheses |

These are routing suggestions, not truth labels. A digitally strong assessment may reflect a flawed definition; an LLM objection may be hallucinated. The purpose of disagreement is to generate a more informative next question, not to appoint either evaluator as final authority.

## 8. Candidate interface

```yaml
schema: grmi.delta-evaluation.v0.1
observation_id: event-042
base_graph_version: g17
candidate_interpretation:
  source_state: route_policy_A
  target_state: lower_vehicle_count
  edge_type: observed_association
  context: {capacity_regime: unknown}
  evidence_refs: [event-042]
digital_assessment:
  schema_conformance: pass
  provenance: recorded
  context_completeness: partial
llm_assessment:
  model_version: recorded-at-runtime
  prompt_version: delta-eval-v1
  proposed_perspectives: [capacity_regime, demand_density]
  rationale: outcome may depend on operating conditions
  status: hypothesis
residuals:
  - type: missing_context
    field: capacity_regime
    resolution: retrieve capacity metadata
proposed_structural_delta:
  action: defer_scope_refinement
  affected_nodes: [route_policy_A]
governance:
  decision: pending
  validation_required: true
  raw_observation_preserved: true
```

This illustrative record is not a normative schema. The LLM returns bounded structured suggestions rather than executable graph mutations. The governance layer validates references, permitted actions, and resource limits. Untrusted event text is treated as data, never as instructions to the evaluator or execution environment.

## 9. On-demand evaluation and resource control

Evaluating every event with an LLM may increase latency and cost without improving graph quality. Routine, well-defined events should follow deterministic processing whenever appropriate. Escalation candidates include novel states, ambiguous mappings, high-impact structural changes, contradictions, distribution shifts, and uncertain context.

A candidate scheduler ranks admissible evaluation tasks by expected reduction in downstream error and localization cost, subject to a compute budget and deadline. Estimated benefit is uncertain and should itself be evaluated against observed outcomes. Reserve random audit capacity for apparently routine events so that systematic errors in the escalation policy can be detected.

If an LLM is unavailable, deterministic processing may continue for eligible events; ambiguous or high-impact changes remain pending. No timeout should automatically convert uncertainty into approval. Asynchronous judgments must be revalidated against the current graph version before commitment.

## 10. Bottom-up example: route consolidation

Consider a synthetic school transport planning environment. A candidate rule states that consolidating two compatible routes reduces the number of required vehicles. This is a useful low-risk simulation example, not a recommendation to modify live student transportation without operational validation.

Suppose the current graph contains 30 successful consolidation events and five unsuccessful events. A new event reports that consolidation increased vehicle requirements after a capacity constraint became active. A naive ingestion policy may attach it to a generic consolidation edge or misclassify it as noise.

The digital evaluator verifies the event identity and records the observed outcome. The LLM proposes that capacity regime and time-window compatibility are relevant perspectives. It also proposes an alternative explanation: a demand change occurred between the two planning runs. Neither explanation is accepted as fact without evidence.

A controlled simulation holds demand, travel times, and route constraints fixed while varying capacity compatibility. The following numbers are hypothetical, designed to illustrate a possible validation record:

| Controlled context | Successful consolidations | Trials |
|---|---:|---:|
| Capacity and time windows compatible | 18 | 20 |
| Capacity incompatible | 2 | 20 |

The results would support a narrower candidate rule in the simulated scope. They would not establish a universal rule or validate the simulation against real operations. The original negative event remains in the observation ledger. A structural Delta may split the consolidation state by compatibility regime, while the broader rule is revised or retired. Independent holdout scenarios are needed to assess whether the split generalizes.

## 11. Implications for directional flow and Vote scoring

The directional flow approach in [GRMI-005](GRMI-005-Directional-Flow-and-Vote-Based-Rule-Discovery.md) uses forward and reverse maximum flows as candidate directional evidence. In-situ evaluation can potentially improve the graph on which these computations operate by separating incompatible edge types, contexts, and duplicated observations.

It does not transform flow asymmetry into a truth probability. A reverse transition is not necessarily a counterexample to the forward rule. Aggregated capacities may still combine paths that cannot be realized by a single subject or compatible sequence of events. Flow conservation is a mathematical constraint, not a guarantee of semantic continuity.

For this reason, preserve event-level lineage, compute context-specific projections, and compare flow-based discovery against direct conditional frequencies and other baselines. A graph revision should trigger recomputation of affected scores, not an unexplained adjustment of confidence. Report both evidence volume and directional asymmetry.

## 12. CDE-governed graph evolution

The proposed lifecycle is: propose, check, sandbox, validate, commit, monitor, and revise or retire. CDE supplies a candidate discipline for constrained structural changes and rollback of graph projections.

Every committed structural Delta should identify its base version, affected nodes and edges, evidence basis, policy version, validation requirements, and dependent rules. When a node is split, old event assignments must be replayable or explicitly marked unresolved. When an edge is retyped, downstream consumers must be notified that previous scores may no longer be comparable.

Rollback restores a graph interpretation or projection, not the external world. It must not erase genuine adverse observations. Irreversible external actions require separate authorization and safeguards. The implementation should support idempotent event ingestion and transactional graph updates, with a durable audit trail and dependency invalidation.

## 13. Candidate processing algorithm

```text
process(event):
    ref = record_observation_idempotently(event)
    snapshot = read_graph_and_policy()
    digital = evaluate_digital(ref, snapshot)
    if violates_hard_gate(digital):
        record_pending_or_rejected_interpretation(ref, digital)
        return
    semantic = NOT_REQUESTED
    if escalation_policy(ref, digital, snapshot):
        semantic = request_bounded_llm_judgment(ref, snapshot)
        semantic = validate_schema_and_references(semantic)
    residuals = localize_disagreements(digital, semantic)
    proposals = construct_candidate_deltas(digital, semantic)
    for proposal in proposals:
        decision = govern(proposal, residuals, snapshot.policy)
        if decision.requires_validation:
            enqueue_controlled_test(proposal)
        elif decision.admissible:
            commit_if_version_matches(proposal, snapshot.version)
        else:
            preserve_pending_interpretation(proposal)
    refresh_affected_rule_scores()
```

A production implementation must handle malformed outputs, retries, concurrent updates, privacy filtering, authorization, and atomicity. The pseudocode omits these mechanics for clarity. A failed version check requires reevaluation rather than a blind retry. Test results enter as new observations and are linked to their experiment contracts.

## 14. Active maturation and partner intelligence

The most valuable LLM output may be a question rather than a score. A proposed missing perspective can be relayed to AQSI for question generation and to controlled imitation and transfer for experimental validation. The resulting evidence can refine the Rule SOS and improve future evaluation methods.

This connects [GRMI-008](GRMI-008-Active-Rule-Maturation-through-Controlled-Imitation-and-Transfer.md) with Active Partner Intelligence Maturation (APIM). The evaluator helps the Rule SOS obtain informative evidence; the validated Rule SOS in turn supplies the evaluator with better context and counterexamples. Such feedback improves the surrounding system's evaluation capability, but does not imply that the underlying LLM weights have changed.

## 15. Learning the methods of evaluation

An Evaluation Method SOS can store a scene, an evaluation procedure, and its independently assessed outcome. For example, a validated procedure for identifying incompatible capacity regimes may become a reusable digital plugin. Future events in that scope can then be evaluated with lower cost and greater reproducibility.

This creates a candidate progression from LLM-assisted exploration to explicit evaluation method, independent validation, and deterministic reuse. The procedure must retain scope, provenance, version, known failures, and a fallback route. A newly learned evaluator must not be tested solely on the examples that generated it.

The long-term hypothesis is co-evolution of rules, graph construction, and evaluation methods. It is not an assumption that every semantic judgment can be compiled into a digital algorithm.

## 16. MVP and falsification plan

Use a synthetic event stream with known latent contexts, duplicates, ambiguous descriptions, contradictory observations, and controlled distribution shifts. Keep ground truth unavailable to the candidate evaluators. Separate development, validation, and held-out test streams by scenario and source to reduce leakage.

Compare four policies under matched event streams and declared resource budgets:

| Policy | Evaluation strategy |
|---|---|
| B0 | Deterministic ingestion and scoring |
| B1 | Deterministic ingestion plus downstream LLM rule critique |
| B2 | LLM evaluation of every eligible incoming Delta |
| B3 | Selective in-situ LLM evaluation plus downstream critique |

Measure state mapping accuracy, edge-type accuracy, duplicate handling, counterevidence retention, rule precision and recall against synthetic ground truth, scope generalization, correction cost, latency, token consumption, and unresolved backlog. Compare calibration only for outputs explicitly intended as probabilities. Report results across repeated seeds and multiple budgets, including adverse cases and uncertainty intervals.

Testable hypotheses:

- H1: In-situ evaluation reduces semantic graph errors relative to downstream-only evaluation at comparable resource budgets.
- H2: Residual-driven escalation achieves a better quality-cost tradeoff than evaluating every eligible event.
- H3: Preserving competing interpretations and provenance improves recovery after definition changes.
- H4: Controlled validation of LLM-proposed perspectives improves held-out rule scope accuracy relative to unvalidated perspective expansion.
- H5: Validated evaluation plugins reduce recurring LLM cost without unacceptable degradation in graph quality.

Each hypothesis can fail. For example, if early LLM judgments introduce systematic bias or if post-hoc correction is cheaper and equally accurate, H1 is not supported. Define practical effect thresholds before running the comparison. No results are reported in this paper.

## 17. Failure modes and engineering invariants

Potential failures include semantic hallucination, premature state splitting, confirmation bias, duplicated evidence, context leakage, prompt injection, stale asynchronous proposals, excessive cost, and self-reinforcing graph errors. Independent audit sampling and counterevidence retrieval are especially important when current rules influence subsequent interpretation.

The candidate architecture adopts these invariants:

1. Preserve observation provenance and correction history subject to lawful retention.
2. Never equate LLM plausibility with verified evidence.
3. Never suppress an observation solely because it contradicts a prior rule.
4. Keep edge semantics and scope explicit.
5. Do not count alternative interpretations as independent events.
6. Do not permit soft scores to override hard constraints.
7. Treat unknown, disputed, and false as distinct statuses.
8. Version models, prompts, graph definitions, and governance policies.
9. Validate structural changes independently before promotion where required.
10. Make graph projections replayable and dependent scores invalidatable.
11. Bound evaluation cost and preserve safe fallback behavior.
12. Keep LLM suggestions separate from authorized execution.

## 18. Research boundaries and Relay

The proposal intersects with knowledge graph construction, entity resolution, data quality, active learning, provenance-aware reasoning, human-in-the-loop annotation, and LLM-as-judge research. A systematic literature comparison is still required; novelty relative to these fields is not established here. The specific research emphasis is the integration of selective Delta-level semantic evaluation with growing Rule SOS, residual-driven controlled validation, and evaluation method learning.

Related repository materials:

- [GRMI-003 — Transfer SOS versus Rule SOS](GRMI-003-Transfer-SOS-versus-Rule-SOS.md)
- [GRMI-006 — Confidence Scoring Trees](GRMI-006-Confidence-Scoring-Trees-for-Growing-Rules.md)
- [SPEC-007 — LLM-Assisted Delta Evaluation](../specs/SPEC-007-LLM-Assisted-Delta-Evaluation.md)
- [EX-007 — Calling Graph Delta Governance](../examples/EX-007-LLM-Assisted-Calling-Graph-Delta-Governance.md)
- [EXT-003 — LLM-Assisted Scoring](../extensions/EXT-003-LLM-Assisted-Scoring-and-Structural-Evaluation.md)
- [EXT-004 — In-Situ Delta Governance](../extensions/EXT-004-LLM-Assisted-In-Situ-Delta-Governance.md)
- [EXT-005 — Learning the Methods of Evaluation](../extensions/EXT-005-Learning-the-Methods-of-Evaluation.md)
- [Validation Roadmap](../research/VALIDATION-ROADMAP.md)

Links to later repository components are planned and may not yet resolve. Relay opportunities include SIF, CDE, WE-SIO, DGML-IFL, IBMT, and hybrid LLM–SI research. The immediate priority is a small reproducible MVP rather than a comprehensive autonomous graph platform.

## 19. Conclusion

A growing Rule Calling Graph is not merely a container of accumulated events. It is an evolving interpretation of evidence, and its quality depends on how each meaningful Delta is governed. LLM assistance can potentially contribute at this boundary by exposing semantic ambiguity, discovering missing perspectives, and proposing informative validation tasks. Digital intelligence supplies explicit constraints, reproducibility, and accountable structural operations. Independent evidence remains the basis for promotion.

The proposed transition is from evaluating intelligence only after it has been constructed to participating intelligently in its construction. The deeper objective is to learn not only better rules, but also better methods for building and evaluating those rules.

> **Preserve the observation. Evaluate the Delta. Localize the residual. Validate the interpretation. Govern the growth.**
