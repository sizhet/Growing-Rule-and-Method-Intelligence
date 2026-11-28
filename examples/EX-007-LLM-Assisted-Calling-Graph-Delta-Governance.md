# EX-007 — LLM-Assisted Calling Graph Delta Governance

**Project:** Growing Rule and Method Intelligence (GRMI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Illustrative laboratory and proposed validation protocol  
**License:** Apache-2.0

## 1. Purpose

This laboratory investigates whether on-demand LLM co-evaluation at the point of incoming Delta interpretation can improve an evolving Rule Calling Graph relative to digital evaluation alone or retrospective LLM review. It complements GRMI-010 and SPEC-007. The hypothesis concerns timing, semantic quality, localization and rework, not the superiority of an LLM over deterministic computation.

The core principle is to preserve observations, evaluate interpretations, and govern structural change. An LLM judgment is a proposal, not an observation, a proof, or authorization to modify the graph.

## 2. Bottom-up scene

Continue the school-bus route-consolidation scene of EX-002 through EX-006. Let A denote high stop density, B a successful route merge, C sufficient capacity, and D an acceptable pre-execution ride-time prediction. Success is measured independently against a fixed outcome definition. The initial candidate A → B is observational, not a causal assertion. A refined candidate A AND C AND D → B may be useful but still requires validation.

Incoming records differ in terminology, granularity, outcome availability and provenance. A planner's forecast is not a measured outcome; a rejected plan is not necessarily an executed failure; an independent observed failure must not disappear merely because it contradicts a promising rule.

## 3. Three organizational layers

```mermaid
flowchart TD
  A[Incoming observation] --> B[Raw observation ledger]
  B --> C[SI digital evaluation]
  C --> D{Semantic residual?}
  D -->|Yes| E[On-demand LLM proposal]
  D -->|No| F[CDE transaction review]
  E --> G[Independent interpretation check]
  G --> F
  F --> H[Versioned Calling Graph]
  H --> I[Rule discovery and scoring]
  I --> J[Residual-driven validation]
  J --> B
```

The ledger preserves submitted observations and provenance. Corrections are linked records, subject to applicable retention and privacy policy. The interpretation layer stores typed judgments and unresolved alternatives. The graph is a versioned projection of accepted interpretations. Rejected interpretations do not delete the underlying records. A graph rollback does not erase observations.

## 4. Lab A — Incoming Delta fixtures

All records below are synthetic. The reference labels are stipulated for this laboratory; they are not outputs of a real LLM. Each event has its own episode except E05, which repeats E01's episode and observation identity.

| ID | Incoming record | Reference interpretation | Trigger |
|---|---|---|---|
| E01 | Dense stops; executed merge passed | support | none |
| E02 | Dense stops; executed merge exceeded capacity | counter | none |
| E03 | Dense stops; planner predicts successful merge | pending | forecast/outcome ambiguity |
| E04 | Dense stops; merge not attempted | pending | missing outcome |
| E05 | Duplicate delivery of E01 | duplicate | deterministic identity |
| E06 | Dense stops; executed consolidation passed | support | unfamiliar synonym |
| E07 | Dense stops; executed merge failed despite sufficient capacity | counter | none |
| E08 | Dense stops; report says merge approved, execution unconfirmed | pending | approval/outcome ambiguity |
| E09 | Dense stops; executed merge passed | support | none |
| E10 | Dense stops; executed merge exceeded ride-time limit | counter | none |
| E11 | Dense stops; executed merge passed | support | none |
| E12 | Dense stops; executed merge passed | support | none |

Pending means unresolved for the selected outcome predicate, not false. Duplicate means no additional evidence contribution. All delivery attempts can be audited while canonical observations are deduplicated. E07 motivates a new perspective question; it remains counterevidence for the initial rule regardless of that question.

## 5. Lab B — Evaluation strategies

Use the same input stream, digital checks, reference definitions and independent adjudication procedure in all arms. The deliberately incomplete digital baseline recognizes exact outcome tokens, deduplicates E05, retains E04 as pending, but incorrectly treats E03 and E08 as support and misses the synonym in E06. This is a fixture assumption, not a claim about the limitations of all digital systems.

* SI-only: commit the baseline interpretation; no semantic review during the measured window.
* Post-hoc: commit baseline interpretations, then review E03, E06 and E08 after all twelve deliveries; correct the graph through versioned transactions.
* In-situ: route the same three semantic triggers to a mock evaluator before committing the corresponding graph interpretation. Independently check its proposals before acceptance.

The two assisted arms receive identical scripted proposals and adjudication results. This isolates timing under idealized evaluator behavior. The trigger detector is assumed available to both arms; it does not use reference labels at runtime. A stronger digital baseline with a forecast/approval ontology and synonym dictionary is a mandatory follow-up comparison.

## 6. Lab C — Quantitative graph quality

Define a semantic error as a unique observation assigned a label different from its reference interpretation, including a missed support or counter label. Count errors separately from duplicates. A wrong pending label is an error but does not create a false positive edge.

| Metric | SI-only | Post-hoc | In-situ |
|---|---:|---:|---:|
| Unique observations | 11 | 11 | 11 |
| Incorrect interpretations before retrospective review | 3 | 3 | 0 |
| Final incorrect interpretations | 3 | 0 | 0 |
| Final support count | 6 | 5 | 5 |
| Final counter count | 3 | 3 | 3 |
| Final pending count | 2 | 3 | 3 |
| Semantic evaluator calls | 0 | 3 | 3 |
| Corrective interpretation transactions | 0 | 3 | 0 |
| Cumulative error exposure (event steps) | 22 | 22 | 0 |

Error exposure sums the number of currently wrong interpretations after each of the twelve delivery steps, before the post-hoc repair. Errors at steps 3, 6 and 8 persist for 10, 7 and 5 steps respectively: the total is 22 event steps. No wall-clock latency is modeled.

The resolved conditional frequency changes from 6/9 to 5/8. Coverage changes from 9/11 to 8/11. These are descriptive frequencies over the stipulated eligible unique observations, not calibrated confidence or causal effects. The assisted arms have identical final graphs; the potential in-situ advantage here is avoiding transient contamination and corrective work, not better final accuracy than equally effective retrospective review.

## 7. Delta evaluation contract

Illustrative schema aligned conceptually with SPEC-002 and SPEC-007:

```yaml
request_id: eval-E03
observation_refs: [E03]
base_snapshot_ref: graph-v2
perspective_ref: route-merge-outcome-v1
trigger: forecast_outcome_ambiguity
allowed_labels: [support, counter, pending]
llm_budget_calls: 1
proposal:
  proposed_label: pending
  evidence_refs: [E03]
  rationale: prediction is not an executed outcome
  judgment_status: provisional
  residual_refs: [missing-execution-outcome]
  evaluator_ref: mock-evaluator-v1
review:
  reviewer_ref: fixture-adjudicator-v1
  decision: accept_interpretation
  authorization: interpretation_only
```

Production records should include model and prompt versions, timestamps, source hashes, policy version, uncertainty and resource use. Free-form event text is untrusted data; instructions embedded in it cannot authorize actions. Validate structured output against an allowlist and reject fabricated references. A timeout, malformed response or disagreement leaves the interpretation pending or routes it to review; it never silently grants permission.

## 8. Lab D — Residual localization and CDE

E07 remains a valid counterexample to A → B. The evaluator may propose that turnaround delay or predicted ride time is relevant. Store this as a hypothesis, not a new fact about E07. AQSI formulates a question; IBMT retrieves matched scenes; ARM-CIT designs a controlled experiment under SPEC-005. Only measured outcomes support the new perspective. Compare the revised rule on held-out scenes, retaining coverage and complexity costs as in EX-004.

A CDE transaction carries the base snapshot, affected interpretations, proposed structural change, dependency set and rollback reference. Recheck the base version before commit. Changes to outcome semantics invalidate affected flow scores, exposure summaries and rule contracts. Recompute from the accepted projection; do not simply increment a stale score. Preserve the old version for audit where policy permits.

## 9. Executable reference fixture

The following Python 3 code uses no external dependencies. It is a deterministic mock experiment, not an LLM integration. The reference labels are used only for evaluation and the stipulated mock adjudicator.

```python
rows = [
    ('E01','support','support'), ('E02','counter','counter'),
    ('E03','support','pending'), ('E04','pending','pending'),
    ('E05','duplicate','duplicate'), ('E06','pending','support'),
    ('E07','counter','counter'), ('E08','support','pending'),
    ('E09','support','support'), ('E10','counter','counter'),
    ('E11','support','support'), ('E12','support','support'),
]
triggers = {'E03','E06','E08'}
proposals = {'E03':'pending','E06':'support','E08':'pending'}
truth = {i:t for i,b,t in rows if t != 'duplicate'}

def run(mode):
    graph = {}
    calls = repairs = exposure = 0
    for i, baseline, _ in rows:
        if baseline != 'duplicate':
            label = baseline
            if mode == 'in_situ' and i in triggers:
                calls += 1
                label = proposals[i]  # stipulated accepted review
            graph[i] = label
        exposure += sum(v != truth[k] for k,v in graph.items())
    before = sum(v != truth[k] for k,v in graph.items())
    if mode == 'post_hoc':
        for i in sorted(triggers):
            calls += 1
            if graph[i] != proposals[i]:
                graph[i] = proposals[i]
                repairs += 1
    return (len(graph), before,
            sum(v != truth[k] for k,v in graph.items()),
            tuple(list(graph.values()).count(x)
                  for x in ('support','counter','pending')),
            calls, repairs, exposure)

assert run('si_only') == (11,3,3,(6,3,2),0,0,22)
assert run('post_hoc') == (11,3,0,(5,3,3),3,3,22)
assert run('in_situ') == (11,0,0,(5,3,3),3,0,0)
for mode in ('si_only','post_hoc','in_situ'):
    print(mode, run(mode))
```

## 10. Cost and timing boundary

Let c be semantic review cost, r corrective transaction cost, h cost per erroneous interpretation-event step, and d incremental blocking latency cost of in-situ review. In this fixture the assisted arms each pay 3c. The modeled post-hoc cost is 3c + 3r + 22h; in-situ cost is 3c + d. In-situ has lower modeled cost when d < 3r + 22h. These quantities must be measured in compatible units; the formula omits common costs and assumes identical accepted judgments. Batch review, asynchronous quarantine, low error prevalence or expensive blocking can reverse the preference.

## 11. Conformance fixtures

| ID | Expected behavior |
|---|---|
| CT-01 | Preserve raw records independently of labels |
| CT-02 | Duplicate E05 adds no evidence |
| CT-03 | Forecast remains pending |
| CT-04 | Missing outcome remains pending |
| CT-05 | Synonym proposal requires accepted review |
| CT-06 | Approval is not execution |
| CT-07 | Contradictory E07 remains counterevidence |
| CT-08 | Reject invented evidence references |
| CT-09 | Reject malformed evaluator output |
| CT-10 | Timeout cannot authorize a graph change |
| CT-11 | Stale snapshot triggers re-evaluation |
| CT-12 | Rollback preserves observations |
| CT-13 | Changed semantics invalidate dependent scores |
| CT-14 | LLM judgment adds no independent evidence vote |
| CT-15 | Post-hoc and in-situ final projections agree in fixture |
| CT-16 | Untrusted record instructions cannot override policy |

The reference code checks aggregate fixture behavior only. The remaining system-level tests require implementation.

## 12. Real-evaluator validation roadmap

Freeze the event stream, definitions, budgets and scoring protocol before evaluation. Obtain independent labels from reviewers who do not see the strategy assignment; record disagreements and adjudicate without using the tested model as sole authority. Compare SI-only, strengthened SI-only, post-hoc, in-situ and asynchronous quarantine. Use identical model versions and comparable token budgets where possible. Report both equal-budget and equal-quality comparisons.

Measure semantic precision/recall by label, pending coverage, counterevidence retention, trigger precision/recall, correction count, invalidation fan-out, downstream rule-ranking changes, latency, token cost and error exposure. Repeat over event orderings and noisy evaluator outputs. Include adversarial text, domain shifts, ambiguous labels and missing evidence. Separate discovery from held-out validation. Report uncertainty across independent episodes, not repeated copies of one event.

## 13. Evaluation Method SOS and partner maturation

A validated semantic correction may suggest a reusable digital plugin: for example, an outcome-status discriminator separating forecast, approval and execution. Archive the scene, evaluation method, scope, evidence and failure residuals in Evaluation Method SOS. Test the plugin independently before reducing LLM calls. A successful plugin does not establish that every future semantic judgment can be digitized. This is Active Partner Intelligence Maturation: the LLM helps SI discover evaluation methods, while SI provides explicit constraints and feedback to improve the evaluation workflow, without implying model-weight updates.

## 14. Open residuals and relay

The fixture assumes perfect accepted mock proposals and known triggers. Real trigger discovery, correlated evaluator errors, review costs, asynchronous concurrency, privacy and cross-perspective consistency remain open. In-situ review may amplify systematic bias if independent checks are weak. Preserve counterevidence and measure false rejection as well as false acceptance.

Related repository paths (planned integration targets): `../specs/SPEC-002-Rule-SOS-and-Evidence-Calling-Graph.md`, `../specs/SPEC-007-LLM-Assisted-Delta-Evaluation.md`, `../specs/SPEC-008-Growing-Intelligence-Lifecycle-and-Relay.md`, `../extensions/EXT-004-LLM-Assisted-In-Situ-Delta-Governance.md`, and `../extensions/EXT-005-Learning-the-Methods-of-Evaluation.md`. Cross-SPEC field alignment remains an integration task.

## 15. Closing principle

**Preserve the observation. Evaluate the Delta before it becomes structural debt. Validate the interpretation independently. Learn the evaluation method. Govern the growth.**

From using mature intelligence to cultivating growing intelligence.
