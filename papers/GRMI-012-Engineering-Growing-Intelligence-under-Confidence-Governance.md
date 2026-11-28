# GRMI-012 — Engineering Growing Intelligence under Confidence Governance

**Research program:** Growing Rule and Method Intelligence (GRMI)  
**Subtitle:** Digital Inference, Provisional Transfer, and Confidence-Governed Evolution  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-11-28  
**License:** Apache-2.0  
**Status:** Research architecture and proposed engineering design; not an implemented or empirically validated system.

## Abstract

Intelligence engineering need not require every rule, transfer, or method to reach maturity before it becomes useful. Under explicit applicability constraints, independent validation, bounded risk, and reversible structural evolution, provisional intelligence may contribute to useful computation while generating evidence for its own improvement. This paper consolidates the GRMI research program into an incremental engineering architecture. It integrates a shared digital inference and transfer kernel, distinct observational and validation SOS structures, directional-flow rule discovery, confidence scoring trees, controlled imitation and transfer, provisional method proposals, LLM-assisted in-situ delta evaluation, and constrained delta evolution (CDE). The central engineering challenge is not merely to compute confidence, but to translate incomplete knowledge into explicit permissions, obligations, residuals, and learning opportunities. Three small experimental tracks are proposed before attempting an integrated learning ecosystem. The architecture preserves raw observations, separates interpretations from validated claims, and treats disagreement as an addressable research object. Its intended outcome is a governable system in which rules, transfers, methods, and evaluation methods can co-evolve without confusing repeated internal agreement with independent evidence.

**Keywords:** Structural Intelligence, GRMI, provisional intelligence, confidence governance, SOS, CDE, IBMT, DGML-IFL, active rule maturation, method learning, LLM–SI collaboration.

## 1. Engineering objective and scope

The preceding eleven GRMI papers develop complementary parts of a growing intelligence architecture. This paper asks how those parts can become a working system without assuming that all research residuals have already been resolved.

The proposed engineering objective is to support four capabilities:

1. Discover and represent candidate intelligence with explicit evidence and applicability boundaries.
2. Permit bounded use of provisional intelligence when the expected benefits justify the costs and the applicable safety constraints are satisfied.
3. Acquire informative evidence through controlled practice, imitation, transfer, and falsification.
4. Promote, refine, split, suspend, or retire intelligence through auditable structural evolution.

A growing intelligence system is not necessarily a continuously self-modifying model. Its initial implementation may be a small collection of typed records, deterministic validators, graph queries, and controlled experiments. Growth occurs when the system changes a supported rule, a transfer mapping, a method, or an evaluation procedure on the basis of traceable evidence.

The first release should not attempt autonomous production deployment, universal causal discovery, or unrestricted recursive self-improvement. Those are outside the initial MVP boundary.

## 2. Architectural synthesis

GRMI separates representation, discovery, evaluation, utilization, and evolution. A shared digital representation makes components interoperable, but does not make their proof semantics interchangeable.

```mermaid
flowchart TD
    E[Incoming observations] --> L[Raw observation ledger]
    L --> O[Observational Rule SOS]
    O --> D[Candidate discovery and directional flow]
    D --> S[Confidence scoring and residual localization]
    L --> Q[SI and on-demand LLM delta evaluation]
    Q --> O
    Q --> S
    K[Typed State Operation State kernel] --> D
    K --> P[Provisional rule transfer or method contract]
    S --> P
    P --> G{Utilization gate}
    G -->|Denied or deferred| R[Residual and question queue]
    G -->|Bounded experiment| X[Controlled imitation and transfer]
    X --> V[Independent validation]
    V --> T[Validation SOS and Transfer SOS]
    T --> C[CDE evolution governance]
    C --> O
    C --> S
    C --> M[Versioned method repository]
    M --> P
    R --> X
```

The diagram is a logical architecture, not a mandatory serial runtime. A deterministic, already validated rule may bypass exploratory discovery. A failed gate may produce a question rather than an execution request. Validation and evaluation can operate asynchronously, provided that version and dependency boundaries remain explicit.

See [GRMI-001](GRMI-001-From-Digital-Transfer-to-Growing-Rule-and-Method-Intelligence.md) and the planned [grand architecture figure](../figures/Fig-001-GRMI-Grand-Architecture.png).

## 3. A minimal typed intelligence kernel

