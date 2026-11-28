# GRMI-009 — Growing Method Learning and Provisional Method Proposals

**Research program:** Growing Rule and Method Intelligence (GRMI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Conceptual research paper; candidate engineering architecture  
**License:** Apache-2.0

## Abstract

Method learning is frequently organized around the discovery, evaluation, and reuse of methods that are already sufficiently established. This paper investigates a complementary organization: methods may enter a controlled learning and utilization loop before all their applicability conditions, implementation details, and performance characteristics are resolved. A Method Proposal Brain Unit can relay a provisional method together with its evidence, unresolved residuals, confidence assessment, and validation contract. Downstream units then instantiate, probe, falsify, localize, and revise the proposal. The resulting knowledge returns to the method repository, the proposal unit, and, where appropriate, the Rule SOS that supported the proposal. We call this organization Growing Method Learning. It connects digital transfer, growing rules, active controlled imitation, and Dynamic and Growing Method Learning through Iterative Falsification and Localization (DGML-IFL). The central hypothesis is that confidence-governed early relay can improve cumulative learning and utilization under finite resources without treating provisional intelligence as established knowledge. The paper specifies a candidate lifecycle, typed proposal interface, multi-unit feedback architecture, and bottom-up validation program. No empirical performance advantage is claimed.

**Keywords:** method learning, provisional method proposal, Structural Intelligence, DGML-IFL, SOS, confidence governance, active validation, residual localization, method transfer, Brain Unit relay.

## 1. From discovering methods to cultivating methods

A method is more than a successful output. It is a reusable organization of operations, applicability conditions, resource assumptions, and evaluation criteria that can produce useful outcomes across a defined family of tasks.

A conventional method repository emphasizes methods whose properties have already been established. This is valuable, but it leaves an important interval underrepresented: the interval between recognizing a promising method and establishing its reusable validity.

In competitive or resource-constrained environments, waiting until every uncertainty is resolved may be costly. Conversely, deploying every promising method without control can produce unacceptable losses and contaminate the repository with misleading experience.

GRMI proposes a third organization: **relay a growing method with an explicit contract, and use bounded practice to resolve its remaining uncertainties.**

The research question is not whether incomplete methods should always be used. It is whether an intelligence architecture can identify when an incomplete method is sufficiently useful and sufficiently governable to enter a productive learning loop.

## 2. The responsibility boundary of the Method Proposal Brain Unit

A Method Proposal Brain Unit (BU) should identify promising methods, construct candidate adaptations, and communicate the conditions under which further work is justified. It need not independently solve every implementation, execution, and validation problem.

Requiring the proposal BU to complete the entire learning cycle before relay creates three possible bottlenecks:

- It duplicates the specialized capabilities of downstream units.
- It delays informative experiments that could resolve uncertainty more efficiently than additional upstream reasoning.
- It may discard candidates whose weaknesses are local and repairable rather than fundamental.

The opposite extreme is equally problematic: forwarding unsupported ideas without evidence, ownership, or a test plan merely transfers uncertainty and cost to other units.

The proposal BU therefore owns the quality of the proposal contract, not the guarantee of eventual success. The receiving BU owns its acceptance decision and the execution obligations it explicitly accepts. Validation remains independently accountable.

A rejected proposal is not necessarily a failed proposal unit. A well-localized rejection can be a valuable learning outcome.

## 3. A digital representation of a growing method

The shared State–Operation–State kernel introduced in [GRMI-002](GRMI-002-A-Shared-Digital-Kernel-for-Transfer-and-Syllogistic-Inference.md) provides a starting point:

`<Source State> <Method / Operation> <Target State>`

For method learning, this representation must be extended to include applicability, evidence, and unresolved obligations:

`P = <S, G, M, A, E, C, R, V, B, L>`

where:

| Field | Meaning |
|---|---|
| S | Task and initial state |
| G | Intended goal and acceptance criteria |
| M | Candidate method or method composition |
| A | Applicability assumptions and exclusions |
| E | Evidence and provenance references |
| C | Typed confidence assessment |
| R | Explicit residuals and unresolved questions |
| V | Validation and falsification plan |
| B | Resource, risk, and execution boundaries |
| L | Lifecycle state, version, and relay lineage |

The representation is a candidate interface rather than a mandatory universal ontology. A method can be partially specified, but missing fields must be represented explicitly rather than silently interpreted as satisfied conditions.

## 4. Method proposal generation as constrained structural search

The method proposal space can be organized using a small grammar rather than unrestricted generation:

- Adaptation: `M' = Adapt(M, Delta)`.
- Composition: `M' = Compose(M1, M2, Delta)`.
- Extension: `M' = Extend(M, capability, Delta)`.
- Conditional organization: `M' = Select(context, M1, M2, ...)`.

These operators are typed transformations, not arithmetic identities. Delta may represent a changed constraint, a new operation, a missing applicability condition, a modified evaluation criterion, or an unresolved implementation component.

The grammar reduces the search space and makes candidate lineage inspectable. It does not guarantee that a generated method is executable or beneficial. Compatibility, resource feasibility, and acceptance conditions must be checked separately.

A proposal may originate from a validated Transfer SOS entry, a growing Rule SOS, an LLM-generated analogy, an existing method repository, or a combination of these sources. Their evidential status must remain distinguishable.

## 5. Confidence is a vector, not a permission token

Following [GRMI-006](GRMI-006-Confidence-Scoring-Trees-for-Growing-Rules.md), the architecture separates:

- **Epistemic confidence:** how strongly the evidence supports the method's underlying claims.
- **Transfer confidence:** how well those claims and operations apply to the target task.
- **Utilization readiness:** whether a particular execution mode is permissible and worthwhile under its constraints.
- **Maturity status:** which validation obligations have actually been completed.

A method can have high source validity but low target applicability. It can also have modest transfer confidence yet be suitable for a reversible sandbox experiment. Neither situation authorizes unrestricted deployment.

A Confidence Scoring Tree may include source evidence, structural compatibility, directional flow, direct counterevidence, implementation feasibility, independent validation, resource demand, and scope coverage. Each branch records its semantics, provenance, uncertainty, and residuals.

Directional flow from [GRMI-005](GRMI-005-Directional-Flow-and-Vote-Based-Rule-Discovery.md) is a discovery signal, not a calibrated success probability. LLM judgments are provisional assessments, not independent experimental observations. Aggregation must not hide a failed hard constraint or an unknown mandatory condition.

## 6. The provisional method contract

A minimal proposal could be represented as follows. The values are illustrative and the schema is non-normative.

```yaml
proposal_id: PMP-001
version: 0.1
status: provisional
source_method: validated-source-method-v2
candidate_operation: adapt-source-method
scope:
  allowed: [offline-simulation]
  excluded: [unreviewed-production-execution]
confidence:
  source_validity: supported
  target_applicability: uncertain
  utilization_readiness: sandbox-only
  maturity: unvalidated-target
residuals:
  - id: R1
    question: Does the target constraint invalidate the source operation?
    owner: validation-bu
validation:
  baseline: existing-target-method
  acceptance: all-hard-constraints-pass-and-objective-improves
  falsification: any-hard-constraint-violation
  independent_holdout_required: true
budget:
  max_trials: 20
  max_runtime_seconds: 120
  irreversible_effects_allowed: false
relay:
  next_unit: implementation-bu
  return_to: proposal-bu
  evidence_required: true
```

The contract establishes what may be attempted, what must be observed, and when execution must stop. A receiving unit may accept, narrow, defer, or reject the proposal. It must not silently broaden its authorization.

The proposed contract complements [SPEC-006](../specs/SPEC-006-Provisional-Method-Proposal-and-Validation.md), which is intended to define more precise interface requirements.

## 7. Multi-unit method learning and relay

![Provisional Method Proposal and Brain Unit Relay](../figures/Fig-009-Provisional-Method-Proposal-and-Brain-Unit-Relay.png)

*Figure 9. Candidate multi-unit organization for growing method learning. Planned figure; not evidence of an implemented system.*

The DGML-IFL organization can be interpreted as a network of cooperating responsibilities:

| Brain Unit | Contribution to growing methods |
|---|---|
| Method Repository | Retrieve methods, lineage, applicability, and previous failures |
| Task Slicing | Localize the task component and its constraints |
| Method Proposal | Generate and rank contracted candidates |
| Engineering Implementation | Instantiate executable candidates within the contract |
| Validation and Archiving | Collect outcomes, compare baselines, and preserve evidence |
| Iterative Falsification and Localization | Identify failure mechanisms and propose structural revisions |

Question Generation and Servo capabilities can operate across these responsibilities. They need not be additional mandatory stages in every execution. A low-cost probe may be requested directly when a specific residual is already localized.

The organization is multi-center rather than a rigid pipeline. For example, validation can ask task slicing to refine a boundary, implementation can expose an infeasible operation, and the repository can return a previously rejected candidate with relevant negative evidence.

## 8. Residual-first method maturation

A failed method trial should not automatically lead to global rejection or blind parameter tuning. The failure may arise from a localized residual:

| Residual | Candidate response |
|---|---|
| Missing applicability condition | Narrow scope or add a predicate |
| Incompatible operation | Replace or adapt a method component |
| Resource mismatch | Change granularity or select a cheaper method |
| Incorrect objective | Revisit the task and acceptance contract |
| Missing evidence | Request a targeted experiment |
| Conflicting observations | Separate perspectives or investigate provenance |
| Invalid underlying claim | Reject or revise the supporting rule |

The learning object is not merely the final successful method. It includes the path from proposal to outcome: which adaptations were attempted, which assumptions failed, which experiments resolved uncertainty, and which alternatives were rejected.

Such paths can become reusable method-learning knowledge. However, a successful historical path is not automatically optimal or applicable to a new task. Its own transfer conditions require evaluation.

## 9. Active rule maturation and partner learning

A growing method may depend on a provisional rule. For example, a scheduling proposal may assume that grouping nearby requests reduces total travel cost without violating service constraints.

Rather than waiting passively for the Rule SOS to mature, the method-learning system can request controlled imitation and transfer experiments, as described in [GRMI-008](GRMI-008-Active-Rule-Maturation-through-Controlled-Imitation-and-Transfer.md).

A useful experiment may hold demand, capacity, and service constraints fixed while varying the grouping operation. The resulting evidence can support, restrict, or falsify the rule. The experiment simultaneously informs the method proposal and the Rule SOS.

This is an instance of Active Partner Intelligence Maturation (APIM): one intelligence unit uses its specialized capabilities to create informative learning opportunities for another. The partner is not required to accept favorable conclusions; negative and inconclusive outcomes must also be returned.

The distinction between Observational SOS and Validation SOS is preserved. An intervention result is linked to its experimental context, not silently merged into an undifferentiated event count.

## 10. LLM participation and evaluation method learning

An LLM can contribute to proposal generation, fallback reasoning, structural critique, confidence co-evaluation, and the discovery of missing applicability conditions. It may also assess incoming deltas before they enter an evolving Calling Graph.

For example, a digital method score may indicate a promising transfer because source and target states share several structural features. An LLM may identify an omitted constraint or a difference in objective semantics. That disagreement becomes an Evaluation Residual, not an instruction to average incompatible scores.

The system should preserve three distinct objects:

1. Evidence-derived evaluation.
2. LLM-assisted judgment and its stated basis.
3. Independently validated outcomes.

Repeated LLM judgments are not automatically independent evidence. A model must not validate its own proposal merely by restating its rationale. Raw observations remain immutable even when an LLM considers them surprising.

Over time, the system can learn which evaluation methods are useful for which task families. An Evaluation Method SOS can record the evaluation context, evaluator, predicted usefulness, observed performance, cost, and failure modes. This creates a second learning loop: learning methods and learning how to evaluate methods.

## 11. Lifecycle and constrained delta evolution

A candidate lifecycle is:

```text
Draft -> Contracted -> Accepted for bounded probing
                         |
                         v
                  Executed / observed
                         |
                         v
                 Independent evaluation
                  /       |        \
              Revise    Promote    Retire
                 |         |          |
                 +----> New version   +--> Negative knowledge
```

Additional outcomes include defer, split by applicability, and quarantine when evidence integrity is uncertain.

CDE governs changes to method components, rule predicates, scope, scoring structure, and relay contracts. A revision creates a new version with a parent reference. Evidence from an earlier version may be inherited only when its relevance to the changed components is justified.

Promotion means satisfying declared obligations within a declared scope. It is not a claim of universal correctness. Retirement preserves useful negative knowledge and prevents repeated expenditure on known failure modes. Rollback restores a prior structural version; it does not undo irreversible external effects, which must be excluded or separately governed.

## 12. Candidate decision and execution algorithm

```text
learn_method(task, budget):
    candidates = retrieve_and_generate(task)
    for p in candidates:
        attach_evidence_and_residuals(p)
        assess_typed_confidence(p)
        if not hard_constraints_allow(p):
            defer_or_reject(p)
            continue
        construct_validation_contract(p, budget)
    while budget.remaining and unresolved_candidates_exist():
        p, probe = select_admissible_informative_probe()
        if no_admissible_probe(p, probe): break
        result = execute_within_contract(p, probe)
        record_raw_outcome(result)
        assessment = independent_evaluate(p, result)
        residuals = localize_disagreement(p, assessment)
        relay_evidence_to_relevant_units(result, residuals)
        apply_versioned_lifecycle_decision(p, assessment)
        update_budget_and_stop_conditions()
    return scoped_methods_and_explicit_leftovers()
```

Probe selection can consider expected information value, potential utilization benefit, localization value, and cost, subject to hard risk limits. Where probabilities cannot be calibrated, use scenario bounds or ordinal prioritization rather than pretending a heuristic score is a probability.

The algorithm is a research skeleton. Scheduling, budget allocation, evaluator independence, and convergence behavior require explicit implementation and testing.

## 13. Bottom-up example: adapting a routing method

Consider a synthetic school-transport scheduling task. A source method groups geographically close requests before assigning vehicles. The target introduces heterogeneous vehicle capacities and maximum student ride-time constraints.

The proposal BU retrieves the source method and proposes an adaptation: preserve geographical grouping but split groups when capacity or ride-time feasibility fails. The target applicability is uncertain, and execution is restricted to simulation.

Suppose the following illustrative outcomes occur on a development instance:

| Candidate | Vehicles | Maximum ride time | Feasible? |
|---|---:|---:|---|
| Existing target baseline | 10 | 38 min | Yes |
| Unmodified transfer | 8 | 52 min | No |
| Capacity-aware adaptation | 9 | 47 min | No |
| Capacity and ride-time adaptation | 9 | 39 min | Yes |

Assume the ride-time limit is 40 minutes and all other declared hard constraints are checked. The unmodified transfer is not accepted despite its lower vehicle count. The capacity-aware revision still fails the ride-time constraint. The final revision is a promising candidate, not yet a validated general method.

The learning path localizes two distinct residuals: capacity compatibility and ride-time feasibility. A controlled comparison on additional instances, including held-out demand patterns, is required before promotion. If the improvement disappears on the holdout, the method may need a narrower scope or retirement.

The Rule SOS can receive evidence concerning the conditions under which geographical grouping helps. The Transfer SOS can retain the validated adaptation path. The Method Repository can retain the method version and its scope. These are related but non-interchangeable learning objects.

All numbers above are constructed for explanation; no routing experiment has been performed for this paper.

## 14. Competitive utilization under finite resources

Growing Method Learning should be evaluated against alternative allocation policies, not simply against an idealized mature method.

A mature-only policy may avoid some failures but incur search and waiting costs. An ungoverned early-use policy may obtain fast feedback but incur excessive losses. A governed provisional policy may exploit reversible opportunities while controlling downside. A fourth policy, random bounded probing, helps isolate the value of residual-driven selection from the value of experimentation itself.

A useful evaluation reports cumulative task utility net of execution, evaluation, and learning costs; time to first feasible method; hard-constraint violations; number of informative trials; held-out performance; and cost of unresolved residuals. Risk constraints should be reported separately rather than concealed inside a single utility score.

Competitive pressure can change the cost of waiting. It cannot make a weak claim true or authorize violation of a hard constraint.

## 15. MVP and falsifiable hypotheses

The initial MVP should use a small deterministic task family with reproducible instances, a known baseline, explicit constraints, and a limited adaptation grammar. The routing example is one candidate; a simpler synthetic scheduling problem may be preferable for the first implementation.

Compare the four policies in Section 14 under equal information access and resource budgets. Use fixed development and held-out instance sets, record random seeds where applicable, and report failures as well as successes. Ablate residual localization and partner feedback independently.

| ID | Hypothesis | Potential falsification |
|---|---|---|
| H1 | Contracted early relay reduces time to useful feasible methods | No improvement at matched risk and budget |
| H2 | Residual-directed probes resolve more relevant uncertainty per unit cost than random bounded probes | Equal or worse resolution efficiency |
| H3 | Partner feedback improves rule scope or method transfer on held-out tasks | No improvement or systematic degradation |
| H4 | Typed confidence and hard gates reduce unsafe acceptance relative to scalar-only ranking | No reduction in invalid acceptance at comparable coverage |
| H5 | Reusable learning paths improve subsequent method adaptation | No savings or worse held-out outcomes after accounting for retrieval overhead |

These hypotheses are conditional on task family and governance design. A negative result should localize the failing mechanism rather than be interpreted as a universal rejection or confirmation of method learning.

## 16. Engineering invariants

1. A provisional proposal is never silently represented as validated knowledge.
2. Hard constraints cannot be overridden by aggregate confidence or competitive pressure.
3. Every execution is authorized by an explicit scope and budget.
4. Raw outcomes and provenance are preserved independently of interpretation.
5. Negative and inconclusive outcomes remain visible to relevant learning units.
6. A method revision has explicit lineage and evidence-inheritance rules.
7. Promotion requires declared validation obligations to be satisfied.
8. LLM judgment is not substituted for independent outcome evidence.
9. Every learning loop has stopping, deferral, and retirement conditions.
10. Relay does not transfer unlimited authority or eliminate receiving-unit accountability.

## 17. Open residuals and research relay

Important unresolved questions include confidence calibration across heterogeneous tasks, optimal probe selection under uncertain information value, coordination overhead in multi-unit systems, learning-path generalization, evaluator independence, and the risk of self-reinforcing method repositories.

The proposed architecture should be compared with established approaches to automated algorithm configuration, algorithm selection, program synthesis, active learning, meta-learning, experimental design, and safe exploration. This paper does not establish novelty relative to that literature; systematic comparison remains a research task.

Internal research links (planned repository paths):

- [GRMI-007 — Growing Provisional Transfer Intelligence](GRMI-007-Growing-Provisional-Transfer-Intelligence.md)
- [GRMI-008 — Active Rule Maturation](GRMI-008-Active-Rule-Maturation-through-Controlled-Imitation-and-Transfer.md)
- [GRMI-010 — LLM-Assisted Delta Scoring](GRMI-010-LLM-Assisted-Delta-Scoring-and-Rule-Graph-Evolution.md)
- [SPEC-006 — Provisional Method Proposal and Validation](../specs/SPEC-006-Provisional-Method-Proposal-and-Validation.md)
- [EX-006 — Provisional Method Learning under Competition](../examples/EX-006-Provisional-Method-Learning-under-Competition.md)
- [EX-008 — Integrated Growing Rule and Method Learning Loop](../examples/EX-008-Integrated-Growing-Rule-and-Method-Learning-Loop.md)
- [EXT-001 — Active Partner Intelligence Maturation](../extensions/EXT-001-Active-Partner-Intelligence-Maturation.md)
- [EXT-005 — Learning the Methods of Evaluation](../extensions/EXT-005-Learning-the-Methods-of-Evaluation.md)
- [Validation Roadmap](../research/VALIDATION-ROADMAP.md)

External conceptual relay targets include DGML-IFL, MET, IBMT, SIF, CDE, AQSI, and the Method Learning Relay Pieces on generative method control, question servo, and calling-path intelligence. These relationships are proposed research connections, not claims of implemented interoperability.

## 18. Conclusion

Growing Method Learning relocates part of method maturation from isolated upstream reasoning into a governed network of proposal, implementation, validation, falsification, and structural revision. Its central object is a provisional method with an explicit confidence and validation contract. Its central learning mechanism is the conversion of unresolved residuals into informative, bounded practice.

The architecture seeks to preserve the benefits of early utilization without surrendering epistemic discipline. It also allows methods, rules, transfer knowledge, and evaluation methods to mature through reciprocal learning.

The immediate engineering priority is a small reproducible loop, not a comprehensive autonomous method-learning platform. Whether the proposed organization yields a competitive advantage is an empirical question.

> Propose what is promising. Relay what is governable. Localize what fails. Promote what survives independent validation.

---

*GRMI research series — From using mature intelligence to cultivating growing intelligence.*
