# EX-004 — Hidden Perspectives and Rule Refinement

**Growing Rule and Method Intelligence (GRMI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | **Status:** Proposed laboratory example | **License:** Apache-2.0

## 1. Purpose

This laboratory demonstrates how a Growing Rule can evolve its definition rather than merely accumulate votes. A low-confidence rule may be a projection of several distinct conditional regimes. Residual localization, perspective discovery, controlled transfer and independent validation can expose those regimes.

The central hypothesis is that residual-driven structural refinement can improve out-of-sample rule quality at acceptable costs in coverage, complexity and experimentation. This is a hypothesis, not an established performance result.

All data below are synthetic. The reference calculation is deliberately small and deterministic; it is not a deployed school transportation system.

## 2. Prerequisites and semantic contract

Read [SPEC-002](../specs/SPEC-002-Rule-SOS-and-Evidence-Calling-Graph.md), [SPEC-003](../specs/SPEC-003-Directional-Flow-and-Vote-Scoring.md), [SPEC-004](../specs/SPEC-004-Growing-Rule-Confidence-Contract.md), [SPEC-005](../specs/SPEC-005-Controlled-Imitation-and-Transfer-Experiment.md) and [SPEC-007](../specs/SPEC-007-LLM-Assisted-Delta-Evaluation.md).

SOS denotes State–Object–Servo. A Perspective is a versioned projection or partition of an evidence population. A Residual is an explicitly recorded unresolved discrepancy, not necessarily a numeric error. A rule's observed conditional frequency is neither its causal effect nor its calibrated probability of future success.

Use three-valued predicates (TRUE, FALSE, UNKNOWN). UNKNOWN MUST NOT be treated as FALSE. An unresolved antecedent produces an abstention, not an automatic rejection or authorization.

## 3. Scenario and initial rule

A school bus scheduling system proposes merging two routes. Define:

- A: high stop density, under a fixed versioned density definition.
- C: sufficient vehicle capacity for the proposed merge.
- D: predicted maximum student ride time is within the configured limit.
- B: successful merge according to an independently measured outcome, including capacity, actual ride time and service constraints.

C and D must be available before the decision. In particular, D is a prediction, not the observed outcome relabeled as an input. The initial observational rule R0 is `A -> B`. The arrow denotes an empirical candidate, not deductive implication.

## 4. Lab A — Locate the initial residual

Reuse the synthetic population from EX-002. Every row has A=TRUE. There are 100 eligible episodes, 90 resolved outcomes and 10 unknown outcomes.

| Capacity C | Success | Failure | Unknown | Total |
|---|---:|---:|---:|---:|
| TRUE | 54 | 6 | 0 | 60 |
| FALSE | 0 | 30 | 10 | 40 |
| Total | 54 | 36 | 10 | 100 |

R0 resolved frequency = 54/90 = 0.60. Outcome coverage = 90/100 = 0.90. Without assumptions about missing outcomes, the eligible-population success fraction lies between 0.54 and 0.64.

The 36 failures and 10 unknown outcomes must remain addressable. A directional graph could still favor A -> B if reverse transitions are rare. That does not remove these residuals. Reverse flow is not the count of A AND NOT B.

## 5. Lab B — Discover a hidden perspective

Partition the population by C. The C=TRUE branch has frequency 54/60 = 0.90. The C=FALSE branch has resolved frequency 0/30 = 0, but ten outcomes remain unknown; its eligible-population success fraction could be as high as 0.25.

Propose R1: `A AND C -> B`.

R1 covers 60/100 = 0.60 of the original eligible population. It retains 54 successes and six failures. The 30 known failures outside its scope remain evidence against R0; they are not deleted. The ten unknown outcomes remain unresolved.

The resolved frequency increases by 0.30, but scope coverage decreases by 0.40. These quantities must be reported together. The new rule is not automatically mature.

## 6. Lab C — Recursive residual localization

Within C=TRUE, partition by a pre-decision ride-time predictor D. The following table is a synthetic refinement of the same 60 episodes, not additional evidence.

| C | D | Success | Failure | Unknown |
|---|---|---:|---:|---:|
| TRUE | TRUE | 48 | 2 | 0 |
| TRUE | FALSE | 6 | 4 | 0 |
| FALSE | UNKNOWN | 0 | 30 | 10 |

Propose R2: `A AND C AND D -> B`.

R2 resolved frequency = 48/50 = 0.96; original-population scope coverage = 0.50. Six successful cases are excluded relative to R1. Two failures remain within R2. These could involve road disruptions, predictor error, or other service constraints; the dataset does not establish which explanation is correct.

| Candidate | Resolved frequency | Scope coverage | Known successes retained | In-scope failures |
|---|---:|---:|---:|---:|
| R0 | 0.60 | 1.00 | 54 | 36 |
| R1 | 0.90 | 0.60 | 54 | 6 |
| R2 | 0.96 | 0.50 | 48 | 2 |

R2 is not universally superior to R1. Its narrower scope may miss useful opportunities. A decision policy should compare expected benefit, abstention cost, risk and validation quality, not simply maximize frequency.

## 7. Perspective difference tree

```mermaid
flowchart TD
  A[All A episodes: 100] --> C[Capacity sufficient: 60]
  A --> N[Capacity insufficient: 40]
  C --> D[Predicted ride time acceptable: 50]
  C --> E[Predicted ride time excessive: 10]
  D --> R[48 success / 2 failure]
  E --> S[6 success / 4 failure]
  N --> T[0 success / 30 failure / 10 unknown]
```

The tree is a localization index, not a causal graph. Different perspectives can overlap; a general implementation must track membership and provenance rather than assume every perspective is a disjoint tree partition.

## 8. Confidence Scoring Tree and candidate selection

Keep directional flow, direct support, counterevidence, independent episode count, scope coverage, temporal stability, path integrity and independent validation as separately typed branches. Missing branches remain unknown.

For a transparent discovery-only illustration, define `J = frequency - 0.25*(1-scope_coverage) - 0.03*k`, where k is the number of added predicates. This arbitrary policy yields R0=0.60, R1=0.77, R2=0.775. Changing the coverage penalty to 0.40 yields R0=0.60, R1=0.71, R2=0.70. Thus even the preferred candidate depends on the decision perspective.

These scores are not probabilities or authorization decisions. Hard gates, minimum independent support, uncertainty, validation and operational constraints cannot be compensated by a high J. The coefficients are illustrative, not learned or recommended defaults.

## 9. Boolean-compositional evolution

Candidate grammar permits adding or removing predicates, splitting scope, and introducing typed AND, OR and NOT expressions. For example, `A AND C AND (D OR E)` might represent a separately validated alternative mitigation E. No evidence for E is supplied here; it remains a research candidate.

A negative branch may be a composition of several CCC evaluations, rather than one opposing CCC. This illustrates the connection to Boolean-Compositional Two-Ways CCC. Logical negation is permitted only when the predicate semantics support it; missing evidence is not negation. A continuous score must not silently become a Boolean truth value.

## 10. Lab D — Active rule maturation

Use ARM-CIT to test the capacity and ride-time boundary in a sandbox. Hold demand at 22 students and the configured ride-time limit at 45 minutes. The ride-time column below is a controlled simulated outcome, not the historical predictor D.

| Experiment | Capacity | Simulated ride time | Expected constraint result |
|---|---:|---:|---|
| E1 | 24 | 42 min | Pass |
| E2 | 20 | 42 min | Capacity violation |
| E3 | 24 | 49 min | Ride-time violation |
| E4 | 20 | 49 min | Both violations |

This factorial fixture checks constraint logic and localization. It does not establish that capacity causes success in a real fleet, or that D predicts actual ride time accurately. A separate simulator or held-out operational dataset is required to evaluate prediction and transfer. Do not run unsafe real-world experiments involving students.

The next AQSI question is: among cases with C and D true, which pre-decision feature best explains the two remaining failures? Seek a matched, informative experiment with a fixed budget rather than inventing a post-hoc exception for each failure.

## 11. LLM-assisted in-situ evaluation

When a new event contradicts R2, the LLM may suggest a missing perspective, a definition mismatch, a temporal change or a data-quality issue. Its suggestion is an interpretation, not an additional event vote. SI checks available fields, constraints and provenance; CDE governs the candidate change. Raw observations remain preserved.

Record the evaluator version, evidence references, uncertainty, proposed predicate and a falsifiable test. If the LLM suggests a feature unavailable before the decision, reject it as a prospective rule input or classify it as retrospective explanation only.

## 12. Illustrative digital contract

```yaml
rule_id: merge-density
version: 2
parent_version: 1
antecedent: {and: [A, C, D]}
consequent: B
semantics: empirical_candidate
perspective_ref: capacity-ride-prediction-v1
snapshot_ref: synthetic-ex004-v1
status: provisional
support:
  eligible_population: 100
  in_scope: 50
  positive: 48
  negative: 2
  unknown: 0
  resolved_frequency: 0.96
  scope_coverage: 0.50
residual_refs: [two-in-scope-failures, predictor-validity, scope-loss]
validation_status: pending
utilization_authorization: none
```

This example schema is illustrative; integration must map fields to the canonical SPEC contracts rather than silently redefine them.

## 13. CDE transaction and relay

Create a new rule version instead of overwriting R0. Preserve the source snapshot and the predicate definitions. Check that the child scope is a subset of the parent scope when adding AND conditions. Recompute affected scores, invalidate stale downstream decisions and retain the previous version for audit or rollback.

Relay unresolved residuals to AQSI for question generation, IBMT for controlled transfer, and DGML-IFL for method proposal and validation. Return actual experimental evidence to Validation SOS, and separately update Transfer SOS with the tested operation and outcome. Do not count the same episode twice merely because it appears in both planes.

## 14. Executable reference calculation

Python 3, standard library only. Save the following block as `ex004.py` and run `python3 ex004.py`. It checks arithmetic and three-valued scope handling, not real-world predictive performance.

```python
rows = [
    # C, D, success, failure, unknown
    (True, True, 48, 2, 0),
    (True, False, 6, 4, 0),
    (False, None, 0, 30, 10),
]
N = sum(sum(r[2:]) for r in rows)

def score(pred):
    selected = [r for r in rows if pred(r) is True]
    p, n, u = (sum(r[i] for r in selected) for i in (2, 3, 4))
    total = p + n + u
    return (p / (p+n) if p+n else None, total/N, p, n, u)

def and3(a, b):
    if a is False or b is False:
        return False
    if a is None or b is None:
        return None
    return True

r0 = score(lambda r: True)
r1 = score(lambda r: r[0])
r2 = score(lambda r: and3(r[0], r[1]))
assert N == 100
assert r0 == (0.6, 1.0, 54, 36, 10)
assert r1 == (0.9, 0.6, 54, 6, 0)
assert r2 == (0.96, 0.5, 48, 2, 0)
assert and3(True, None) is None
assert and3(False, None) is False
assert score(lambda r: None)[0] is None
for k, r in enumerate((r0, r1, r2)):
    print(f'R{k}: {r}; J={r[0]-.25*(1-r[1])-.03*k:.3f}')
```

## 15. Conformance fixtures

| ID | Expected behavior |
|---|---|
| CT-01 | Preserve all 100 episodes across refinement |
| CT-02 | R0 frequency 0.60, outcome coverage 0.90 |
| CT-03 | R1 frequency 0.90, scope coverage 0.60 |
| CT-04 | R2 frequency 0.96, scope coverage 0.50 |
| CT-05 | Unknown predicate does not become false |
| CT-06 | Empty resolved denominator returns undefined |
| CT-07 | Excluded failures remain in parent evidence |
| CT-08 | Predictor and measured outcome remain distinct |
| CT-09 | Duplicate evidence IDs do not inflate support |
| CT-10 | LLM interpretation does not increment event count |
| CT-11 | Hard-gate violation blocks authorization |
| CT-12 | New version invalidates stale dependent scores |
| CT-13 | Failed independent validation blocks promotion |
| CT-14 | Rollback preserves raw observations and audit history |
| CT-15 | Held-out evaluation is not used for predicate search |
| CT-16 | Controlled evidence retains its acquisition-plane identity |

The reference code exercises arithmetic and selected predicate fixtures only. The remaining fixtures require integration with the proposed GRMI services.

## 16. Baselines and validation protocol

Compare (B0) fixed rule with count-only updates, (B1) greedy decision-tree refinement, (B2) residual-driven perspective search with SI only, and (B3) SI plus on-demand LLM and ARM-CIT. Give each method the same feature availability and comparable resource budget; report additional LLM and experimental costs separately.

Split independent episodes by time or subject before searching for predicates. Use training for discovery, validation for model selection, and a locked test set for final assessment. Repeat across synthetic regimes with known hidden conditions, irrelevant features, missing data and drift. Where feasible, add independently collected real-world evidence with appropriate safeguards.

Report precision among covered cases, scope coverage, outcome coverage, abstention rate, recall of successful opportunities, hard-constraint violations, rule complexity, localization accuracy against synthetic ground truth, time to validated rule and total resource cost. Report uncertainty across independent runs. A gain on the discovery population alone is not evidence of generalization.

## 17. Open residuals and relay opportunities

- How should the system search overlapping perspectives without combinatorial explosion?
- How should it balance scope, complexity, evidence strength and utilization value across different subjects?
- How can it distinguish genuine conditional structure from sampling artifacts and leakage?
- When should an LLM-proposed predicate become a reusable digital evaluation plugin?
- Can active experiments reduce the cost of discovering hidden conditions compared with passive observation or random probing?
- How should Boolean-compositional CCC represent uncertain and partially aligned evaluations?

Relay to [EX-005](EX-005-Controlled-Transfer-for-Active-Rule-Maturation.md), [EXT-002](../extensions/EXT-002-Boolean-Compositional-Two-Ways-CCC.md), and [EXT-005](../extensions/EXT-005-Learning-the-Methods-of-Evaluation.md). These are planned repository-relative links; verify them during integration.

## 18. Closing principle

**Do not merely increase the confidence of a rule. Discover the perspective that changes its meaning, preserve the residual that challenges it, and validate the structure that replaces it.**

From using mature intelligence to cultivating growing intelligence.