A candidate intelligence unit may be represented as:

`IU = <S, O, T, E, C, R, V>`

Here S is the source state or predicate, O the operation or inference relation, T the target state or conclusion, E the evidence references, C the confidence profile, R the explicit residual set, and V the validation and evolution record.

The unit additionally requires an identifier, version, type, scope, dependencies, and lifecycle status. The same fields can support multiple unit types, but their semantics differ.

| Unit type | Operation meaning | Required validation |
|---|---|---|
| Strict inference | Entailment under stated premises | Proof or sound rule application |
| Empirical rule | Observed or hypothesized relation | Scope-specific empirical evidence |
| Transfer | Adaptation of an operation across states | Target applicability and outcome tests |
| Method | Executable procedure or strategy | Functional and comparative evaluation |
| Evaluation method | Procedure for assessing another unit | Calibration, reliability and error analysis |

An empirical rule must not acquire deductive status merely because it shares the representation of a strict inference. Likewise, successful execution of a transferred method does not establish its universal applicability.

The kernel should begin with finite, typed state descriptors and explicit operations rather than an unrestricted natural-language ontology. Family-tree inheritance is permitted only when the relevant subsumption relation and applicability contract are satisfied.

See [GRMI-002](GRMI-002-A-Shared-Digital-Kernel-for-Transfer-and-Syllogistic-Inference.md) and [SPEC-001](../specs/SPEC-001-Digital-Inference-and-Transfer-Kernel.md).

## 4. Evidence architecture: observations are not interpretations

The system maintains three distinct layers:

- **Raw observation ledger:** immutable or append-only event records, source identifiers, timestamps, measurement definitions, and provenance. Corrections are linked records rather than silent replacements.
- **Interpretation layer:** state mappings, relation classifications, proposed perspectives, evaluator judgments, and uncertainty. Multiple competing interpretations may coexist.
- **Evolving graph layer:** versioned, governed projections of observations and interpretations into Rule SOS and Transfer SOS.

Observational Rule SOS is a candidate-discovery structure. Validation SOS stores the outcomes of explicitly specified tests, including failures and inconclusive results. Transfer SOS stores source–operation–target mappings together with the conditions and outcomes of transfer attempts.

A controlled experiment can produce evidence of higher relevance to a specific residual, but it does not automatically eliminate confounding, measurement error, or external validity limitations. Validation records must preserve the experiment design and its limitations.

The same event may appear in several projections. It must retain a common provenance identity so that its reuse is not counted as independent corroboration.

## 5. Discovery plugins and directional flow

A minimal Rule Calling Graph can use directed edges with nonnegative event-count capacities. Let F+ be the maximum flow from A to B and F− the maximum flow from B to A, calculated independently on the same versioned graph projection.

The original directional vote is:

`D1 = (F+ - F−) / F+`, when F+ > 0.

A symmetric alternative is:

`D2 = (F+ - F−) / (F+ + F−)`, when F+ + F− > 0.

Undefined cases must remain undefined. D1 can be negative without a finite lower bound; D2 lies in [-1, 1]. Neither score is a probability of rule correctness. Reverse flow is not the same as observing A and not-B. Cyclic circulation need not contribute to net source-to-sink flow, but this does not establish that all paths correspond to coherent event histories.

The discovery interface should therefore return a candidate relation, directional scores, graph version, supporting path or cut information, provenance references, and unresolved path-integrity constraints. A graph assembled from different subjects or incompatible contexts may yield spurious paths even when its maximum flow is computed correctly.

Direct conditional frequency, smoothed association estimates, and provenance-constrained path statistics are competing baselines. Maximum flow should remain a replaceable discovery plugin until its comparative value is demonstrated.

See [GRMI-005](GRMI-005-Directional-Flow-and-Vote-Based-Rule-Discovery.md) and [SPEC-003](../specs/SPEC-003-Directional-Flow-and-Vote-Scoring.md).

## 6. Confidence is a profile, not a universal scalar

The initial confidence contract distinguishes:

| Dimension | Question |
|---|---|
| Epistemic confidence | How well is the claim supported within its stated scope? |
| Transfer confidence | How well is the source intelligence expected to apply to the target? |
| Utilization readiness | Is the proposed use permissible under current constraints? |
| Maturity status | Which lifecycle and validation obligations have been completed? |

