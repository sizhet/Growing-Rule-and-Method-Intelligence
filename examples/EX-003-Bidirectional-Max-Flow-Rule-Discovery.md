# EX-003 — Bidirectional Max-Flow Rule Discovery

**Project:** Growing Rule and Method Intelligence (GRMI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Proposed reproducible lab; synthetic fixtures  
**License:** Apache-2.0

## 1. Purpose

This example operationalizes the directional flow and Vote mechanism of GRMI-005 and SPEC-003. It investigates whether asymmetric connectivity in a typed Rule SOS Calling Graph can help discover promising rules before their evidence is mature.

The central distinction is that a directional flow score measures an aspect of graph structure, not the probability that a rule is true. The discovery plugin must preserve this distinction throughout scoring, relay, and validation.

## 2. Learning objectives

- Construct a directed, capacity-weighted evidence graph from a fixed snapshot.
- Compute forward and reverse maximum flows independently.
- Compare the original asymmetric Vote score with a symmetric alternative.
- Identify growing directional candidates under explicit thresholds.
- Distinguish reverse flow, counterevidence, missing outcomes, and repeated evidence.
- Relay promising candidates and localized residuals to independent validation.

## 3. Lab A — Canonical directional flow fixture

Let A denote high stop density and B denote successful route consolidation. X and Y are intermediate graph states. For this synthetic graph, capacities are event counts; the intermediate paths are discovery connections, not established causal chains.

| From | To | Capacity |
|---|---|---:|
| A | X | 50 |
| X | B | 40 |
| A | B | 30 |
| B | Y | 20 |
| Y | A | 10 |
| B | A | 10 |

```mermaid
flowchart LR
 A -->|50| X
 X -->|40| B
 A -->|30| B
 B -->|20| Y
 Y -->|10| A
 B -->|10| A
```

The forward flow is 30 on the direct edge plus 40 through X. The cut separating B and Y from A and X has capacity 70, establishing optimality. The reverse flow is 10 directly plus 10 through Y. The cut separating A and X from B and Y has capacity 20, establishing optimality.

Therefore F+ = 70 and F− = 20. Both computations use the same original graph snapshot and fresh residual networks. Residual-network reverse arcs are algorithmic bookkeeping, not observed reverse events.

## 4. Two directional Vote scores

The original proposal is retained:

$$D_1=(F_+-F_-)/F_+,$$

provided F+ > 0. For Lab A, D1 = 50/70 = 0.714286.

The optional symmetric alternative is:

$$D_2=(F_+-F_-)/(F_++F_-),$$

provided F+ + F− > 0. For Lab A, D2 = 50/90 = 0.555556.

D1 is bounded above by one but has no finite lower bound. D2 lies in [-1,1] and changes sign when the direction is reversed. Neither is a calibrated probability. Thresholds for one metric MUST NOT be reused for the other without an explicit mapping or calibration.

## 5. Dual-threshold candidate discovery

For illustration only, use D1 with a minimum discovery threshold of 0.60 and a strong-direction threshold of 0.85. These are not utilization or maturity thresholds.

| Condition | Discovery classification |
|---|---|
| Undefined score | INSUFFICIENT_DIRECTIONAL_EVIDENCE |
| D1 < 0.60 | BELOW_DISCOVERY_THRESHOLD |
| 0.60 ≤ D1 < 0.85 | GROWING_DIRECTIONAL_CANDIDATE |
| D1 ≥ 0.85 | STRONG_DIRECTIONAL_CANDIDATE |

Lab A is a growing directional candidate. A strong directional candidate is still a candidate, not a mature rule. SPEC-004 governs subsequent confidence and utilization decisions.

## 6. Lab B — Directional score is not conditional frequency

Consider an independent synthetic exposure ledger with 1,000 eligible instances of A, 100 observed B outcomes, 900 observed non-B outcomes, and no unknown outcomes. Construct a graph with capacity 100 on A→B and no reverse edge.

F+ = 100, F− = 0, D1 = D2 = 1. Yet the resolved conditional frequency is 100/1,000 = 0.10.

The 900 failures are genuine counterevidence to a universal implication A→B under the stated scope. The absence of B→A edges is not evidence that these failures do not exist. Reverse flow represents a different directional relation, not logical negation.

A second fixture with only one positive exposure and no reverse edge also scores 1. It has radically different evidence volume. A scoring tree must retain volume, coverage, independence, direct outcomes and uncertainty as distinct branches.

## 7. Lab C — Hidden perspective localization

Consider 100 eligible high-density route instances, grouped by vehicle capacity.

| Perspective | Success | Failure | Unknown | Total |
|---|---:|---:|---:|---:|
| Sufficient capacity | 54 | 6 | 0 | 60 |
| Insufficient capacity | 0 | 30 | 10 | 40 |
| Total | 54 | 36 | 10 | 100 |

The pooled resolved success frequency is 54/90 = 0.60, with outcome coverage 90/100 = 0.90. Within sufficient capacity it is 54/60 = 0.90; within insufficient capacity it is 0/30 = 0, with coverage 30/40 = 0.75.

If the discovery graph contains only the 54 successful A→B transitions and no reverse transitions, D1 is one in the pooled graph and in the sufficient-capacity projection. In the insufficient-capacity projection both flows are zero and D1 is undefined. The graph score alone does not reveal the full difference between these groups.

A refined candidate is A AND sufficient capacity → B. Its observed scope covers 60% of eligible instances. The six failures remain residuals. Capacity is a candidate condition, not an established causal explanation from these observational counts alone. EX-004 explores perspective refinement in greater depth.

## 8. Lab D — Path and evidence independence

Use a diamond graph A→X→B and A→Y→B, each edge with capacity 10. Ordinary max flow is 20. Suppose all four edges derive from the same ten episodes, each represented in both paths. The graph has ten distinct episode IDs, not twenty independent supporting episodes.

A provenance-aware diagnostic MUST report the overlap. Even distinct episode IDs may share a dependence group. An optional evidence-budgeted path optimization may constrain total allocated path flow per evidence group, but this is a different optimization problem and must be labeled separately. For the fixture, if each path allocation consumes the same shared budget of ten, their combined allocation cannot exceed ten.

Add a disconnected cycle U→V→U with capacity 1,000 per edge. Neither directional maximum flow changes. A connected circulation also cannot increase the net source-to-sink objective merely by circulating flow. Genuine additional source-to-sink paths, however, can change it.

## 9. Graph projection and query contract

The following illustrative contract references the SPEC-002 observation ledger and SPEC-003 scoring interface. Field names are proposed integration bindings, not a claim of implemented compatibility.

```yaml
query_id: ex003-a
snapshot_ref: synthetic-graph-a:v1
perspective_ref: route-consolidation:v1
source_state_ref: high-stop-density:v1
target_state_ref: successful-merge:v1
edge_semantics: observed_transition
capacity_policy: unique_observation_count_per_edge
path_policy: structural_reachability
score_policy:
  primary: D1
  secondary: D2
  discovery_min: 0.60
  strong_direction_min: 0.85
provenance_policy: report_shared_evidence_groups
```

A projection must use compatible state definitions, context, observation windows and edge semantics. Mixing logical implication, temporal succession and statistical association without an explicit composition policy is prohibited. A structural path is not automatically a provenance-compatible trajectory or a deductive proof.

## 10. Reference computation

The following Python 3 example uses only the standard library. It implements Edmonds–Karp for small fixtures, including antiparallel edges. It is a reference lab, not a production graph service.

```python
from collections import defaultdict, deque


def max_flow(edges, source, sink):
    if source == sink:
        raise ValueError('source and sink must differ')
    residual = defaultdict(lambda: defaultdict(int))
    for u, v, c in edges:
        if not isinstance(c, int) or c < 0:
            raise ValueError('nonnegative integer capacity required')
        if u == v:
            continue
        residual[u][v] += c
        residual[v][u] += 0
    residual[source]
    residual[sink]
    total = 0
    while True:
        parent = {source: None}
        queue = deque([source])
        while queue and sink not in parent:
            u = queue.popleft()
            for v, c in residual[u].items():
                if c > 0 and v not in parent:
                    parent[v] = u
                    queue.append(v)
        if sink not in parent:
            return total
        v = sink
        bottleneck = None
        while v != source:
            u = parent[v]
            c = residual[u][v]
            bottleneck = c if bottleneck is None else min(bottleneck, c)
            v = u
        v = sink
        while v != source:
            u = parent[v]
            residual[u][v] -= bottleneck
            residual[v][u] += bottleneck
            v = u
        total += bottleneck


def directional_scores(edges, a, b):
    edges = list(edges)
    f = max_flow(edges, a, b)
    r = max_flow(edges, b, a)
    return {
        'forward': f, 'reverse': r,
        'D1': (f-r)/f if f else None,
        'D2': (f-r)/(f+r) if f+r else None,
    }


edges = [('A','X',50), ('X','B',40), ('A','B',30),
         ('B','Y',20), ('Y','A',10), ('B','A',10)]
result = directional_scores(edges, 'A', 'B')
assert (result['forward'], result['reverse']) == (70, 20)
assert abs(result['D1'] - 5/7) < 1e-12
assert abs(result['D2'] - 5/9) < 1e-12
assert directional_scores([], 'A', 'B')['D1'] is None
assert directional_scores([('B','A',5)], 'A', 'B')['D2'] == -1
assert directional_scores(edges + [('U','V',1000),
    ('V','U',1000)], 'A', 'B') == result
print(result)
```

The reference implementation does not perform provenance deduplication, semantic projection, or path-level evidence-budget constraints. Those are upstream or additional plugin responsibilities. Parallel capacities may be summed only after the selected capacity policy has been enforced.

## 11. Scoring Tree integration

A directional discovery result should be relayed as a typed branch rather than as a final confidence score.

```yaml
candidate_ref: rule-ex003-a:v1
status: GROWING_DIRECTIONAL_CANDIDATE
snapshot_ref: synthetic-graph-a:v1
scores:
  directional_flow:
    forward: 70
    reverse: 20
    D1: 0.7142857143
    D2: 0.5555555556
    semantics: directional_asymmetry
  direct_support: null
  counterevidence: null
  independence: null
  scope_coverage: null
  validation: null
residuals:
  - missing_eligible_exposure_ledger
  - unverified_path_semantics
  - unknown_evidence_independence
utilization_authorized: false
next_action: acquire_direct_outcome_evidence
```

Null means unavailable, not zero. A high flow score must not compensate for failed hard gates. LLM-assisted evaluation may propose missing perspectives or suspect duplicate evidence, but such judgments do not become event counts.

## 12. ARM-CIT relay

The candidate may be passed to AQSI and the controlled experiment planner. A useful question is whether sufficient vehicle capacity and route-duration constraints explain failures under high stop density. Select matched simulated route instances, vary one constraint at a time where feasible, and predefine success criteria. Record actual outcomes, including failures and unknowns, in Validation SOS and Transfer SOS with provenance.

The observational graph remains intact. CDE may commit a new scoped rule version after independent review. A failed experiment may lead to refinement, suspension or retirement rather than promotion. Simulation evidence remains scoped to the simulator and its assumptions.

## 13. Baseline comparison protocol

Compare direct conditional frequency, smoothed conditional frequency, direct edge-count asymmetry, bounded path-count scoring, D1 and D2. Add provenance-aware flow as an experimental variant. Use the same discovery budget, temporal split and eligible candidate universe. Tune thresholds on development data only; evaluate on held-out episodes grouped by dependence unit.

For synthetic datasets with known planted relations, report precision and recall at fixed candidate budgets, false discovery rate, ranking quality, runtime, and sensitivity to duplicate evidence and hidden perspectives. For observational data, evaluate held-out predictive utility and independently adjudicated candidate quality rather than claiming causal ground truth. Measure downstream validation cost per accepted candidate. No comparative advantage is assumed in advance.

## 14. Conformance fixtures

| ID | Test | Expected result |
|---|---|---|
| CT-003-01 | Lab A forward | 70 |
| CT-003-02 | Lab A reverse | 20 |
| CT-003-03 | Original score | 5/7 |
| CT-003-04 | Symmetric score | 5/9 |
| CT-003-05 | Exchange endpoints | D2 changes sign |
| CT-003-06 | Both flows zero | Both scores undefined |
| CT-003-07 | Reverse only | D1 undefined; D2 = -1 |
| CT-003-08 | Disconnected cycle | No score change |
| CT-003-09 | Negative capacity | Reject |
| CT-003-10 | Identical endpoints | Reject |
| CT-003-11 | Lab B | D1 = 1; frequency = 0.10 |
| CT-003-12 | Lab C | Scoped frequency = 0.90; six failures retained |
| CT-003-13 | Shared episode diamond | Flow 20; ten unique episodes; overlap flagged |
| CT-003-14 | Missing exposure ledger | No fabricated frequency |
| CT-003-15 | Strong directional score alone | No automatic maturity or authorization |
| CT-003-16 | Snapshot update | Dependent score marked stale |

These are expected conformance outcomes. The numerical reference code can be executed independently; full integration tests require the proposed graph and governance services.

## 15. Open residuals and relay

- When does multi-hop flow improve discovery over direct counts at equal validation cost?
- How should dependence groups and shared evidence budgets constrain path allocation?
- Which perspective projections are worth their computational and statistical complexity?
- Can evaluation methods learn scene-specific thresholds without overfitting?
- How should temporal drift invalidate graph scores and candidate rankings?
- Can LLM-assisted in-situ delta evaluation reduce semantic graph errors at acceptable cost?

Relay these questions to SPEC-004, SPEC-005, SPEC-007, EX-004 and EX-005. Related research directions include CDE, IBMT, DGML-IFL, AQSI and multi-plane evidence organization.

## 16. Repository navigation

- [GRMI-005 — Directional Flow and Vote-Based Rule Discovery](../papers/GRMI-005-Directional-Flow-and-Vote-Based-Rule-Discovery.md)
- [SPEC-002 — Rule SOS and Evidence Calling Graph](../specs/SPEC-002-Rule-SOS-and-Evidence-Calling-Graph.md)
- [SPEC-003 — Directional Flow and Vote Scoring](../specs/SPEC-003-Directional-Flow-and-Vote-Scoring.md)
- [SPEC-004 — Growing Rule Confidence Contract](../specs/SPEC-004-Growing-Rule-Confidence-Contract.md)
- [EX-004 — Hidden Perspectives and Rule Refinement](EX-004-Hidden-Perspectives-and-Rule-Refinement.md)

Links follow the planned repository layout and may remain unresolved until assembly.

## 17. Closing principle

> Discover direction through flow. Distinguish votes from evidence. Localize what the graph cannot explain. Validate before promotion.

**From using mature intelligence to cultivating growing intelligence.**
