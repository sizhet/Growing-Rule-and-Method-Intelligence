# EXT-002 — Boolean-Compositional Two-Ways CCC

**Growing Rule and Method Intelligence (GRMI) — DOI 101 research program**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | **Status:** Research extension / proposed architecture  
**License:** Apache-2.0

## Abstract

Two-Ways CCC provides a structural mechanism for positive and opposing intelligence to participate in evaluation and evolution. This extension proposes that an opposing algorithm need not be a single CCC. It may instead be a Boolean expression over multiple CCC units, with different perspectives, granularities, evidence contracts and activation conditions. Both sides may eventually become evolving expressions. The proposal connects rule refinement, weak evidence, Unaligned AND, Variable-Block evaluation, Scoring Trees and Constrained Delta Evolution (CDE). Its purpose is to preserve a research spillover and establish a testable engineering direction, not to assert that Boolean composition automatically improves intelligence.

## 1. Origin and research motivation

During the GRMI discussion, the refinement of a rule from `A -> B` to `A AND C AND D -> B` exposed a broader possibility: the opposing algorithm in Two-Ways CCC may itself be compositional. A single opposing unit can be insufficient when a challenge depends on several conditions, alternative failure mechanisms, or interactions among perspectives.

The original insight concerns the opposing side. Symmetric composition of both sides is a further research hypothesis. The notation CCC is retained from the existing SI research vocabulary; this extension does not redefine its internal algorithms.

## 2. From paired units to paired expressions

A schematic representation of the existing pairing is:

```text
CCC_positive <--> CCC_opposing
```

The proposed first extension is:

```text
CCC_positive <--> Phi_minus(CCC_1, ..., CCC_n)
Phi_minus = (CCC_1 AND CCC_2) OR CCC_3
```

The broader extension is:

```text
Phi_plus(CCC_1, ..., CCC_m) <--> Phi_minus(CCC_1, ..., CCC_n)
```

The bidirectional arrow denotes interaction and mutual challenge, not logical equivalence. The expressions need not be exhaustive complements. Both may be supported, neither may be established, or their applicability scopes may differ. Shared leaves are permitted but shared evidence must not be counted as independent evidence.

## 3. Typed CCC expression kernel

A minimal expression grammar is:

```text
Expr := Leaf(CCCRef, PerspectiveRef, PredicateRef)
      | AND(Expr, Expr, ...)
      | OR(Expr, Expr, ...)
      | NOT(Expr)
```

A leaf references a versioned CCC unit and an explicit predicate evaluated under a declared context. It does not convert an arbitrary CCC algorithm into a Boolean value without an adapter. An expression must declare its semantic mode, applicability scope, evidence dependencies and version. An expression tree may be stored as a DAG to reuse subexpressions, but cycles in expression evaluation are prohibited in the MVP. Cyclic learning across successive versions remains permissible.

## 4. Boolean semantics and unresolved evidence

Classical Boolean logic applies only when all required predicates have resolved truth values under a common interpretation. For incomplete evidence, the MVP uses strong Kleene three-valued logic: T (established true), F (established false), U (unresolved).

| x | y | x AND y | x OR y |
|---|---|---|---|
| T | T | T | T |
| T | U | U | T |
| T | F | F | T |
| U | U | U | U |
| U | F | F | U |
| F | F | F | F |

NOT(T)=F, NOT(F)=T, NOT(U)=U. Inapplicable predicates are handled by a separate scope gate, not silently mapped to F. Contradictory evidence is retained as a conflict record; it may be projected to U for the MVP, with the conflict reason preserved. A future four-valued semantics may distinguish conflict from absence of evidence directly.

Crucially, an unsuccessful search for supporting evidence is not a verified negation. A low score is not necessarily false, and a high score is not deductive proof.

## 5. Weak evidence and Scoring Trees