A scoring tree can contain branches for direct evidence, counterevidence, directional flow, evidence volume, independence, context coverage, path integrity, temporal stability, and validation quality. Each branch records its scale, evidence, evaluator, missingness, and applicable scope.

An unknown score is not zero. A low-confidence judgment is not necessarily counterevidence. A large evidence volume cannot compensate for a failed mandatory safety constraint. Aggregation is optional and must be defined for a particular decision, not assumed universal.

Where compatible normalized scores are available, a weighted average may be used for exploratory ranking. The weights and missing-data policy must be versioned. A ranking score is not a calibrated probability unless a separate calibration study establishes that interpretation.

The most useful output of the tree may be the localized residual rather than its root score. For example, strong directional evidence and weak context coverage should generate a context-discrimination task rather than an unconditional promotion.

## 7. Utilization and maturity are separate gates

A provisional method may be allowed in a reversible simulation while remaining prohibited in production. A rule may be mature within one scope and provisional outside it.

The utilization gate should evaluate the intended action, scope match, mandatory constraints, risk budget, reversibility, validation plan, and stop conditions. A separate promotion gate evaluates evidence adequacy and independent validation against a declared maturity policy.

For a calibrated success probability p, a simple illustrative decision model is:

`U = pG - (1-p)L - C + I`

where G is the gain on success, L the loss on failure, C the execution cost, and I the estimated value of information. All terms must use a consistent utility scale. Compare U against alternatives including waiting, additional evidence acquisition, and established methods. Avoid double counting future benefits in I. When p is not calibrated, use scenario bounds or conservative policy rules instead of substituting a heuristic score.

Hard constraints take precedence over expected utility. Competitive pressure can increase the cost of waiting; it cannot establish the truth of a rule or waive a safety requirement.

## 8. Provisional intelligence contract

The following YAML is a proposed illustrative record, not a finalized API schema.

```yaml
id: transfer-routing-017
version: 1
kind: transfer
status: provisional
source_method: routing-baseline-v2
target_scope: synthetic-capacitated-routing
operation: reuse-with-capacity-adaptation
evidence_refs: [obs-031, test-012]
confidence:
  epistemic: {value: 0.72, semantics: heuristic_score}
  transfer: {value: null, semantics: unknown}
  maturity: provisional
residuals:
  - id: r-capacity
    question: Does adaptation preserve all capacity constraints?
    blocking_for: [production, promotion]
utilization:
  allowed_environment: simulation
  max_trials: 20
  production_allowed: false
  stop_on: constraint_violation
  rollback: discard_candidate_state
validation:
  baseline: routing-baseline-v2
  held_out_cases: required
  independent_validator: required
  promotion_policy: policy-routing-v1
provenance:
  proposer: method-proposal-unit
  dependency_versions: [routing-baseline-v2]
```

A contract is not merely metadata. Runtime enforcement must prevent unauthorized execution, record budget consumption, and reject stale dependencies. A contract with missing mandatory fields must fail closed for execution, while remaining available for research review.

## 9. Active rule maturation as an engineering service

ARM-CIT converts selected discovery residuals into testable questions. Its service interface accepts a candidate rule, residual, accessible state family, experiment budget, and validation constraints. It returns a proposed experiment or an explicit inability to construct one.

A minimal experiment workflow is:

1. Identify the unresolved perspective or applicability condition.
2. Select a source and target state with a meaningful controlled difference.
3. Define the operation, comparator, outcome, and stopping condition before execution.
4. Execute only within the authorized environment.
5. Record the outcome independently of the proposal evaluator.
6. Update the relevant residual and propose a scoped rule revision.

Experiments may support, weaken, split, or retire the rule. An inconclusive result remains informative about the limitations of the experiment, but is not evidence of rule validity.

The experiment selector can rank candidates by estimated information gain, residual localization value, cost, and risk. Those estimates are themselves provisional and should be evaluated against observed learning outcomes.

See [GRMI-008](GRMI-008-Active-Rule-Maturation-through-Controlled-Imitation-and-Transfer.md) and [SPEC-005](../specs/SPEC-005-Controlled-Imitation-and-Transfer-Experiment.md).

## 10. LLM-assisted in-situ delta governance

