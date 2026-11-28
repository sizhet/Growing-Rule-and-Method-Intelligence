# GRMI-006 — Confidence Scoring Trees for Growing Rules

**Subtitle:** Multi-Perspective Evaluation, Residual Localization, and Confidence-Governed Rule Evolution  
**Research program:** Growing Rule and Method Intelligence (GRMI), Research Repository 101  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-11-28  
**License:** Apache-2.0  
**Status:** Proposed research architecture; experimental validation pending

## Abstract

A growing rule is not merely a fixed proposition awaiting a more accurate confidence number. Its antecedent, consequent, scope, granularity, evidence organization, and validation requirements may themselves evolve. A scalar score can conceal the very deficiencies that should guide this evolution. This paper proposes a Confidence Scoring Tree (CST) as a multi-perspective evaluation and control structure for Growing Rule Intelligence. The tree combines directional flow, direct observations, counterevidence, evidence independence, contextual coverage, path integrity, temporal stability, and controlled validation. Large language models (LLMs) may contribute semantic judgments, structural critiques, and candidate perspectives, without being treated as independent empirical observations. Branch-level residuals guide active questioning, controlled imitation and transfer, and Constrained Delta Evolution (CDE). Separate epistemic confidence, transfer confidence, utilization readiness, and maturity status prevent premature certainty from being confused with legitimate provisional use. The architecture is specification-first: its scoring functions, aggregation policies, thresholds, and comparative advantages remain subject to explicit validation.

**Keywords:** Structural Intelligence, Scoring Tree, Rule SOS, weak evidence, residual localization, provisional intelligence, active learning, CDE, LLM-assisted evaluation.

## 1. From a confidence number to a growing evaluation structure

A conventional rule engine commonly receives a rule whose meaning is already established. A growing rule engine must additionally decide whether the rule is adequately defined, whether its evidence is reliable, and what should be learned next.

Consider a candidate rule `A → B`. A high observed association may conceal a hidden condition C, a common cause, an incorrectly merged state, or a change in the environment. Increasing the number of observations without resolving these issues may strengthen an incorrect interpretation.

The proposed CST therefore serves three functions:

1. **Evaluation:** characterize the current evidence and its limitations.
2. **Localization:** identify which dimensions prevent a stronger conclusion.
3. **Growth control:** recommend evidence acquisition, structural refinement, or controlled utilization.

The third function distinguishes a growth-oriented evaluator from a static ranking mechanism. A low score is not necessarily a reason to discard a rule; it may identify an inexpensive and valuable next experiment. Conversely, a high score is not permission to ignore a critical unresolved constraint.

![Multi-perspective rule refinement and confidence scoring](../figures/Fig-006-Multi-Perspective-Rule-Refinement-and-Confidence-Scoring.png)

*Figure 6. Proposed CST architecture: heterogeneous evidence branches, explicit residuals, decision gates, and feedback into rule and evaluator evolution. Figure asset planned for this release.*

## 2. The growing rule as an addressable object

A candidate rule is represented conceptually as

```text
R = <id, version, A, B, scope, semantics, E, CST, residuals, V, lifecycle>
```

Here A and B are typed predicates or state descriptions, E references evidence, and V records validation activities and outcomes. Semantics distinguishes strict deduction, observational association, predictive regularity, and causal hypothesis. These categories must not be silently interchanged.

The rule object is versioned because a refinement such as `A AND C → B` changes the claim, not merely its score. Evidence can be reused only when its applicability to the new claim is established. The parent rule and its contradictory evidence remain addressable.

A CST is likewise a versioned object. Its branch definitions, scoring functions, dependencies, weights, thresholds, and validation history must be recoverable. A rule score without the evaluator version is insufficient for reproducibility.

## 3. Four distinct evaluation outputs

| Output | Question answered | Required boundary |
|---|---|---|
| Epistemic confidence | How strongly does evidence support this claim within scope? | A heuristic score is not a probability unless calibrated. |
| Transfer confidence | How well might the claim or method apply to a target state? | Target context and source-to-target differences are explicit. |
| Utilization readiness | May this intelligence be used for a particular action? | Risk, reversibility, cost, authorization and stopping conditions matter. |
| Maturity status | What validation and governance milestones have been met? | Maturity is a lifecycle status, not a synonym for a high score. |

