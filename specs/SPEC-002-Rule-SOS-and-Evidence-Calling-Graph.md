# SPEC-002 — Rule SOS and Evidence Calling Graph

**Project:** Growing Rule and Method Intelligence (GRMI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; implementation and conformance testing pending  
**License:** Apache-2.0

## 1. Purpose

This specification defines the evidence substrate of Growing Rule Intelligence. A Rule SOS (State–Object–Servo) organizes addressable observations, state relationships, candidate rules, and their evolving evidence. An Evidence Calling Graph provides a directed, perspective-dependent projection of that substrate for discovery, localization, scoring, and controlled validation.

Unlike a Transfer SOS populated by directly tested transfers, a Rule SOS may contain ambiguous observational associations, incomplete outcomes, hidden conditions, and incompatible interpretations. Its graph MUST NOT be treated as a collection of established implications.

The objective is to support growth without sacrificing evidence integrity: retain observations, evolve interpretations, discover candidate rules, and validate their applicability independently.

## 2. Normative language and scope

MUST and MUST NOT identify required conformance behavior. SHOULD identifies a recommended default that may be overridden with a recorded justification. MAY identifies an optional capability. These requirements describe the proposed GRMI interface, not an existing certified implementation.

This specification governs evidence ingestion, state addressing, graph construction, path eligibility, provenance, snapshots, and structural updates. Numerical flow scoring is delegated to SPEC-003; rule promotion and utilization contracts to SPEC-004; controlled experiments to SPEC-005; LLM-assisted evaluation to SPEC-007; lifecycle and relay to SPEC-008.

## 3. Architectural separation

```mermaid
flowchart TD
    E[Incoming event] --> L[Raw observation ledger]
    L --> I[Versioned interpretation layer]
    I --> G[Perspective-specific graph projection]
    G --> D[Directional discovery and residual localization]
    D --> R[Provisional rule registry]
    R --> X[Controlled transfer experiment]
    X --> V[Validation evidence ledger]
    V --> I
    I --> C[CDE governance]
    C --> G
```

The system MUST maintain three logically distinct layers:

1. **Observation layer:** source records, measured values, outcome status, provenance, and correction history.
2. **Interpretation layer:** state mappings, contextual assignments, semantic hypotheses, and evaluator judgments.
3. **Graph layer:** reproducible projections of eligible interpretations under a declared perspective and graph policy.

A fourth logical registry MAY store candidate rules and their validation contracts. A rule registry entry MUST reference its supporting graph snapshot and evidence, rather than silently embedding a mutable graph score as truth.

## 4. Canonical observation contract

```yaml
observation_id: obs-0001
schema_version: '0.1'
source_ref: dataset-A/row-001
source_digest: null  # populated by ingestion adapter
subject_id: task-17
episode_id: run-42
independence_group: run-42
observed_at: '2026-11-28T12:00:00Z'
ingested_at: '2026-11-28T12:01:00Z'
source_state: {state_ref: A, definition_version: 1}
operation_ref: op-01
outcome:
  status: observed
  target_state_ref: B
  measurement_ref: measurement-001
context_ref: context-01
evidence_kind: observational
quality_flags: []
correction_of: null
```

The example is illustrative. An implementation MUST assign stable identifiers, retain source references, and distinguish event time from ingestion time. It MUST distinguish an observed outcome from missing, censored, pending, and inapplicable outcomes. Missing outcomes MUST NOT be encoded as negative outcomes.

Observation corrections MUST be appended as traceable amendments. Historical snapshots MUST remain reproducible subject to applicable retention and privacy constraints. Authorized deletion MUST invalidate affected projections and record a non-sensitive tombstone where lawful; immutability MUST NOT override deletion obligations.

Repeated ingestion of the same observation identity and payload MUST be idempotent. Conflicting payloads under the same identity MUST be quarantined or handled through explicit correction, not counted twice.

## 5. State and perspective addressing

A state reference MUST identify a definition version and a semantic type. A state definition SHOULD specify predicates, units, relevant time horizon, and applicability conditions. State identity MUST NOT be inferred from label equality alone.

A perspective is a versioned projection contract:

```yaml
perspective_id: P-route-density
version: 1
state_definition_set: route-states-v1
context_predicates: [region_type, vehicle_capacity]
observation_window: window-01
edge_semantics: observed_transition
aggregation_policy: unique_event_count
missing_context_policy: separate_unknown
```

State Family Trees MAY provide hierarchical addressing. Parent-child membership MUST be distinguished from approximate similarity. Multiple perspectives MAY classify the same observation differently; they MUST retain common observation identifiers so that cross-perspective evidence cannot be mistaken for independent support.

Unknown context SHOULD be represented explicitly. A perspective filter MUST NOT silently discard unfavorable outcomes. Its inclusion and exclusion criteria MUST be recorded before confirmatory evaluation.

## 6. Evidence interpretation contract

```yaml
interpretation_id: int-0001
version: 1
observation_refs: [obs-0001]
perspective_ref: P-route-density@1
source_state_ref: A@1
target_state_ref: B@1
edge_semantics: observed_transition
status: accepted_for_projection
evaluator_ref: digital-mapper@1
judgment_ref: null
residual_refs: []
supersedes: null
```

Allowed interpretation states SHOULD include `proposed`, `accepted_for_projection`, `pending`, `rejected`, and `superseded`. Rejection of an interpretation MUST NOT imply rejection of the underlying observation.

Edge semantics MUST be typed. At minimum, implementations MUST distinguish observed transition, temporal succession, association, tested operation outcome, and logical implication. A graph projection MUST declare which types are eligible for traversal. Mixing types requires an explicit composition contract; an observed transition MUST NOT be relabeled as causal or deductive evidence merely because an evaluator considers it plausible.

## 7. Directed graph and Event Count

For a declared perspective P and snapshot t, define a directed graph G(P,t) = (V,E). Nodes are versioned state references. Edges are ordered state pairs with compatible semantic types and provenance.

For an edge e, let S(e) be the set of eligible unique observation identifiers supporting that edge. The default Event Count is:

$$n(e)=|S(e)|.$$

The default capacity is c(e) = n(e). A weighted capacity MAY be used under a named policy, but MUST be nonnegative, finite, reproducible, and separately identified from the raw Event Count.

```yaml
edge_id: edge-A-B
source: A@1
target: B@1
perspective_ref: P-route-density@1
semantic_type: observed_transition
event_count: 12
independence_group_count: 8
capacity: 12
capacity_policy: unique_event_count
provenance_index_ref: evidence-index-AB
snapshot_ref: graph-0007
```

The example values are synthetic. Event Count measures eligible observations, not independent trials or rule probability. An implementation MUST retain the distinction between observation count and independence-group count. Multiple events from one episode MAY be legitimate transitions but MUST NOT automatically be treated as independent votes.

An edge A→B and an edge B→A MUST be separately represented. Neither edge is the logical negation of the other. A direct counterexample to a candidate A⇒B requires an eligible instance satisfying A with a verified incompatible outcome under the declared rule contract.

## 8. Calling Path eligibility

A Calling Path is an ordered sequence of eligible edges connecting a source state to a target state. Its graph connectivity establishes structural reachability, not a verified event trajectory.

A path query MUST declare its perspective, semantic policy, graph snapshot, and permitted context composition. When a path is claimed to represent an observed trajectory, adjacent transitions MUST be supported by compatible subject, episode, time ordering, and operation semantics. A path assembled from unrelated episodes MAY remain a discovery hypothesis, but MUST be labeled as such.

A path result SHOULD distinguish:

- structural reachability;
- provenance-compatible trajectory;
- validated compositional operation;
- deductively valid implication chain.

These are different evidence classes. A system MUST NOT promote one to another without the required validation.

Self-loops MAY be retained for persistence or recurrence analysis. They MUST NOT inflate source-to-target directional flow. Flow decomposition SHOULD remove pure circulations; simple path enumeration SHOULD prevent repeated-node expansion. Reverse edges in a residual network are computational artifacts and MUST NOT be recorded as observed reverse transitions.

## 9. Directional discovery interface

For distinct nodes A and B, compute independent maximum-flow problems on the same eligible graph snapshot:

$$F_+=\operatorname{MaxFlow}(G,A,B),\qquad F_-=\operatorname{MaxFlow}(G,B,A).$$

The original directional Vote score is D1 = (F+ − F−)/F+ when F+ > 0. A symmetric alternative is D2 = (F+ − F−)/(F+ + F−) when the denominator is positive. Undefined values MUST be returned as undefined with a reason, not zero or perfect confidence. D1 may be negative without a finite lower bound; D2 lies in [-1,1].

The two computations MUST use independent residual networks. A flow result MUST carry graph version, capacity policy, edge semantics, and provenance limitations. Standard max flow enforces edge capacity, not global independence of underlying observations. Shared evidence across edges or paths MAY require additional constraints or an explicitly different optimization plugin.

The discovery interface MUST NOT equate directional asymmetry with P(B|A), causal effect, or logical validity. SPEC-003 defines scoring details and comparative baselines.

## 10. Direct evidence and outcome accounting

For each candidate rule, maintain an exposure ledger separately from the graph:

| Field | Meaning |
|---|---|
| eligible_exposures | Instances meeting the antecedent and scope |
| positive_outcomes | Eligible instances with verified consequent |
| negative_outcomes | Eligible instances with verified incompatible consequent |
| unknown_outcomes | Eligible instances with unresolved consequent |
| excluded_instances | Instances outside scope, with exclusion reasons |

For binary resolved outcomes, a descriptive conditional frequency is positive_outcomes / (positive_outcomes + negative_outcomes), if the denominator is nonzero. Unknown outcomes and coverage MUST be reported alongside it. This frequency is not necessarily an unbiased population estimate.

Example: 100 observed A→B transitions, no reverse transitions, and 900 eligible A exposures with verified non-B outcomes may produce D1 = 1 on a graph with no other A-to-B paths, while the resolved conditional frequency is 0.10. The system MUST preserve both results and their disagreement as a residual.

## 11. Observational and validation SOS planes

The Observational SOS stores naturally occurring evidence. The Validation SOS stores outcomes of explicitly specified tests, including controlled imitation and transfer experiments. Both MAY share state definitions and observation storage but MUST preserve evidence kind and acquisition protocol.

A validation record MUST reference its experiment contract, selected cases, intervention or operation, comparator where applicable, measured outcome, and deviations. Failed or inconclusive tests MUST remain addressable. Evidence obtained from a targeted experiment MUST NOT automatically be pooled with observational evidence as though both came from the same sampling process.

ARM-CIT MAY use graph residuals to select informative experiments. Experiment results MAY refine rule scope, challenge interpretations, or support new graph projections. They MUST NOT retroactively rewrite the original observation.

## 12. Delta ingestion and CDE governance

Three delta classes are recognized:

| Delta | Effect |
|---|---|
| Observation Delta | Append a new observation or correction |
| Interpretation Delta | Add or supersede a semantic mapping |
| Structural Delta | Change definitions, perspectives, edges, or projection policy |

Structural changes MUST be versioned and auditable. A delta contract MUST identify the base snapshot, affected objects, preconditions, proposed change, evidence references, evaluator references, residuals, and rollback or compensation procedure.

```text
function ingest(event, perspective, base_snapshot):
    observation = ledger.append_idempotent(event)
    proposals = digital_mapper.propose(observation, perspective)
    if evaluation_policy.requires_review(proposals):
        proposals += evaluator.propose(observation, proposals)
    decision = governance.check(proposals, base_snapshot)
    interpretation_store.append(decision.records)
    if decision.authorizes_projection:
        delta = projector.derive(decision, base_snapshot)
        candidate = apply_to_copy(base_snapshot, delta)
        assert conformance_checks(candidate)
        commit_if_base_unchanged(candidate)
    else:
        residual_queue.add(decision.residuals)
    return observation.id, decision
```

This is conceptual pseudocode. A stale base MUST cause re-evaluation or conflict resolution. Failed commits MUST NOT leave partial graph mutations. Rollback MUST restore the prior graph projection without erasing subsequently acquired observations. Dependent rule scores MUST be marked stale when relevant evidence or graph policy changes.

## 13. LLM-assisted in-situ evaluation

LLM evaluation MAY be invoked for novel states, ambiguous semantics, conflicting evidence, hidden perspectives, or high-impact structural changes. It SHOULD be on demand rather than mandatory for every event.

An LLM judgment MUST be stored as a versioned interpretation proposal, with model identifier, prompt or policy version, input evidence references, rationale summary, uncertainty, and proposed residuals. LLM-generated claims MUST NOT be counted as independent observations. Agreement among multiple LLMs MUST NOT be assumed to establish independent evidence.

A disagreement between SI and LLM evaluation SHOULD trigger localization or review rather than unconditional averaging. No evaluator may suppress an observation merely because it conflicts with an existing rule. SPEC-007 defines the detailed evaluation contract.

## 14. Minimum service interfaces

| Interface | Required behavior |
|---|---|
| append_observation(event) | Idempotent ingestion and provenance registration |
| propose_interpretation(obs, perspective) | Return typed proposals and residuals |
| commit_delta(delta, base_version) | Atomic versioned graph update or explicit rejection |
| get_snapshot(perspective, version) | Return immutable logical projection |
| trace_edge(edge, snapshot) | Resolve eligible observation and interpretation references |
| query_paths(source, target, policy) | Return typed paths and eligibility limitations |
| discover_direction(source, target, snapshot) | Return directional flow and scoring inputs |
| get_rule_exposures(rule, scope) | Return direct outcome accounting and coverage |
| register_validation(result, contract) | Register tested evidence with protocol provenance |
| invalidate_dependents(change) | Mark affected rule scores and contracts for review |

An implementation MAY use relational tables, property graphs, or other storage engines. Storage choice MUST NOT alter normative evidence semantics.

## 15. Bottom-up worked example

Consider a synthetic scheduling domain with states A (high stop density), B (successful route consolidation), and C (adequate vehicle capacity). The initial graph contains 12 A→B events and 3 B→A events, with no alternative paths. D1 is 0.75 and D2 is 0.60. Neither is a success probability.

The exposure ledger separately records 12 positive, 8 negative, and 5 unknown outcomes among 25 eligible A instances. Resolved success frequency is 12/20 = 0.60, with 80% outcome coverage. The numerical equality to D2 is coincidental.

A new observation indicates failed consolidation under insufficient capacity. An LLM proposes capacity as a missing perspective. The proposal does not establish a new rule. The system retains the observation, creates a candidate perspective, recomputes eligible graph projections, and records the scope residual.

ARM-CIT then proposes matched scheduling simulations varying capacity while holding other inputs fixed. Results enter Validation SOS with experiment provenance. The candidate A∧C⇒B may be supported, revised, or rejected. Simulation success alone does not establish real-world performance. All numbers in this example are constructed for explanation.

## 16. Conformance test matrix

| ID | Fixture or operation | Required result |
|---|---|---|
| CT-002-01 | Ingest identical event twice | One eligible observation; unchanged count |
| CT-002-02 | Same ID, conflicting payload | Explicit conflict; no silent overwrite |
| CT-002-03 | Missing outcome | Unknown, not negative |
| CT-002-04 | A→B and B→A | Separate edges and provenance |
| CT-002-05 | Two events in one episode | Event and independence-group counts differ |
| CT-002-06 | Same event in two perspectives | Shared provenance remains traceable |
| CT-002-07 | Path joins incompatible episodes | Discovery only, not validated trajectory |
| CT-002-08 | Mixed edge semantic types | Reject traversal unless composition policy permits |
| CT-002-09 | Add pure circulation | No artificial increase in net flow from circulation |
| CT-002-10 | Reverse residual-network arc | No observed edge created |
| CT-002-11 | F+ = F− = 0 | Both directional scores undefined |
| CT-002-12 | High flow with direct counterexamples | Preserve both; expose residual |
| CT-002-13 | LLM contradicts raw event | Observation retained; judgment separately stored |
| CT-002-14 | Structural update with stale base | Reject or explicitly rebase and revalidate |
| CT-002-15 | Rollback graph delta | Prior projection restored; ledger retained |
| CT-002-16 | Change state definition | Dependent scores marked stale |
| CT-002-17 | Failed controlled transfer | Failure retained in Validation SOS |
| CT-002-18 | Rebuild same snapshot from ledger | Equivalent nodes, edges, counts and provenance |

These tests are proposed requirements, not executed results. Test fixtures SHOULD include expected serialized outputs and deterministic graph construction policies before runtime integration.

## 17. MVP boundary and open residuals

The minimum implementation SHOULD support one typed observational graph, one validation plane, immutable logical snapshots, unique event counting, direct outcome accounting, two directional max-flow computations, and one perspective refinement operation. LLM evaluation MAY initially be represented by a recorded human or mock evaluator to test interface conformance without claiming model performance.

Open residuals include dependence-aware flow capacity, temporal path constraints, perspective discovery without overfitting, selective observation bias, causal identification, efficient incremental recomputation, cross-plane evidence weighting, and evaluator cost-benefit governance. These are research tasks, not prerequisites for a small deterministic MVP. Any unsupported capability MUST be declared explicitly.

## 18. Related documents and relay

- [GRMI-003 — Transfer SOS versus Rule SOS](../papers/GRMI-003-Transfer-SOS-versus-Rule-SOS.md)
- [GRMI-005 — Directional Flow and Vote-Based Rule Discovery](../papers/GRMI-005-Directional-Flow-and-Vote-Based-Rule-Discovery.md)
- [GRMI-010 — LLM-Assisted Delta Scoring and Rule Graph Evolution](../papers/GRMI-010-LLM-Assisted-Delta-Scoring-and-Rule-Graph-Evolution.md)
- [SPEC-001 — Digital Inference and Transfer Kernel](SPEC-001-Digital-Inference-and-Transfer-Kernel.md)
- [SPEC-003 — Directional Flow and Vote Scoring](SPEC-003-Directional-Flow-and-Vote-Scoring.md)
- [SPEC-004 — Growing Rule Confidence Contract](SPEC-004-Growing-Rule-Confidence-Contract.md)
- [SPEC-005 — Controlled Imitation and Transfer Experiment](SPEC-005-Controlled-Imitation-and-Transfer-Experiment.md)
- [SPEC-007 — LLM-Assisted Delta Evaluation](SPEC-007-LLM-Assisted-Delta-Evaluation.md)
- [SPEC-008 — Growing Intelligence Lifecycle and Relay](SPEC-008-Growing-Intelligence-Lifecycle-and-Relay.md)
- [EX-003 — Bidirectional Max Flow Rule Discovery](../examples/EX-003-Bidirectional-Max-Flow-Rule-Discovery.md)
- [EX-007 — LLM-Assisted Calling Graph Delta Governance](../examples/EX-007-LLM-Assisted-Calling-Graph-Delta-Governance.md)

The planned repository links may not resolve until the corresponding artifacts are generated. Schema field names are proposed and require cross-SPEC conformance review before implementation.

---

**Preserve the event. Type the evidence. Trace the path. Localize the residual. Govern the graph.**

*From using mature intelligence to cultivating growing intelligence.*