LLMs can participate before a Rule Calling Graph is fully constructed. For a new observation, the SI layer checks typed constraints, identifiers, provenance, and existing graph invariants. An on-demand LLM evaluator may propose a different state mapping, hidden perspective, relation type, exception, or experiment.

The evaluator output is an interpretation proposal, not an observation. It should include supporting references, uncertainty, proposed residuals, model and prompt versions, and the intended scope of the judgment. Model-generated text must not directly execute code, modify authoritative evidence, or grant utilization permission.

A disagreement between SI and LLM judgments becomes an Evaluation Residual. A high LLM score cannot override failed deterministic constraints. Equally, a low LLM score must not cause contradictory raw observations to disappear.

Trigger LLM evaluation for novel, ambiguous, conflicting, or high-impact deltas rather than every routine event. Compare the resulting graph quality and resource consumption against digital-only and post-hoc LLM evaluation baselines.

A repeatedly useful LLM-assisted evaluation procedure may become a candidate digital plugin after independent testing. This is Evaluation Method Learning, not evidence that the LLM's underlying parameters have changed.

## 11. CDE and the lifecycle of growing intelligence

The graph and method repository evolve through constrained, versioned deltas. A proposed structural delta may add a perspective, refine a predicate, change a relation, split a rule, or invalidate a dependency. Every delta requires a declared base version, affected objects, preconditions, validation checks, and a rollback or compensating strategy.

| Lifecycle state | Meaning |
|---|---|
| Candidate | Discovered or proposed; not authorized for use |
| Provisional | Explicitly scoped and eligible for governed testing |
| Validated | Meets a stated validation policy within a defined scope |
| Suspended | New evidence or dependency changes require review |
| Retired | No longer eligible for use; history retained |

Refinement and splitting create new versions or successor units. They are operations rather than evidence of maturity. Promotion requires independent validation; repeated self-approval is insufficient.

A CDE transaction should commit graph, confidence, residual, and dependency updates atomically where feasible. If a dependency becomes invalid, downstream units must be marked for review before further affected utilization. Rollback of a graph interpretation must not erase raw observations or experiment failures.

## 12. Brain Unit relay and active partner maturation

The DGML-IFL organization provides a useful decomposition: method repository, problem slicing, method proposal, engineering execution, validation and archival, and iterative falsification/localization. Question generation and on-demand servo search can support these units without becoming mandatory serial stages.

Each relay message carries the object version, intended use, confidence profile, unresolved residuals, evidence references, validation obligations, and receiving unit. The receiving unit may accept, reject, defer, or return a narrower question.

Active Partner Intelligence Maturation (APIM) adds a stronger collaboration pattern: a unit deliberately designs a learning opportunity for another unit. A transfer unit can design a controlled experiment to refine a rule; a validation unit can identify systematic weaknesses in method proposals; a question generator can target missing evaluation perspectives.

Partner assistance must be evaluated by the receiving unit's independently measured improvement, not by the volume of relay messages. Shared evidence lineage and independent holdouts are essential to avoid circular confirmation.

## 13. Minimal implementation interfaces

The following pseudocode expresses boundaries rather than a production implementation.

```python
def process_event(event, snapshot, policy):
    ref = ledger.append(event)  # preserve observation first
    interpretations = digital_interpret(ref, snapshot)
    if policy.needs_semantic_review(interpretations):
        interpretations += llm_propose(ref, snapshot)
    residuals = compare_and_localize(interpretations)
    delta = propose_graph_delta(snapshot, interpretations, residuals)
    if conformance_check(delta, snapshot, policy):
        commit_if_base_version_matches(delta)
    else:
        queue_review(delta)
    return ref, residuals


def attempt_learning(candidate, task, policy):
    contract = build_contract(candidate, task, policy)
    if not utilization_gate(contract, policy):
        return defer_with_residual(contract)
    experiment = plan_controlled_test(contract)
    if not experiment or not authorize(experiment, contract):
        return defer_with_residual(contract)
    outcome = bounded_execute(experiment, contract)
    evidence = independent_validate(experiment, outcome)
    ledger.append(evidence)
    revision = propose_revision(candidate, evidence)
    return govern_revision(revision, policy)
```

The functions intentionally leave domain-specific semantics open. Implementations must define authorization, concurrency, budget enforcement, failure handling, and independence checks. A missing implementation must not be silently replaced with an always-successful stub.

## 14. Spec-first conformance before runtime