Each leaf may expose a structured evaluation record containing supporting observations, counterevidence, unresolved conditions, confidence scores, coverage, provenance and residuals. The Boolean expression operates on declared predicates; the Scoring Tree evaluates the quality and readiness of those predicates and their composition.

A threshold adapter may return T when a specified evidence criterion is met, F when an explicit falsification criterion is met, and U otherwise. Thresholds must be versioned and calibrated for their purpose. Such a result is a decision predicate, not a declaration of universal truth.

Neither multiplying leaf scores for AND nor adding scores for OR is generally justified. Probabilistic composition requires calibrated probabilities and a justified dependence model. For two events with marginal probabilities p and q, their joint probability is bounded by max(0,p+q-1) and min(p,q); independence is an additional assumption. Weak-evidence aggregation remains a replaceable policy rather than a hidden Boolean operator.

## 6. Unaligned AND and Variable-Block alignment

Different CCC units may evaluate different objects, time windows, granularities or perspectives. Their results cannot be combined merely because they share a label.

An alignment contract should declare subject identity, time window, state definition versions, perspective mapping, granularity mapping and admissible joins. Variable-Block evaluation can partition a candidate population into blocks with compatible conditions. Unaligned AND provides a research direction for finding compatible combinations across heterogeneous representations.

Example: a capacity predicate evaluated for a morning route cannot be combined with a delay predicate measured for an unrelated afternoon route to establish a specific route's feasibility. The missing alignment is a residual, not a negative vote.

## 7. Bottom-Up example: route consolidation

Consider the synthetic school-bus scheduling environment used in EX-004 through EX-008. Let the positive expression P mean that a candidate merge passes three preflight predicates: sufficient capacity C, predicted total ride time within the illustrative 45-minute limit T, and compatible arrival windows W.

```text
P = C AND T AND W
N = K OR (D AND S) OR V
```

Here K means a verified capacity violation, D means a verified material turnaround delay, S means insufficient nominal time slack to absorb that delay, and V means a verified arrival-window violation. N is an opposing expression assembled from multiple CCC units. D and S must refer to the same candidate and compatible measurement context. N is not automatically NOT(P): P uses predictions and N can include independently verified observations. A hard violation blocks utilization regardless of the aggregate score.

| Case | C,T,W | K,D,S,V | P | N | Governance |
|---|---|---|---|---|---|
| A | T,T,T | F,F,U,F | T | F | Eligible for further authorization |
| B | F,T,T | T,F,U,F | F | T | Block |
| C | T,T,T | F,T,T,F | T | T | Block and localize prediction conflict |
| D | T,U,T | F,U,T,F | U | U | Defer or probe in sandbox |
| E | T,T,F | F,F,U,T | F | T | Block |

The table is a constructed semantic fixture, not evidence from real school transportation. No live dispatch is authorized. Case C is particularly informative: positive and opposing intelligence can simultaneously produce established results under their respective predicate contracts. This reveals a model residual rather than a contradiction to be averaged away.

## 8. Two-Ways interaction and residual localization

| Positive | Opposing | Candidate response |
|---|---|---|
| T | F | Continue independent checks and authorization |
| T | T | Localize disagreement; suspend affected utilization |
| F | T | Reject current proposal; preserve failure evidence |
| F | F | Inspect coverage and alternative methods |
| U | any | Resolve relevant uncertainty or defer |
| any | U | Apply risk gates; probe if justified |

These are conservative example policies, not universal decision rules. An opposing hard constraint takes precedence. A positive result cannot authorize execution by itself. AQSI may generate a question targeting the leaf or alignment residual most likely to change the decision. ARM-CIT may design a controlled transfer experiment to obtain informative evidence. The same observation can be indexed by several units without becoming several independent observations.

## 9. CDE-governed expression evolution

The expression topology is itself a learning object. Candidate deltas include adding or removing a leaf, changing AND to OR, introducing a scoped exception, splitting a perspective, replacing a predicate adapter, or changing granularity. Every delta must retain its base version, rationale, evidence references, validation plan and rollback information.

