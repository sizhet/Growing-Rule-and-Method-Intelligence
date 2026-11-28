# SPEC-003 — Directional Flow and Vote Scoring

**Research program:** Growing Rule and Method Intelligence (GRMI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Proposed specification; implementation and conformance testing pending  
**License:** Apache-2.0

## 1. Purpose

This specification defines a replaceable directional-flow discovery plugin for Rule SOS. It preserves the original proposal of comparing maximum flows in opposite directions through an Event Count Calling Graph, while separating directional evidence from direct support, counterevidence, causal identification, and utilization readiness.

The plugin is intended to discover promising rule candidates, localize structural residuals, and prioritize validation. It MUST NOT independently certify a rule as true or authorize its execution.

Normative terms MUST, SHOULD, and MAY describe requirements of a future conforming implementation, not capabilities already implemented.

## 2. Dependencies and scope

- [SPEC-001 — Digital Inference and Transfer Kernel](SPEC-001-Digital-Inference-and-Transfer-Kernel.md): typed states and applicability.
- [SPEC-002 — Rule SOS and Evidence Calling Graph](SPEC-002-Rule-SOS-and-Evidence-Calling-Graph.md): observations, interpretations, graph snapshots and provenance.
- [GRMI-005 — Directional Flow and Vote-Based Rule Discovery](../papers/GRMI-005-Directional-Flow-and-Vote-Based-Rule-Discovery.md): research rationale.
- [SPEC-004 — Growing Rule Confidence Contract](SPEC-004-Growing-Rule-Confidence-Contract.md): downstream confidence and utilization governance.

The plugin consumes a read-only graph snapshot. Structural changes MUST be proposed through the CDE governance interface, not performed by the scoring function.

## 3. Query contract

A query identifies two distinct states A and B and a comparable evidence scope. State identity MUST include definition version and perspective. Both directions MUST use the same snapshot, population, time window, capacity policy, edge eligibility policy and units.

Illustrative logical schema (field names are provisional pending cross-SPEC reconciliation):

```yaml
query_id: Q-001
snapshot_id: G-042
source: {state_id: A, definition_version: 1}
target: {state_id: B, definition_version: 1}
perspective_id: P-01
scope_id: S-01
window: {start: '2026-01-01', end_exclusive: '2026-02-01'}
evidence_plane: observational
capacity_policy: unique_transition_count_v1
path_policy: aggregate_discovery_v1
minimum_total_flow: 10
minimum_forward_flow: 5
provisional_threshold: 0.4
candidate_threshold: 0.8
score_variant: D1
```

Thresholds shown here are illustrative, not validated defaults. Missing policy identifiers, incompatible state versions, or A = B MUST produce an invalid-query result.

## 4. Evidence graph projection

Let G = (V,E,c) be a directed capacitated multigraph or an equivalent directed graph with explicitly aggregated parallel edges. Each eligible edge represents a typed observed transition or an approved interpretation of one.

The projection MUST:

1. Resolve states against the requested definition versions.
2. Filter observations by scope, perspective, time window and evidence plane.
3. Preserve observation identifiers, interpretation identifiers and dependence-group identifiers.
4. Exclude unresolved or incompatible interpretations from the primary projection; report them separately.
5. Exclude self-loops from the flow computation while retaining their source observations.
6. Record all exclusions and the projection policy version.

Temporal succession, association, logical implication and causal effect MUST NOT be silently treated as interchangeable edge types. The MVP SHOULD use a single transition semantics per projection.

## 5. Capacity contract

For the initial MVP, c(u,v) is the number of distinct eligible transition records mapped to the directed edge u → v. Duplicate ingestion of the same transition MUST NOT increase capacity. A transition identity SHOULD include an observation identifier and transition index, so genuinely distinct transitions in one episode can be represented without treating them as independent episodes.

Capacities MUST be finite and nonnegative. Integer capacities are required for the count-based MVP. Weighted capacities MAY be explored later, but their units, weighting rules and calibration MUST be explicit. Counts and weighted scores MUST NOT be mixed within one comparison.

Distinct records are not necessarily independent evidence. Repeated observations from one subject, shared upstream sources and repeated transitions within one episode MUST remain traceable to dependence groups. Edge-level deduplication alone does not eliminate cross-edge reuse or dependence.

## 6. Bidirectional maximum flow

For a fixed projection, define:

$$F_+ = \operatorname{MaxFlow}(G,A,B),\qquad F_- = \operatorname{MaxFlow}(G,B,A).$$

Each optimization MUST start from the original capacities. The reverse calculation MUST NOT reuse the residual network left by the forward calculation.

For each directed edge e, feasible flow satisfies 0 ≤ f(e) ≤ c(e). At intermediate vertices, total incoming flow equals total outgoing flow. The objective is net source outflow, equivalently net sink inflow.

A conforming exact solver SHOULD return a feasible flow and a minimum-cut certificate of equal value. Edmonds–Karp or Dinic is acceptable for the MVP. Antiparallel original edges MUST remain distinguishable from residual reverse arcs.

### 6.1 Cycles and loops

Circulation around a directed cycle contributes zero net source-to-sink flow. A reported flow decomposition MUST remove pure circulations before presenting path contributions. This does not mean that all edges belonging to cycles should be deleted: such edges may participate in legitimate source-to-target paths.

A flow decomposition is not necessarily unique. The plugin MUST NOT interpret the number of decomposed paths as the number of independent observations.

### 6.2 Aggregate versus provenance-constrained flow

Aggregate flow can connect edges originating in incompatible subjects or episodes. It is a structural discovery signal, not proof of a realized Calling Path.

The MVP MUST label its output `aggregate_discovery`. A later provenance-constrained mode MAY use episode-specific graph layers, time-expanded graphs or explicit constrained optimization. Any such mode MUST document its feasible-path semantics and capacity-sharing constraints. Ordinary max flow does not automatically enforce arbitrary path-level provenance restrictions.

## 7. Directional Vote metrics

### 7.1 Original asymmetric metric

$$D_1=\frac{F_+-F_-}{F_+},\quad F_+>0.$$

D1 preserves the original research proposal. Its upper bound is 1, but its negative side is unbounded. When F+ = 0, D1 MUST be null, with reason `zero_forward_flow`. It MUST NOT be silently replaced with zero or clipped.

### 7.2 Symmetric alternative

$$D_2=\frac{F_+-F_-}{F_++F_-},\quad F_++F_->0.$$

D2 lies in [-1,1]. Swapping A and B negates D2. If both flows are zero, D2 MUST be null with reason `no_flow`.

### 7.3 Volume and interpretation

Report F+, F−, total flow T = F+ + F−, and net directional difference N = F+ − F− alongside both ratios. T is a flow-volume indicator, not an independent sample size. A high ratio based on one unit of flow MUST remain distinguishable from the same ratio based on thousands of units.

Neither D1 nor D2 is a calibrated probability. Reverse flow is directional evidence for B → A, not necessarily evidence of A → not-B. A zero reverse flow may reflect incomplete observation rather than a genuinely asymmetric process.

## 8. Candidate classification

A configurable policy MAY classify directional discovery results using minimum volume and two score thresholds. For a chosen score D and thresholds 0 ≤ t_low ≤ t_high ≤ 1:

```text
if query or projection invalid: INVALID
else if D is undefined: UNDEFINED
else if T < minimum_total_flow or F+ < minimum_forward_flow:
    INSUFFICIENT_FLOW
else if D >= t_high: DIRECTIONAL_CANDIDATE
else if D >= t_low: GROWING_DIRECTIONAL_CANDIDATE
else: BELOW_DIRECTIONAL_THRESHOLD
```

These are discovery labels only. A growing directional candidate MAY be relayed to the confidence evaluator with explicit residuals. Even the highest label MUST NOT be interpreted as a validated rule or as permission to execute it. Thresholds MUST be versioned and evaluated against held-out data. Changing a threshold MUST NOT rewrite raw evidence.

## 9. Direct Vote and exposure ledger

Directional flow SHOULD be accompanied by direct outcome evidence from eligible exposures to A, using a specified observation horizon and outcome definition.

| Field | Meaning |
|---|---|
| n_pos | A exposures with observed B |
| n_neg | A exposures with observed not-B under a complete outcome check |
| n_unknown | A exposures with unresolved, censored or missing outcome |

The categories MUST be mutually exclusive for a given exposure contract. Missing B is not automatically observed not-B. The empirical complete-case rate is n_pos/(n_pos+n_neg), undefined if the denominator is zero. Report missingness and exposure coverage separately. Complete-case estimates may be biased by informative missingness.

A smoothed baseline MAY use (n_pos+alpha)/(n_pos+n_neg+alpha+beta), with positive, documented prior parameters. This is a statistical baseline under stated assumptions, not causal identification. Confidence intervals or effective sample size estimates MUST account for dependence where applicable.

## 10. Worked example

Consider an illustrative aggregate projection with capacities:

| Edge | Capacity |
|---|---:|
| A → B | 30 |
| A → X | 50 |
| X → B | 40 |
| B → A | 10 |
| B → Y | 20 |
| Y → A | 10 |

The forward flow is 30 + min(50,40) = 70. The reverse flow is 10 + min(20,10) = 20. Therefore D1 = 50/70 ≈ 0.714286 and D2 = 50/90 ≈ 0.555556. The forward cut separating {A,X} from {B,Y} has capacity 70; the reverse cut separating {B,Y} from {A,X} has capacity 20.

Under the illustrative D1 thresholds in Section 3, this is a growing directional candidate, not a mature rule. Under D2 the classification happens to be the same, but thresholds need not transfer between metrics.

Now consider a separate synthetic example with F+ = 100 and F− = 0. Both ratios equal 1. If the exposure ledger contains 100 positive and 900 negative outcomes, the direct complete-case rate is 0.10. The discrepancy is not a mathematical contradiction: the measures answer different questions. It is a residual requiring investigation before utilization.

![Bidirectional maximum flow and vote-based rule discovery](../figures/Fig-005-Bidirectional-Max-Flow-and-Vote-Based-Rule-Discovery.png)

## 11. Multi-perspective scoring and localization

The plugin SHOULD support repeated queries over context-specific graph projections, such as operating conditions, subject classes, time periods and state granularity. A parent score MUST NOT be assumed to equal the arithmetic mean of child scores. Max flow is nonlinear in capacities, and overlapping perspectives may reuse evidence.

A candidate refinement A AND C → B MUST define C independently of the observed outcome where prospective use is intended. Outcome-derived partitions can leak the answer. Candidate partitions SHOULD be assessed on held-out episodes and against minimum coverage and complexity requirements.

Residuals SHOULD include:

- directional-flow versus direct-outcome disagreement;
- low evidence volume or unresolved exposure coverage;
- incompatible Calling Paths or dependence-group concentration;
- instability across perspectives or time windows;
- possible confounding, hidden conditions or state-definition mismatch.

A minimum cut MAY identify a bottleneck in the graph representation. It MUST NOT be described as a causal bottleneck without independent evidence.

## 12. Confidence Scoring Tree integration

Directional flow is a typed leaf or subtree of the broader rule evaluation structure. Its output SHOULD be accompanied by direct support, counterevidence, evidence coverage, provenance quality, scope stability, path integrity and validation status.

```yaml
branch: directional_flow
score_kind: directional_asymmetry
score_variant: D1
value: 0.7142857143
forward_flow: 70
reverse_flow: 20
flow_unit: transition_count
status: GROWING_DIRECTIONAL_CANDIDATE
probability_calibrated: false
validation_status: unvalidated
snapshot_id: G-042
residuals: [path_provenance_unverified]
```

A scoring tree MUST NOT average incompatible score types without an explicit transformation and aggregation contract. Unknown values MUST remain distinguishable from zero. Hard safety and applicability gates MUST NOT be compensated for by a high directional score.

## 13. Service interfaces and algorithm

Candidate interfaces:

```text
project_graph(snapshot, query) -> Projection | Error
compute_flow(projection, source, target) -> FlowCertificate
score_directional_pair(projection, query) -> DirectionalScore
read_exposure_votes(snapshot, query) -> ExposureSummary
localize_residuals(score, votes, context_scores) -> ResidualSet
relay_candidate(score, residuals) -> CandidateProposal
```

Reference pseudocode:

```python
def evaluate(snapshot, query):
    validate_query(snapshot, query)
    g = project_graph(snapshot, query)
    forward = compute_flow(g, query.source, query.target)
    reverse = compute_flow(g, query.target, query.source)
    verify_certificate(g, forward)
    verify_certificate(g, reverse)
    fp, fm = forward.value, reverse.value
    d1 = (fp - fm) / fp if fp > 0 else None
    d2 = (fp - fm) / (fp + fm) if fp + fm > 0 else None
    votes = read_exposure_votes(snapshot, query)
    result = build_typed_result(query, g, fp, fm, d1, d2)
    result.label = classify(result, query.policy)
    result.residuals = localize_residuals(result, votes, [])
    return result
```

The result MUST include snapshot and policy identifiers, solver status, flow values, undefined reasons, evidence references, exclusions, and residuals. Approximate or timed-out solutions MUST be labeled separately and MUST NOT be presented as exact maxima. If certified bounds are available, they MAY be returned for provisional prioritization.

## 14. Delta governance and active maturation

An incoming observation may change capacities, state mapping, edge semantics or scope. The system MUST retain the raw observation independently of LLM interpretation. LLM-assisted evaluation MAY propose a new perspective, identify a suspect transition or recommend a controlled transfer experiment. It MUST NOT fabricate observations or silently edit capacity counts.

A CDE-approved structural change produces a new graph version. Cached flow results MUST be invalidated when their dependencies change. Incremental flow computation MAY be used if equivalent to a fresh exact computation under the same projection. Rollback MUST restore the prior graph interpretation and invalidate dependent scores without erasing newly acquired raw observations.

Residual-driven experiment proposals SHOULD identify the competing hypotheses, target state, controlled operation, measurement horizon, risk budget and stopping rule. Results enter Validation SOS as new evidence, not as synthetic votes inferred from the original graph. See [SPEC-005](SPEC-005-Controlled-Imitation-and-Transfer-Experiment.md) and [SPEC-007](SPEC-007-LLM-Assisted-Delta-Evaluation.md).

## 15. Conformance tests

All tests below are planned fixtures, not executed results.

| ID | Input or condition | Required behavior |
|---|---|---|
| CT-01 | Worked graph in Section 10 | F+=70, F−=20; ratios within declared numeric tolerance |
| CT-02 | Swap source and target | Swap flows; negate D2 |
| CT-03 | Both flows zero | Both ratios null; no candidate promotion |
| CT-04 | F+=0, F−=5 | D1 null; D2=-1 |
| CT-05 | F+=1, F−=10 | D1=-9; no clipping |
| CT-06 | Add disconnected cycle | Flow values unchanged |
| CT-07 | Add self-loop | Flow values unchanged; provenance retained |
| CT-08 | Duplicate transition ingestion | Capacity unchanged |
| CT-09 | Negative or nonfinite capacity | Reject projection |
| CT-10 | Incompatible context edges | Exclude according to policy and report exclusion |
| CT-11 | Cross-episode stitched path | Label aggregate discovery; no realized-path claim |
| CT-12 | Missing outcome | Count unknown, not negative |
| CT-13 | F+=1, F−=0 below volume floor | Insufficient flow despite score 1 |
| CT-14 | High flow ratio, low direct rate | Emit evaluation residual; no automatic maturity |
| CT-15 | A equals B | Reject query |
| CT-16 | Snapshot changes | Invalidate dependent cached scores |
| CT-17 | Solver timeout | No exact-score claim without certificate |
| CT-18 | Reverse computation after forward | Same result as independent reverse solve |
| CT-19 | LLM proposes unsupported observation | Reject evidence insertion; retain proposal as interpretation |
| CT-20 | Threshold exactly equals score | Apply inclusive threshold consistently |

## 16. Bottom-up validation roadmap

Begin with a small directed graph library, immutable snapshot fixtures, exact flow solver and deterministic score outputs. Execute conformance tests before introducing LLM evaluation or active experiments.

Compare directional metrics with direct transition counts, complete-case conditional frequencies, smoothed rates and bounded path-based heuristics. Use synthetic generators with known directional patterns, confounding, missing outcomes, duplicated episodes and temporal drift. Split data by episode or subject rather than randomly splitting dependent edges. Include a held-out real dataset only when provenance and outcome definitions are adequate.

Measure candidate precision and recall against a defined reference, ranking quality, residual localization accuracy, computation cost, robustness to duplication and context shifts, and downstream validation cost. Do not claim causal-rule discovery performance from a transition-only reference. Use equal resource budgets and report negative results.

The central hypothesis is that directional graph structure can add useful discovery information beyond direct counts in some sparse or indirect-evidence settings. A finding of no incremental benefit, excessive false positives or unacceptable computational cost is a valid falsification outcome.

## 17. Open residuals and relay

Open research includes provenance-constrained flow, shared evidence budgets across paths, context-specific capacity learning, exposure bias, dynamic graph maintenance, threshold calibration, Boolean-compositional CCC and learning the evaluation method itself. These are not mandatory MVP capabilities.

Relay targets: [EX-003](../examples/EX-003-Bidirectional-Max-Flow-Rule-Discovery.md), [EX-004](../examples/EX-004-Hidden-Perspectives-and-Rule-Refinement.md), [EXT-003](../extensions/EXT-003-LLM-Assisted-Scoring-and-Structural-Evaluation.md), and [Validation Roadmap](../research/VALIDATION-ROADMAP.md). Planned companion links may not yet resolve in the development repository.

## 18. Closing principle

**Discover direction through flow. Preserve the distinction between votes and evidence. Localize disagreement. Validate before promotion.**

From using mature intelligence to cultivating growing intelligence.