The initial conformance suite should establish that:

- Strict inference cannot execute without its premises and applicability checks.
- Undefined flow scores and missing confidence branches remain explicitly unknown.
- Duplicate event references cannot create independent votes.
- Raw evidence survives rejected interpretations and graph rollback.
- LLM proposals cannot directly grant execution permissions.
- Provisional units cannot exceed their authorized environment or budget.
- Promotion cannot occur without the required independent validation.
- Failed experiments remain discoverable and linked to the tested version.
- Stale dependency versions prevent affected execution until reviewed.
- A structural delta cannot commit against an incompatible base version.
- A suspended or retired unit cannot be selected for prohibited utilization.
- An unresolved residual has an owner or explicit deferred status.

These tests establish contract compliance, not intelligence quality. Comparative experiments are still needed to evaluate whether the architecture improves learning or utilization.

## 15. Bottom-up MVP roadmap

The first three tracks should be executable independently. Use small synthetic datasets with known generating conditions, deterministic seeds, and held-out scenarios before introducing real-world data.

| Track | Minimal experiment | Comparators | Primary measures |
|---|---|---|---|
| A: Rule discovery | Context-dependent directed event graph | Conditional frequency, smoothed estimates, path counts, maximum flow | Candidate precision/recall, scope errors, cost |
| B: Active maturation | Controlled transfer across a small state family | Passive accumulation, random probing, residual-driven probing | Tests to resolve residual, held-out error, experiment cost |
| C: Delta governance | Stream of ambiguous and conflicting event deltas | Digital-only, post-hoc LLM, in-situ LLM | Graph mapping errors, false merges/splits, provenance integrity, latency and cost |

Track A should include a high-flow candidate with many direct counterexamples, a spurious cross-subject path, and a context-dependent relation. Track B should include both transferable and nontransferable operations. Track C should include correct but surprising observations that conflict with evaluator priors.

Only after these tracks meet their preregistered conformance and performance criteria should an integrated track compare mature-only utilization, bounded provisional utilization, and ungoverned provisional utilization in a simulation. The ungoverned comparator is an experimental baseline, not a deployment recommendation.

Record cumulative utility, constraint violations, time to validated improvement, compute and experiment costs, and error propagation. Report negative and inconclusive results. Define thresholds before observing test outcomes and report variation across seeds and scenarios.

## 16. Illustrative integrated lab

Consider a synthetic capacitated school-bus routing problem. An existing method reduces vehicle count by merging compatible route segments. A new target instance adds tighter capacity and ride-time constraints. The candidate rule is that segment merging reduces fleet requirements without violating the target constraints.

The observational graph contains historical merges and outcomes. Directional flow may nominate the relation, but does not show whether all feasible merges satisfy ride-time limits. The scoring tree localizes the missing capacity and ride-time perspectives. The method proposal unit constructs a provisional adaptation that checks both constraints before accepting a merge.

A controlled experiment compares otherwise matched instances with different capacity slack. Suppose, purely illustratively, that 8 of 10 loose-slack cases pass and 2 of 10 tight-slack cases pass. These small counts suggest a perspective worth investigating; they do not establish a reliable population estimate or causal mechanism. Failed cases are preserved. The rule may be refined to a narrower scope, and the method may learn an additional feasibility check.

An independent validator checks route feasibility and compares fleet count and ride time against a fixed baseline on held-out instances. Only the version satisfying the declared validation policy becomes eligible for the validated repository. The original broad rule remains provisional or is superseded with traceable lineage.

No real students, vehicles, or production scheduling decisions are involved in this proposed lab.

## 17. Research hypotheses and falsification conditions

| Hypothesis | Evidence that would weaken it |
|---|---|
| H1: A typed shared kernel reduces integration effort without semantic leakage. | More adapter complexity or incorrect inference/transfer interchange than separate interfaces. |
| H2: Bounded provisional utilization improves cumulative utility under some competitive conditions. | No advantage after accounting for validation, failure, and waiting costs, or unacceptable constraint violations. |
| H3: Residual-driven controlled transfer accelerates rule maturation. | Equal or worse held-out accuracy per experiment budget than passive or random probing. |
| H4: In-situ LLM evaluation improves graph quality in selected complex scenes. | Increased mapping errors, bias, or cost without compensating quality gains relative to baselines. |
| H5: Active partner maturation improves multi-unit learning. | Apparent improvement disappears under independent holdouts or after controlling for shared evidence and resource use. |

