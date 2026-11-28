# GRMI-005 — Directional Flow and Vote-Based Rule Discovery

**Growing Rule and Method Intelligence (GRMI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-11-28  
**Status:** Research proposal; candidate algorithms and illustrative examples, not experimentally validated  
**License:** Apache-2.0

## Abstract

A growing Rule SOS can accumulate directed transitions between states in a Calling Graph, with event counts serving as an initial measure of edge capacity. This paper proposes using the difference between maximum flows in opposite directions to discover candidate rules and characterize directional evidence. The original proposal is deliberately preserved: compare the maximum flow from A to B with that from B to A, normalize their difference by the forward flow, and use the resulting score to prioritize candidate rules, including provisional rules that may benefit from controlled utilization and further learning. However, directional asymmetry is neither conditional probability nor causal validity. Aggregation, hidden perspectives, evidence dependence, missing outcomes, temporal incompatibility, and semantic ambiguity can all produce misleading results. We therefore place directional flow inside a typed Confidence Scoring Tree, preserve raw evidence, and connect discovery to controlled imitation and transfer, LLM-assisted delta evaluation, and CDE-governed structural evolution. The proposed research program treats maximum flow as a replaceable discovery plugin rather than a universal rule validator.

**Keywords:** Rule SOS, Calling Graph, maximum flow, directional evidence, Vote, provisional intelligence, residual localization, controlled transfer, structural evolution.

## 1. Motivation: discovering rules before they mature

A conventional rule engine usually starts with rules that have already been expressed. GRMI asks how such rules are born, how they become usable, and how they continue to mature. A system that waits for complete knowledge may lose opportunities to learn through practice. Conversely, a system that treats every apparent regularity as a reliable rule may accumulate costly errors.

The initial SI proposal is simple: let observed state transitions accumulate in a directed Calling Graph. If evidence supports movement from A toward B much more strongly than movement from B toward A, the asymmetry may be useful for discovering a candidate directional rule.

The simplicity of this proposal is an advantage. It gives an explicit digital starting point for a difficult research problem without requiring a complete theory of rule learning. Its limitations are equally important: the graph must not be mistaken for the world, and a flow score must not be mistaken for proof.

## 2. Rule SOS as an evolving evidence graph

Let a graph snapshot be G = (V, E, c), where V contains typed state definitions, E contains directed relations, and c(e) is a nonnegative capacity associated with an edge. A bidirectional relation is represented by two independently measured directed edges.

An incoming event should preserve at least:

```yaml
event_id: E-001
subject_id: S-001
source_state: A
operation_or_relation: observed_transition
target_state: B
context_id: C-001
observation_time: recorded_timestamp
provenance_id: P-001
outcome_status: observed
```

This is an illustrative interface, not a finalized schema. A state may represent a predicate, a condition, or a structured object description. Its meaning, perspective, granularity, and version must be explicit. Temporal succession, causal intervention, logical implication, and semantic association must not be silently pooled into one edge type.

For a first MVP, capacity is the number of distinct eligible events assigned to an edge. Later variants may use reliability weights or time decay, but weighted capacity must be labeled as such and must not be reported as an event count.

The raw event ledger is distinct from the derived graph. A graph edge is an interpretation and aggregation of evidence, not a replacement for that evidence.

## 3. The original bidirectional maximum-flow proposal

For distinct states A and B in a fixed eligible graph snapshot, define:

- F+ = MaxFlow(G, A, B)
- F− = MaxFlow(G, B, A)

The two optimization problems are solved independently using the same original capacities. Residual arcs introduced by a maximum-flow solver are computational devices, not observed reverse transitions.

The original directional score is:

$$D_1(A,B)=\frac{F_+-F_-}{F_+},\qquad F_+>0.$$

When forward flow dominates, D1 is positive. Equal positive flows give zero. Reverse dominance gives a negative value; the score is unbounded below and bounded above by one. When F+ is zero, D1 is undefined. A missing forward path is not a numerical confidence of zero.

The original intuition is that a strong directional imbalance can identify a candidate A → B rule. A high threshold may prioritize a qualified candidate; an intermediate threshold may identify a growing provisional candidate. In GRMI, these are discovery thresholds only. Qualification for actual use additionally requires a confidence contract, applicable scope, counterevidence review, and risk controls.

A bounded companion metric is:

$$D_2(A,B)=\frac{F_+-F_-}{F_++F_-},\qquad F_++F_->0.$$

D2 lies in [-1,1] and changes sign when A and B are exchanged. Both metrics lose information about absolute support. Always retain F+, F−, graph version, capacity semantics, and evidence coverage alongside the ratio. Neither metric is a calibrated probability.

## 4. Maximum flow, paths, and loops

For source s and sink t, standard maximum flow maximizes net flow leaving s subject to edge capacity constraints and flow conservation at intermediate nodes. Integral capacities admit an integral optimum. A feasible flow can be decomposed into source-to-sink paths and circulations. Circulations can be removed without reducing net source-to-sink flow.

This gives a precise interpretation of the original observation that loops should not contribute to directional Vote. A circulation does not create additional net flow. However, the presence of cycles can still affect available routes and graph connectivity. Removing every edge that belongs to a cycle would therefore be incorrect.

Maximum flow measures capacity under a graph model. It does not count all possible paths, and it does not necessarily count independent real-world episodes. Shared bottlenecks limit flow; shared evidence identities may impose additional constraints not represented by ordinary edge capacities.

## 5. Bottom-up numerical example

Consider the following hypothetical directed graph. All capacities are illustrative event counts.

| Edge | Capacity |
|---|---:|
| A → X | 6 |
| X → B | 4 |
| A → Y | 5 |
| Y → B | 5 |
| B → A | 2 |

The forward maximum flow is 9: four units through X and five through Y. The cut consisting of X → B and Y → B has capacity 9, confirming optimality. Reverse maximum flow is 2, using B → A.

Therefore:

- D1 = (9 − 2)/9 = 0.7778.
- D2 = (9 − 2)/11 = 0.6364.

The result suggests directional asymmetry in the selected graph. It does not establish that 77.78% of A events lead to B. The paths may join events from different subjects or contexts; the denominator of eligible A exposures is not represented by the flow value.

![Directional flow and vote-based rule discovery](../figures/Fig-005-Bidirectional-Max-Flow-and-Vote-Based-Rule-Discovery.png)

*Figure 5 (planned). Forward and reverse flows, bottlenecks, directional scores, and the boundary between discovery and validation.*

## 6. Why reverse flow is not counterevidence

For a candidate rule A → B, a directly relevant counterexample is an eligible occurrence of A followed by a failure of B within the defined outcome window. An occurrence of B followed by A is not generally such a counterexample.

For example, suppose 100 eligible A episodes produce B and 900 do not. Suppose there are no observed B → A transitions. In a graph containing only these direct positive transitions, F+ = 100 and F− = 0, so D1 = 1. Yet the empirical conditional frequency is 100/1000 = 0.10.

Conversely, a reversible process may have high flow in both directions while both directional transition rules are reliable in their respective contexts. Directional symmetry is not evidence that neither rule is useful.

The system must separately record eligible exposures, positive outcomes, negative outcomes, and unresolved outcomes. Unknown outcomes must not be treated as negative outcomes by default. If outcome ascertainment is incomplete, report coverage and investigate missingness before interpreting conditional frequencies.

## 7. Structural residuals in Rule SOS

| Residual | Failure mechanism | Candidate response |
|---|---|---|
| Directionality | Reverse transitions mistaken for failures | Separate reverse flow from direct counterevidence |
| Independence | Repeated reports or derived events inflate support | Deduplicate and track provenance groups |
| Context | Different regimes are pooled | Partition by relevant perspectives |
| Path integrity | Incompatible episodes are stitched together | Require compatible subject, time and relation contracts |
| Granularity | State definitions are too broad or narrow | Split or merge state definitions under CDE |
| Temporal evolution | Old and new regimes are mixed | Version snapshots and compare time windows |
| Causal attribution | Confounding or selection produces association | Controlled intervention where feasible |
| Sampling | Missing failures or biased observation | Track eligible exposures and ascertainment |

A residual is not necessarily an error to discard. It can be an address for further learning. The goal is to localize the reason a candidate rule remains uncertain rather than merely lower its total score.

### 7.1 Path compatibility

Suppose one subject supplies A → X and another supplies X → B. A graph can support an A-to-B flow even when no subject has undergone the complete sequence. This may be useful for proposing a compositional hypothesis, but it is not evidence of an observed complete trajectory.

A conservative implementation can construct separate graphs by context and episode, or restrict the analysis to explicitly compatible trajectories. More general provenance-aware path packing may require a different optimization model. Ordinary maximum flow on aggregated capacities does not enforce arbitrary cross-edge evidence constraints.

## 8. Multi-perspective refinement

Consider 200 fully observed A episodes, divided equally by a candidate context C. In C, 95 of 100 produce B; outside C, 45 of 100 produce B. The pooled conditional frequency is 0.70, while the two strata have frequencies 0.95 and 0.45.

This suggests testing a refined rule A AND C → B. It does not prove C is causal. C may be a proxy, a selection variable, or a consequence of another process. The refined rule also covers fewer episodes than the original rule.

A growing Rule SOS should therefore preserve both the parent candidate and its child hypotheses, including their coverage, evidence, complexity, and validation status. A CDE structural delta may introduce a new perspective, split a state, change an edge type, or add a contextual exception. Every change should be traceable and reversible where practical.

Searching many perspectives can produce spurious high scores. Candidate selection and final evaluation should use separate evidence where feasible, with appropriate controls for repeated testing.

## 9. Directional flow inside a Confidence Scoring Tree

A candidate evaluation tree may contain the following branches:

```text
Rule Evaluation
├── Directional Evidence
│   ├── Forward and reverse flow
│   ├── Directional asymmetry
│   └── Bottleneck and path diagnostics
├── Direct Outcome Evidence
│   ├── Eligible exposures and observed outcomes
│   ├── Counterexamples
│   └── Missing outcome coverage
├── Evidence Integrity
│   ├── Provenance and dependence
│   └── Path and temporal compatibility
├── Applicability
│   ├── Perspective and scope
│   └── Context stability
├── Independent Validation
└── Residuals and Proposed Tests
```

The tree is a typed evaluation structure, not necessarily a weighted average. An invalid path or a prohibited risk can be a hard gate rather than a small numerical penalty. Missing evidence remains explicitly unknown. If an aggregate score is introduced, its purpose, scale, weights, calibration, and sensitivity must be documented.

Epistemic confidence, transfer confidence, utilization readiness, and maturity status remain distinct. A promising discovery score can justify a low-cost experiment without justifying deployment.

## 10. Candidate algorithm

```text
DISCOVER(A, B, scope, snapshot):
    require A != B
    G = build_eligible_graph(snapshot, scope)
    verify_capacity_and_relation_contracts(G)
    Fplus  = max_flow(copy(G), A, B)
    Fminus = max_flow(copy(G), B, A)
    D1 = (Fplus - Fminus) / Fplus if Fplus > 0 else UNKNOWN
    D2 = (Fplus - Fminus) / (Fplus + Fminus)
         if Fplus + Fminus > 0 else UNKNOWN
    outcomes = query_direct_outcomes(A, B, scope, snapshot)
    residuals = inspect_provenance_context_paths(G, outcomes)
    evaluation = build_typed_scoring_tree(Fplus, Fminus,
                    D1, D2, outcomes, residuals)
    return candidate_with_evidence_and_scope(evaluation)
```

A separate governance procedure determines whether to archive, investigate, provisionally utilize, or reject the candidate. No directional threshold alone grants operational authorization.

A reference implementation can use Edmonds–Karp, whose worst-case running time is O(|V||E|²) per flow query. Two directional queries have the same asymptotic order. Larger graphs may use other solvers, scoped subgraphs, cached snapshots, or on-demand recomputation. Incremental flow maintenance is an optional research direction, not a required MVP capability.

## 11. Active evidence acquisition through controlled transfer

Passive observation may never resolve the most important residual. IBMT offers another route: choose a target state from a State Family Tree, apply a controlled operation, and directly observe the result.

For the candidate A AND C → B, the system might select comparable instances of A with and without C, where meaningful and safe. If C is manipulable, a controlled intervention can be considered. Otherwise, matched comparisons or simulations may provide limited evidence with explicit assumptions.

The active learning loop is:

```text
Observational Rule SOS
    → Candidate directional rule
    → Localized residual
    → Controlled imitation / transfer proposal
    → Governed execution and outcome observation
    → Validation SOS
    → Rule refinement, promotion, suspension or retirement
```

Experiments must retain failures and inconclusive outcomes. Simulation evidence must not silently become real-world evidence. An experiment that rejects a candidate can be as valuable as one that supports it. Active evidence acquisition means arranging informative observations, not manufacturing favorable votes.

## 12. LLM-assisted delta evaluation and graph growth

A new event can reveal that the existing graph lacks a suitable state, perspective, or relation type. LLM evaluation can be invoked at ingestion, rather than only after rule extraction, to propose semantic interpretations, identify potential duplication, suggest hidden conditions, or challenge path compatibility.

The LLM judgment is an annotation or structural proposal. It does not rewrite the raw event, establish independence, or count as an additional observed event. An unexpected observation must remain available even if it conflicts with the model's prior knowledge.

CDE governs proposed structural changes. A candidate split can be evaluated on a derived snapshot, compared against the original graph, and accepted or reversed with provenance preserved. On-demand invocation is preferable to unconditional LLM evaluation when deterministic checks are sufficient.

Disagreement between flow evidence and LLM judgment is itself a possible residual. It should trigger investigation rather than automatic averaging or veto.

## 13. Provisional utilization and method learning

A candidate rule can enter DGML-IFL as a provisional method ingredient. Its contract should specify scope, evidence status, uncertainty, permitted operations, risk budget, stopping conditions, and the downstream validation unit.

For an MVP, three lifecycle decisions are sufficient: investigate only, authorize a bounded reversible trial, or withhold use. Later versions can introduce promotion, splitting, suspension, retirement, and relay.

The competitive value of early utilization depends on actual costs and outcomes, not on the directional score alone. A low-risk trial may generate useful evidence; an irreversible action may be inappropriate even for a high-scoring candidate. The downstream execution and validation units can actively help the upstream rule-discovery unit mature its knowledge.

## 14. Validation roadmap

All examples above are constructed illustrations. No benchmark result is claimed.

| Lab | Design | Primary measurements |
|---|---|---|
| Flow correctness | Small graphs with known cuts, reverse edges and circulations | Exact flow values and invariants |
| Direction versus frequency | Vary positive outcomes, failures and reverse transitions independently | Ranking error and false discoveries |
| Provenance stress | Duplicate reports and incompatible trajectories | Inflation and invalid path rates |
| Perspective refinement | Generate mixed contexts with known outcome mechanisms | Held-out accuracy, coverage and complexity |
| Active maturation | Compare passive observation, random probes and residual-guided probes | Evidence cost, time to reliable decision, error |
| LLM delta governance | Compare deterministic-only, post-hoc LLM and ingestion-time LLM evaluation | Semantic errors, retained anomalies, latency and cost |

Baselines should include direct conditional frequency with uncertainty intervals, smoothed frequency, association-rule support/confidence/lift, direct-edge asymmetry, and bounded path-based scores. Causal claims require separate identification assumptions and suitable causal baselines. Evaluate on held-out episodes or time windows rather than randomly splitting correlated edges.

## 15. Testable hypotheses and falsification

**H5-A — Directional discovery.** Flow asymmetry improves candidate retrieval over direct-edge asymmetry when relevant multi-step relations are valid. Reject or narrow the hypothesis if held-out retrieval does not improve under comparable cost.

**H5-B — Provenance governance.** Compatibility constraints reduce false compositional candidates. Reject or revise if error reduction is absent or coverage loss makes the method unsuitable for its intended task.

**H5-C — Residual-guided refinement.** Perspective-aware diagnostics improve held-out rule evaluation compared with pooled flow scoring. Reject if apparent gains disappear outside the discovery sample.

**H5-D — Active maturation.** Residual-guided controlled transfer reduces the cost of obtaining decision-relevant evidence compared with random or passive acquisition. Reject if total cost, error, or risk is worse under matched budgets.

**H5-E — In-situ evaluation.** LLM-assisted delta governance improves graph semantic quality without suppressing valid anomalies. Reject if it introduces systematic bias, loses counterevidence, or costs more than the measured benefit.

These local hypothesis identifiers are provisional and should be mapped into the repository-wide claims registry.

## 16. Engineering invariants and open research boundaries

1. Preserve original evidence and its provenance.
2. Keep observed reverse edges distinct from solver residual arcs.
3. Never count circulation as additional net source-to-sink evidence.
4. Never interpret directional flow as probability or causal proof without independent justification.
5. Preserve direct failures, missing outcomes, and eligible exposure counts separately.
6. Do not equate aggregate path capacity with independent episode count.
7. Keep graph versions, perspective definitions, and capacity units explicit.
8. Separate discovery thresholds from utilization authorization.
9. Treat LLM evaluations as fallible judgments, not observations.
10. Retain falsified candidates and structural residuals for learning and audit.

Open questions include the choice of capacity semantics, provenance-constrained flow formulations, comparability across graph sizes and time windows, efficient incremental computation, calibration of discovery rankings, and the trade-off between perspective refinement and generalization.

The mathematical maximum-flow problem is established; its proposed interpretation as a directional rule-discovery mechanism is the research contribution under investigation. No claim of novelty relative to the complete rule-learning literature is made without a dedicated literature review.

## 17. Related work and relay

Established starting points for comparison include Ford and Fulkerson, *Maximal Flow Through a Network* (1956); Edmonds and Karp, *Theoretical Improvements in Algorithmic Efficiency for Network Flow Problems* (1972); Agrawal, Imieliński and Swami, *Mining Association Rules Between Sets of Items in Large Databases* (1993); and Pearl, *Causality*, second edition (2009). These are background references, not evidence validating GRMI. A systematic related-work review remains planned.

Internal research connections:

- [GRMI-003 — Transfer SOS versus Rule SOS](GRMI-003-Transfer-SOS-versus-Rule-SOS.md)
- [GRMI-004 — The Competitive Value of Provisional Intelligence](GRMI-004-The-Competitive-Value-of-Provisional-Intelligence.md)
- [GRMI-006 — Confidence Scoring Trees for Growing Rules](GRMI-006-Confidence-Scoring-Trees-for-Growing-Rules.md)
- [GRMI-008 — Active Rule Maturation](GRMI-008-Active-Rule-Maturation-through-Controlled-Imitation-and-Transfer.md)
- [SPEC-003 — Directional Flow and Vote Scoring](../specs/SPEC-003-Directional-Flow-and-Vote-Scoring.md)
- [EX-003 — Bidirectional Max-Flow Rule Discovery](../examples/EX-003-Bidirectional-Max-Flow-Rule-Discovery.md)
- [EX-004 — Hidden Perspectives and Rule Refinement](../examples/EX-004-Hidden-Perspectives-and-Rule-Refinement.md)

Future relay targets include WE-SIO for SOS representation, BM-ODWEI for directional weak evidence, SIF for scoring integration, CDE for structural evolution, IBMT for controlled transfer, and DGML-IFL for method learning. Companion files and figures not yet produced are planned links.

## 18. Conclusion

Bidirectional maximum flow offers a simple, explicit digital entry point into the difficult problem of growing rule discovery. Its strongest potential is not to certify rules automatically, but to identify directional evidence, expose structural bottlenecks, and guide the next question or controlled experiment.

The deeper GRMI objective is to transform passive evidence accumulation into a governed intelligence maturation process. Directional discovery proposes; the Scoring Tree localizes uncertainty; controlled transfer obtains new evidence; CDE governs structural evolution; and the learning ecosystem preserves both successes and failures.

**Use directional flow to discover where intelligence may exist. Use independent evidence to determine where it holds. Use controlled practice to help it grow.**