A rule can have moderate epistemic confidence but be ready for a low-cost sandbox trial. A highly supported rule can remain unsuitable for a high-consequence target outside its validated scope. Competitive pressure may change the decision threshold for a reversible trial; it does not change the truth of the proposition.

## 4. Candidate Scoring Tree architecture

```text
Rule evaluation
├── Observational evidence
│   ├── Directional flow and Vote
│   ├── Direct support and eligible opportunities
│   ├── Counterevidence
│   └── Evidence volume and independence
├── Structural adequacy
│   ├── State identity and granularity
│   ├── Context and perspective coverage
│   ├── Calling Path integrity
│   └── Alternative explanations
├── Robustness
│   ├── Temporal stability
│   ├── Cross-context performance
│   └── Sampling and selection limitations
├── Validation
│   ├── Controlled imitation / transfer
│   ├── Independent replication
│   └── Falsification and boundary tests
└── Utilization governance (separate decision output)
    ├── Target applicability
    ├── Risk and reversibility
    └── Cost, information value and stopping policy
```

LLM evaluation is a cross-cutting plugin rather than necessarily a single branch. It can propose a missing dimension, challenge a path interpretation, or help design a validation experiment. Its output is stored with its own provenance and epistemic type.

A tree is a useful presentation and aggregation structure, but evidence dependencies may form a graph. The same observation referenced by several branches must not become several independent votes. Shared evidence identifiers and dependency annotations are therefore essential.

## 5. Directional flow as one evidence branch

Following [GRMI-005](GRMI-005-Directional-Flow-and-Vote-Based-Rule-Discovery.md), let F+ be maximum flow from A to B and F− maximum flow from B to A on a specified evidence graph snapshot. The original directional Vote proposal is

$$D_1=(F_+-F_-)/F_+,\quad F_+>0.$$

A symmetric alternative is

$$D_2=(F_+-F_-)/(F_++F_-),\quad F_++F_->0.$$

D1 can be negative without a finite lower bound; D2 lies between −1 and 1. Undefined cases must be represented as such. Neither expression is a conditional probability or a causal estimate. Reverse flow is not the logical counterexample `A AND NOT B`.

Flow scores depend on graph construction, capacity definitions, context filters, and path compatibility. Aggregated paths can join observations from different subjects or incompatible circumstances. Cyclic circulation is not additional source-to-sink evidence. The evaluator must preserve the graph snapshot and distinguish graph-theoretic capacity from independently observed support.

For a nonnegative normalized ranking feature one may use `(D2+1)/2`, when defined. This transformation changes the scale, not the evidential meaning. Flow volume and direct observation counts remain separate features.

## 6. Direct evidence, missingness, and counterevidence

For eligible observations of A within a declared scope, record counts of confirmed B, confirmed not-B, and unresolved outcomes as n+, n−, and n?. The complete-case frequency is

$$p_{obs}=n_+/(n_++n_-),\quad n_++n_->0.$$

This is a descriptive frequency among resolved eligible cases. It may be biased by missing outcomes, selection, dependence, or measurement error. Report the unresolved fraction and the eligible denominator alongside it. If all eligible cases are enumerated and their outcomes are binary, simple worst-case bounds for the observed cohort are `n+ / N` and `(n+ + n?) / N`, where `N = n+ + n− + n?`. These are not population confidence intervals.

For example, 100 observed A-to-B transitions and zero reverse transitions can yield D1 = 1. If another 900 eligible A cases have confirmed not-B outcomes, the direct observed frequency is only 0.10. The difference is not a computational contradiction: the two measures answer different questions.

Counterevidence must remain visible even when a candidate rule is refined. Unknown outcomes must never be silently converted into failures or successes. Evidence quality checks should distinguish duplicate records, correlated observations, derived reports, and genuinely independent observations.

## 7. Typed branch scores and aggregation

Each branch returns a structured result rather than a bare number:

```yaml
branch_id: contextual_coverage
claim_version: R-001:v1
perspective: operating_environment
score: 0.60
score_type: heuristic_coverage
scale: [0, 1]
status: provisional
support_refs: [E-014, E-019]
missing_dimensions: [temperature_range]
residual_refs: [RES-003]
scorer_version: coverage-v1
```

The numbers and identifiers above are illustrative. A branch may abstain, return an interval, or report a categorical violation. An unknown score is not zero.

For compatible normalized heuristic branches, a candidate summary is