These are scoped, testable research hypotheses, not claims of demonstrated superiority. Failure in one domain should lead to localization of the applicable boundary, not automatic rejection or acceptance of the entire architecture.

## 18. Engineering residuals and resource governance

The major open residuals include provenance-constrained flow semantics, confidence calibration, multi-perspective search complexity, experiment identifiability, correlated evaluator errors, dependency invalidation at scale, and learning the evaluation methods themselves.

Boolean-compositional Two-Ways CCC offers a possible extension for expressing multiple competing conditions or evaluators. Classical Boolean semantics must be distinguished from graded evidence and unknown values. In particular, absence of support is not logical negation. This extension should remain outside the first runtime unless a concrete MVP requires it.

The resource policy should prioritize residuals that block a useful end-to-end loop. Maintain an explicit backlog with expected value, estimated cost, dependencies, and validation opportunities. An unresolved research opening can be preserved as a relay object rather than immediately expanded into a new subsystem.

The architecture is compatible in principle with established work on rule learning, active learning, causal inference, experimental design, decision theory, graph algorithms, and LLM-based evaluation. A systematic literature comparison and novelty assessment remain outstanding; no priority or superiority claim is made here.

## 19. Implementation sequence and repository navigation

The recommended sequence is: typed records and ledger; deterministic conformance tests; graph discovery plugin; scoring and residual queue; bounded experiment executor; independent validator; versioned CDE commits; optional LLM evaluator; then multi-unit relay. Each stage should have a runnable small example before the next stage is introduced.

Planned specifications:

- [SPEC-001 — Digital Inference and Transfer Kernel](../specs/SPEC-001-Digital-Inference-and-Transfer-Kernel.md)
- [SPEC-002 — Rule SOS and Evidence Calling Graph](../specs/SPEC-002-Rule-SOS-and-Evidence-Calling-Graph.md)
- [SPEC-003 — Directional Flow and Vote Scoring](../specs/SPEC-003-Directional-Flow-and-Vote-Scoring.md)
- [SPEC-004 — Growing Rule Confidence Contract](../specs/SPEC-004-Growing-Rule-Confidence-Contract.md)
- [SPEC-005 — Controlled Imitation and Transfer Experiment](../specs/SPEC-005-Controlled-Imitation-and-Transfer-Experiment.md)
- [SPEC-006 — Provisional Method Proposal and Validation](../specs/SPEC-006-Provisional-Method-Proposal-and-Validation.md)
- [SPEC-007 — LLM-Assisted Delta Evaluation](../specs/SPEC-007-LLM-Assisted-Delta-Evaluation.md)
- [SPEC-008 — Growing Intelligence Lifecycle and Relay](../specs/SPEC-008-Growing-Intelligence-Lifecycle-and-Relay.md)

The integrated experiment is planned in [EX-008](../examples/EX-008-Integrated-Growing-Rule-and-Method-Learning-Loop.md). Research status, baselines, and unresolved obligations belong in [VALIDATION-ROADMAP](../research/VALIDATION-ROADMAP.md), [CLAIMS-AND-EVIDENCE](../research/CLAIMS-AND-EVIDENCE.md), and [OPEN-RESIDUALS-AND-RELAY](../research/OPEN-RESIDUALS-AND-RELAY.md). The [implementation directory](../implementation/README.md) should distinguish planned components from executable artifacts. Links refer to the planned repository layout and may not resolve until companion files are generated.

## 20. Conclusion

GRMI proposes a shift from using only mature intelligence to cultivating growing intelligence under explicit governance. Its engineering contribution is a candidate organization of complementary mechanisms: typed digital representation, evidence-preserving discovery, multidimensional evaluation, bounded utilization, active evidence acquisition, independent validation, and constrained structural evolution.

The central test is not whether the system can produce more rules or methods. It is whether it can produce more useful, better-supported, appropriately scoped intelligence per unit of resource while controlling the propagation of error. A small validated loop is more valuable than an extensive architecture whose confidence and permissions cannot be enforced.

**Permit growth. Constrain utilization. Preserve evidence. Localize failure. Validate independently. Govern evolution.**

*From using mature intelligence to cultivating growing intelligence.*