For example, `N0 = K OR V` may evolve to `N1 = K OR (D AND S) OR V` after a turnaround-delay residual is localized. This is a structural change rather than a mere increase in the weight of N0. It must be tested on both failure cases and successful cases to avoid suppressing valid opportunities. Removing a leaf requires equivalent scrutiny. Downstream cached scores and method proposals depending on the old expression must be invalidated or revalidated.

## 10. Candidate expression contract

```yaml
expression_id: BC-CCC-ROUTE-001
version: 2
base_version: 1
semantic_mode: strong_kleene_3
scope_ref: synthetic-route-merge-v1
alignment_ref: same-candidate-and-time-window-v1
positive:
  AND: [capacity_ok, predicted_time_ok, windows_ok]
opposing:
  OR:
    - capacity_violation
    - AND: [verified_delay, insufficient_slack]
    - window_violation
leaf_registry_ref: versioned-ccc-predicates-v1
evidence_policy: canonical_observation_ids
hard_gate_refs: [capacity, ride_time, arrival_windows]
residual_refs: [R-TURNAROUND, R-PREDICTION-CONFLICT]
validation_status: proposed
rollback_ref: BC-CCC-ROUTE-001@1
```

This is an illustrative interface, not a finalized cross-SPEC schema. Nested expressions require recursive validation, arity checks and cycle detection. Leaf contracts must specify applicability and evidence semantics.

## 11. Minimal reference evaluator

```python
T, F, U = 'T', 'F', 'U'

def evaluate(expr, values):
    if isinstance(expr, str):
        value = values.get(expr, U)
        if value not in (T, F, U):
            raise ValueError('invalid truth value')
        return value
    op, *args = expr
    if op == 'NOT' and len(args) == 1:
        return {T: F, F: T, U: U}[evaluate(args[0], values)]
    if op not in ('AND', 'OR') or len(args) < 2:
        raise ValueError('invalid expression')
    vals = [evaluate(a, values) for a in args]
    if op == 'AND':
        return F if F in vals else U if U in vals else T
    return T if T in vals else U if U in vals else F

P = ('AND', 'C', 'T', 'W')
N = ('OR', 'K', ('AND', 'D', 'S'), 'V')
assert evaluate(P, dict(C=T, T=T, W=T)) == T
assert evaluate(N, dict(K=F, D=T, S=T, V=F)) == T
assert evaluate(('NOT', 'missing'), {}) == U
assert evaluate(N, dict(K=F, D=F, V=F)) == F
```

The evaluator demonstrates truth semantics only. It assumes prior scope alignment, validated acyclic input, and trustworthy leaf adapters. It does not implement CCC internals, evidence scoring, CDE transactions or execution authorization.

## 12. LLM-assisted structural discovery

LLM intelligence may propose alternative expression structures, hidden perspectives, missing exceptions and candidate alignment mappings. It may critique a new Delta before commitment. Such suggestions remain hypotheses. Raw evidence must be preserved independently, and the LLM judgment must not count as an additional observed event. Independent validation and CDE governance determine whether the expression is promoted. Validated recurring evaluation methods may enter Evaluation Method SOS as reusable digital plugins.

## 13. Search and resource governance

Expression search grows combinatorially with the number of leaves, operators and possible groupings. The MVP should use residual-driven local edits, bounded depth and leaf count, typed candidate filtering, cached subexpressions and a fixed evaluation budget. A candidate score may combine held-out decision utility, residual localization, coverage and complexity penalties, subject to hard safety constraints. Weights are task-specific and must not be interpreted as truth probabilities.

Short-circuiting may save computation but must not silently eliminate evidence collection needed for learning. Runtime decision evaluation and exploratory diagnostic evaluation can use different schedules. On-Demand Servo should select the relevant CCC units and granularity for each objective.

## 14. Testable hypotheses and baseline design