$$S_K=\frac{\sum_{i\in K}w_i s_i}{\sum_{i\in K}w_i},\qquad C_K=\frac{\sum_{i\in K}w_i}{\sum_{i\in I}w_i},$$

where I is the declared set of branches, K the evaluated subset, and weights are nonnegative with positive denominators. S_K summarizes known branches; C_K reports evaluated weight coverage. Neither is a probability. Missing critical branches can block promotion even if coverage is otherwise high.

For illustration, suppose the evaluated branches have weights 0.30, 0.25, 0.20 and scores 0.90, 0.80, 0.50. A validation branch of weight 0.25 remains unknown. The known-branch score is 0.57/0.75 = 0.76, with coverage 0.75. Reporting only 0.76 would hide the missing validation.

Weights are policy choices or learned parameters, not evidence. They require sensitivity analysis and versioning. Branches with different semantics should remain separate unless an explicit mapping and aggregation objective justify combination. Hard constraints are noncompensatory: a failed authorization or safety gate cannot be offset by a strong semantic score.

## 8. Residual-first evaluation and multi-perspective refinement

A residual is an addressable unresolved discrepancy, deficiency, or structural mismatch. It may concern a missing observation, a disputed interpretation, a hidden context variable, or a deficient evaluator.

Consider a synthetic cohort of 200 eligible cases:

| Perspective | Eligible cases | B observed | Observed frequency |
|---|---:|---:|---:|
| C present | 100 | 95 | 0.95 |
| C absent | 100 | 45 | 0.45 |
| Combined | 200 | 140 | 0.70 |

The aggregate frequency hides a substantial difference. A candidate refinement is `A AND C → B`. This is a predictive hypothesis, not proof that C causes B. The 0.45 subgroup remains an important residual rather than discarded data.

The refinement should be evaluated on held-out cases and, where feasible, controlled comparisons. Search over many perspectives creates multiple-testing and overfitting risks. Minimum support, complexity penalties, predeclared tests, and independent validation can constrain this search.

A candidate residual record contains its claim version, affected branch, evidence references, competing explanations, potential impact, proposed next action, estimated cost, and resolution status. Residual priority should reflect expected decision or information value, not simply `1 − score`.

## 9. LLM-assisted scoring and in-situ Delta evaluation

LLMs may provide semantic plausibility judgments, identify hidden conditions, suggest alternative explanations, and recommend new branches. Their greatest contribution may be discovering an omitted perspective rather than producing a numerical score.

The proposed architecture calls an LLM selectively when an incoming Event Delta has ambiguous identity, novel context, contradictory evidence, or a potentially inappropriate state granularity. The LLM can propose a merge, split, annotation, or new edge type. These proposals enter CDE governance; they do not overwrite the raw event.

Three layers are maintained:

- Raw event layer: immutable or append-only observations and provenance, subject to legitimate retention and correction policies.
- Interpretation layer: versioned SI and LLM judgments, hypotheses, uncertainty, and proposed structural changes.
- Governed graph layer: accepted, scoped node and edge interpretations with reversible updates where feasible.

A disagreement between digital scoring and LLM judgment is an Evaluation Residual. Numerical subtraction is meaningful only when the scales and evaluation objectives are aligned. Otherwise, compare the underlying claims and reasons. Agreement among several models does not establish independent empirical support.

An LLM may be wrong precisely when the system encounters novel evidence. Preserve anomalies rather than filtering them solely because they conflict with model expectations. Evaluation should be tested for anchoring, prompt sensitivity, correlated model errors, and leakage from expected outcomes.

## 10. Two-Ways CCC and compositional critique

A positive evaluation process can be paired with a counter-evaluation process that searches for contradictions, scope failures, and alternative explanations. The counter-process need not be a single CCC unit. A candidate extension is a Boolean-compositional expression over several typed CCC results, for example:

```text
block_promotion = failed_integrity OR failed_safety
                  OR (unresolved_scope AND high_consequence)
```

This expression concerns explicit decision predicates, not direct Boolean conversion of continuous weak evidence. Unknown is distinct from false; a missing safety result should trigger abstention under a fail-closed policy. The broader composition of positive and negative CCC structures is an open research direction described in [EXT-002](../extensions/EXT-002-Boolean-Compositional-Two-Ways-CCC.md).

## 11. Active validation and partner maturation

The CST should generate actionable questions. A weak context branch may request matched states that differ primarily in C. A path-integrity residual may request direct observation of A-to-B rather than another aggregated path. A transfer residual may request a small reversible trial in a target state.

Controlled imitation and transfer can transform some observational discovery problems into more tractable validation problems. The transformation requires meaningful interventions or comparisons, appropriate outcome measurement, and explicit assumptions. A simulation validates behavior in the simulation; it does not automatically validate real-world causality.

In the proposed Active Partner Intelligence Maturation (APIM) mechanism, a Transfer Brain Unit actively designs learning opportunities for the Rule SOS, while the Rule SOS identifies promising or uncertain regions for transfer. Both retain their own evidence contracts. Negative outcomes can refine or retire a rule rather than merely lowering a score.

See [GRMI-008](GRMI-008-Active-Rule-Maturation-through-Controlled-Imitation-and-Transfer.md) and [EXT-001](../extensions/EXT-001-Active-Partner-Intelligence-Maturation.md).

## 12. Confidence-governed lifecycle and CDE

A candidate lifecycle includes discovered, provisional, validated-within-scope, suspended, superseded, and retired states. Utilization authorization is a separate, context-specific decision. A rule can be provisionally authorized for a sandbox without being promoted to validated status.

CDE operations may add or remove a branch, refine a state definition, split a rule, revise an aggregation policy, or narrow its scope. Each operation records its parent version, preconditions, evidence, expected benefit, validation plan, and rollback or compensation strategy. Structural changes must not retroactively erase unfavorable evidence.

The following conceptual algorithm describes the loop:

```text
on_event(event, graph, rules):
    preserve_raw_event(event)
    delta = propose_typed_interpretation(event, graph)
    if ambiguity_or_novelty(delta):
        delta = attach_llm_critique(delta)
    graph = governed_commit_or_stage(graph, delta)
    for rule in affected_rules(graph, delta):
        branches = evaluate_typed_branches(rule, graph)
        residuals = localize(branches, rule)
        decision = apply_contextual_gates(rule, branches)
        if decision.permits_trial:
            schedule_bounded_validation(rule, decision.contract)
        propose_cde_changes(rule, residuals)
        archive_evaluation(rule, branches, residuals, decision)
```

This is a research interface, not an implemented algorithm. Scheduling does not imply automatic authorization. Validation results return as new evidence with independent provenance. Budget exhaustion, failed constraints, or lack of informative progress can terminate a learning episode.

## 13. Learning the evaluator itself

An Evaluation Method SOS can record the relationship between scene, evaluation method, resource cost, predicted residual, and independently verified outcome. The system may learn when a directional flow plugin is informative, when direct frequency suffices, and when an LLM critique or controlled experiment is worth its cost.

Evaluator learning must avoid circular validation. A scorer cannot establish its own reliability merely by agreeing with its previous outputs. Use held-out outcomes, independent adjudication, temporal splits, and versioned baselines. A successful semantic critique may eventually become a cheaper explicit digital plugin, but only after its applicability and failure modes are characterized.

This creates two distinct evolution loops: rule learning and evaluation-method learning. They exchange evidence without treating mutual agreement as proof.

## 14. Bottom-up validation roadmap

| Lab | Comparison | Primary measurements |
|---|---|---|
| Directional evidence | Flow-only vs direct frequency vs combined typed branches | Candidate precision/recall, ranking utility, false promotions |
| Hidden perspective | Scalar score vs residual-driven CST | Boundary recovery, held-out prediction, refinement complexity |
| Active maturation | Passive observation vs random trials vs targeted trials | Evidence acquisition cost, time to validated scope, error rate |
| Provisional utilization | Mature-only vs governed early use vs ungoverned use in simulation | Cumulative utility, loss, constraint violations, learning cost |
| LLM evaluation | Digital-only vs output-stage LLM vs in-situ LLM | Graph interpretation errors, anomaly retention, latency, cost |
| Evaluator evolution | Fixed evaluator vs versioned adaptive evaluator | Held-out performance, drift, calibration where applicable |

Use synthetic ground truth first, then controlled benchmark tasks. Predeclare eligibility, budgets, metrics, stopping conditions, and random seeds. Compare policies at matched resource budgets and report uncertainty across runs. Include adversarial cases such as duplicated events, incompatible paths, missing outcomes, and novel valid evidence rejected by a model.