- H1: Compositional opposing expressions reduce missed interaction-dependent failures relative to a single opposing CCC at comparable coverage.
- H2: Explicit unresolved semantics reduce false certainty compared with mapping missing evidence to false.
- H3: Residual-driven CDE edits achieve comparable held-out utility with fewer evaluations than bounded uninformed expression search.
- H4: Alignment-aware composition reduces false joins across subjects, time windows and granularities.
- H5: LLM-assisted candidate generation improves discovery efficiency after accounting for evaluation cost and false proposals.

Compare single opposing CCC, flat OR, flat AND, bounded Boolean composition and residual-driven evolving composition. Use identical observations, admissible leaf sets, evaluation budgets and independent holdout cases. Report false acceptance, false rejection, abstention, coverage, constraint violations, expression complexity, cost, latency and residual localization accuracy. Include ablations for alignment, unknown semantics, LLM assistance and CDE. Report negative results and uncertainty; no superiority is established by the illustrative fixture.

## 15. Conformance fixtures

| ID | Required behavior |
|---|---|
| BC-01 | AND(T,U) returns U |
| BC-02 | OR(T,U) returns T |
| BC-03 | NOT(U) returns U |
| BC-04 | Inapplicable leaf is not silently false |
| BC-05 | Reject incompatible subject/time joins |
| BC-06 | Preserve conflict when both expressions return T |
| BC-07 | Deduplicate canonical evidence across shared leaves |
| BC-08 | Hard violation blocks utilization despite positive score |
| BC-09 | Reject cyclic or malformed expression graphs |
| BC-10 | Rollback restores previous expression version |
| BC-11 | Invalidate dependent scores after structural change |
| BC-12 | LLM proposal cannot promote itself |
| BC-13 | Holdout includes successful and failed cases |
| BC-14 | Budget exhaustion returns unresolved status, not fabricated truth |

These are proposed system-level fixtures; the small reference evaluator covers only a subset.

## 16. Open residuals and Relay directions

Open questions include the appropriate algebra for weak evidence, dependence-aware aggregation, explicit conflict semantics, cross-perspective alignment, expression equivalence under different scopes, and whether opposing structures should be learned jointly or independently. Boolean composition may be too restrictive for some continuous or temporal CCC interactions; typed non-Boolean operators are a future research direction, not part of this MVP.

Suggested Relay destinations: SIF for the compositional kernel; WE-SIO for object-centric predicates and Variable-Block evaluation; SELS-P for Unaligned AND; CDE for topology evolution; CEVI for contextual equivalence; DGML-IFL for expression method learning; AQSI for residual-driven questioning; and APIM for partner maturation. These are proposed cross-repository connections, not claims of completed integration.

## 17. Related GRMI assets

- [GRMI-006 — Confidence Scoring Trees](../papers/GRMI-006-Confidence-Scoring-Trees-for-Growing-Rules.md)
- [EX-004 — Hidden Perspectives and Rule Refinement](../examples/EX-004-Hidden-Perspectives-and-Rule-Refinement.md)
- [SPEC-004 — Growing Rule Confidence Contract](../specs/SPEC-004-Growing-Rule-Confidence-Contract.md)
- [SPEC-008 — Growing Intelligence Lifecycle and Relay](../specs/SPEC-008-Growing-Intelligence-Lifecycle-and-Relay.md)
- [EXT-001 — Active Partner Intelligence Maturation](EXT-001-Active-Partner-Intelligence-Maturation.md)
- [EXT-003 — LLM-Assisted Scoring and Structural Evaluation](EXT-003-LLM-Assisted-Scoring-and-Structural-Evaluation.md)
- Planned illustration: `../figures/Fig-012-Boolean-Compositional-Two-Ways-CCC.png`.

## 18. Closing principle

Do not restrict opposing intelligence to a single algorithm when the residual requires a composition. Preserve the semantics of each CCC, align its perspective, expose unresolved evidence, and let independent validation govern the evolution of the expression.

**From paired intelligence to compositional intelligence — from fixed opposition to growing, governable opposition.**