No experimental results are claimed in this paper.

## 15. Testable hypotheses and failure conditions

- **H1 — Residual localization:** A typed CST identifies actionable rule deficiencies more accurately than a scalar-only evaluator at comparable cost. Failure: no improvement in independently adjudicated localization or downstream validation.
- **H2 — Active maturation:** Residual-guided trials reduce the cost of establishing validated scope relative to passive or random acquisition. Failure: equal or greater cost at comparable error and coverage.
- **H3 — Provisional governance:** Bounded early use improves cumulative utility under some declared competitive conditions without exceeding risk budgets. Failure: no such advantage in the tested regimes or unacceptable constraint violations.
- **H4 — In-situ LLM evaluation:** Selective Delta-level critique improves graph interpretation quality over output-only critique. Failure: gains disappear after cost adjustment or valid novel evidence is systematically suppressed.
- **H5 — Evaluator learning:** Versioned evaluation-method learning improves held-out decision quality or resource efficiency. Failure: apparent improvement is restricted to training cases or circular labels.

These hypotheses are conditional and falsifiable. A negative result can localize the boundary of a plugin or the entire architecture.

## 16. Engineering invariants

1. Preserve raw evidence and its provenance separately from interpretations.
2. Keep unknown, negative, and contradictory evidence distinct.
3. Do not equate directional flow, heuristic scores, or LLM judgments with calibrated probabilities.
4. Do not count shared evidence as independent support.
5. Keep rule semantics, scope, and version explicit.
6. Separate utilization readiness from epistemic confidence and maturity.
7. Enforce critical constraints independently of aggregate scores.
8. Preserve counterevidence across structural refinements.
9. Require independent validation for promotion under the declared contract.
10. Record evaluator versions, thresholds, costs, and structural changes.
11. Permit abstention, suspension, retirement, and rollback where feasible.
12. Treat evaluator evolution as a testable learning process, not automatic improvement.

## 17. Research interfaces and Relay

The CST is intended to reuse SIF scoring structures, WE-SIO object and SOS organization, CEVI semantic equivalence boundaries, CDE structural evolution, AQSI question generation, IBMT controlled transfer, and DGML-IFL method proposal and falsification. SP-READTI contributes the distinction between pre-confidence and decision timing. These are architectural relationships, not evidence of implemented interoperability.

Planned companion documents:

- [SPEC-004 — Growing Rule Confidence Contract](../specs/SPEC-004-Growing-Rule-Confidence-Contract.md)
- [SPEC-007 — LLM-Assisted Delta Evaluation](../specs/SPEC-007-LLM-Assisted-Delta-Evaluation.md)
- [EX-004 — Hidden Perspectives and Rule Refinement](../examples/EX-004-Hidden-Perspectives-and-Rule-Refinement.md)
- [EX-005 — Controlled Transfer for Active Rule Maturation](../examples/EX-005-Controlled-Transfer-for-Active-Rule-Maturation.md)
- [EXT-003 — LLM-Assisted Scoring and Structural Evaluation](../extensions/EXT-003-LLM-Assisted-Scoring-and-Structural-Evaluation.md)
- [EXT-005 — Learning the Methods of Evaluation](../extensions/EXT-005-Learning-the-Methods-of-Evaluation.md)
- [Validation Roadmap](../research/VALIDATION-ROADMAP.md)

Related research areas include association-rule mining, probabilistic calibration, multi-criteria decision analysis, active learning, causal inference, experimental design, and LLM-as-a-judge evaluation. A systematic literature comparison and novelty assessment are deferred to the planned baselines document. Companion links may remain unresolved until repository assembly.

## 18. Conclusion

Growing rules require more than increasingly precise scores. They require evaluation structures that expose missing evidence, reveal hidden perspectives, distinguish semantics, and guide the next useful learning operation. A Confidence Scoring Tree provides a candidate organizational mechanism for these responsibilities. Its digital and LLM-assisted branches can cooperate, while independent evidence and explicit governance determine what may be promoted or utilized.

The central research opportunity is the co-evolution of the rule and the method used to evaluate it. The architecture does not presume that every residual is resolvable or that every structural refinement is beneficial. Its value must be established through controlled comparisons, cost-aware validation, and explicit failure analysis.

**Score the rule. Localize the residual. Learn the missing structure. Govern the next Delta.**
