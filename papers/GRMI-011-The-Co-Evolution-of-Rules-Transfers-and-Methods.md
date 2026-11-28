# GRMI-011 — The Co-Evolution of Rules, Transfers, and Methods

**Research program:** Growing Rule and Method Intelligence (GRMI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-11-28  
**Status:** Research proposal; specification-first; empirical validation pending  
**License:** Apache-2.0

## Abstract

Rule discovery, method transfer, method learning, and evaluation are frequently treated as separate computational tasks. GRMI proposes that they can instead form a confidence-governed ecology of growing intelligence units. A rule can guide the selection of a transferable method; a controlled transfer can produce evidence that refines the rule; a transfer residual can motivate a new method; and the validation of that method can expose deficiencies in the evaluation procedure itself. These interactions create opportunities for intelligence units to actively contribute to the maturation of their partners, rather than merely consuming their completed outputs.

This paper develops a candidate architecture for such co-evolution. It combines State–Operation–State representations, Rule SOS, Transfer SOS, provisional method proposals, confidence scoring trees, active controlled imitation and transfer, LLM-assisted delta evaluation, and Constrained Delta Evolution (CDE). The architecture separates observations from interpretations, confidence from utilization readiness, and local success from transferable validity. It treats inter-unit disagreement as an addressable research residual and proposes bounded relay contracts, independent validation, and explicit retirement mechanisms to prevent mutually reinforcing errors. A bottom-up scheduling example and a comparative validation roadmap make the central hypotheses testable. No performance improvement or general intelligence capability is claimed as an established result.

**Keywords:** structural intelligence, co-evolution, growing rules, provisional transfer, method learning, active evidence acquisition, confidence governance, intelligence relay, CDE, SOS

## 1. From independent learning to co-evolution

The preceding GRMI papers establish three primary growing intelligence families:

- **Growing Rule Intelligence:** discovering, refining, testing, and governing conditional relationships.
- **Growing Transfer Intelligence:** retrieving source methods, adapting them to target states, and learning missing method deltas.
- **Growing Method Learning:** generating, composing, testing, and retaining methods and their discovery paths.

A fourth family, **Evaluation Method Learning**, studies how these intelligence units should be evaluated and how evaluation procedures themselves can improve.

The central question is not whether these families can be placed in the same software system. It is whether their interaction can generate measurable learning benefits that would be difficult or expensive to obtain through isolated development.

For example, a rule repository may possess abundant observational evidence but lack a way to resolve an ambiguous condition. A transfer engine may possess precisely the operational capability required to test that condition. A method proposal unit may then exploit the localized failure to construct an improved operation. A validation unit may discover that the original evaluation metric ignored an important constraint.

Co-evolution is therefore stronger than information exchange. It requires a traceable change in one unit's learning state attributable to a contribution from another unit, subject to independent validation.

## 2. Shared representation, distinct semantic contracts

Following [GRMI-002](GRMI-002-A-Shared-Digital-Kernel-for-Transfer-and-Syllogistic-Inference.md), a common representation is:

```text
<State A> <Operation O> <State B>
```

A candidate intelligence unit can be represented as:

```text
IU = <S, O, T, E, C, R, V>
```

Here S and T are source and target state descriptions, O is an operation or typed relationship, E is evidence, C is a confidence profile, R is an explicit residual set, and V is a validation and evolution record.

The common structure does not make the units semantically interchangeable. A strict implication requires an applicable logical contract. An empirical rule describes a relationship supported within a declared population and context. A transfer record describes an attempted operation and its outcome. A method proposal is an executable or partially specified candidate, not an observed fact. An evaluation method describes how judgments are produced and tested.

Each unit must therefore carry its type, scope, version, provenance, and applicable validation semantics. A shared kernel enables interoperability; it does not supply a shared proof.

## 3. Four interacting intelligence families

| Family | Primary learning object | Typical residual | Contribution to partners |
|---|---|---|---|
| Rule | Conditional relationship and scope | Hidden condition, counterexample | Applicability guidance and testable predictions |
| Transfer | Source-to-target operation adaptation | Missing delta, incompatible state | Controlled trials and localized failures |
| Method | Operation, composition, discovery path | Missing step or ineffective strategy | Improved operations and alternative hypotheses |
| Evaluation | Measurement and judgment procedure | Miscalibration, missing criterion | Better tests, scoring and acceptance contracts |

These families are functional roles rather than mandatory physical modules. A single Brain Unit may implement several roles; several Brain Units may jointly implement one role. The MVP should preserve the interfaces before introducing distributed execution.

## 4. A directed ecology of learning contributions

The proposed ecology contains six principal cross-family learning relationships.

### 4.1 Rule to transfer

A rule supplies an applicability hypothesis for selecting a source state, a method, or a target family. It can narrow a search space, prioritize candidates, and identify conditions requiring inspection. A provisional rule may guide exploration without authorizing unrestricted execution.

### 4.2 Transfer to rule

A controlled transfer produces a new observation under recorded conditions. Its success, failure, or partial success can support, challenge, or narrow a rule. The transfer engine should preserve the distinction between a failed operation and a falsified rule: an implementation defect may explain the failure without invalidating the relationship.

### 4.3 Transfer to method

When a source method fails in a target state, the difference between expected and observed outcomes may localize a missing operation, constraint, or representation. The residual becomes a method-learning task rather than merely a failed retrieval.

### 4.4 Method to transfer

A newly validated method or method delta expands the transfer repository. Its applicability remains bounded by the conditions under which it was tested. A method that succeeds in one target is not automatically transferable to the entire target family.

### 4.5 Rule to method and method to rule

Rules can constrain method generation and suggest useful decompositions. Conversely, method experiments can reveal previously unobserved relationships, including interactions among conditions. Such relationships enter Rule SOS as candidate evidence, not automatically as mature rules.

### 4.6 Evaluation to all families and back

Evaluation methods determine whether apparent improvements are real, relevant, and reproducible. The other families supply cases that expose missing criteria, inconsistent judgments, or costly evaluation procedures. Evaluation methods consequently become learning objects in their own right.

```mermaid
flowchart TD
    R[Growing Rule Intelligence] <--> T[Growing Transfer Intelligence]
    T <--> M[Growing Method Learning]
    M <--> R
    E[Evaluation Method Learning] <--> R
    E <--> T
    E <--> M
    V[Independent Validation] --> E
    V --> R
    V --> T
    V --> M
```

*Figure 1. Conceptual co-evolution topology. Arrows represent typed learning contributions, not proof or unconditional authority. The diagram is inline; no additional figure asset is required.*

## 5. Active Partner Intelligence Maturation

A passive relay delivers an available result to another unit. An active maturation relay begins with a partner's unresolved residual and deliberately selects an action that may help resolve it.

The proposed Active Partner Intelligence Maturation (APIM) mechanism has five steps:

1. Receive an addressable partner residual and its evidence requirements.
2. Determine whether the receiving unit possesses a relevant comparative advantage.
3. Propose a bounded learning contribution, including cost and expected information value.
4. Execute only under the applicable validation and utilization contract.
5. Return observations, failures, limitations, and provenance to the requesting partner.

For example, Rule SOS may ask Transfer SOS to test whether a suspected condition is necessary. Transfer SOS retrieves matched target states and proposes controlled imitation experiments. The resulting evidence may strengthen the rule, split it into narrower rules, or reject it.

APIM is not a requirement that every unit continuously assist every other unit. Assistance competes for limited resources and must be prioritized by expected learning value. A unit may decline a request, propose a cheaper alternative, or relay it to a more capable partner.

See [EXT-001](../extensions/EXT-001-Active-Partner-Intelligence-Maturation.md) for the planned generalization beyond the GRMI ecology.

## 6. Confidence-governed provisional relay

A mature-only architecture delays collaboration until a unit has completed its own validation. A provisional relay architecture permits earlier cooperation while explicitly restricting what the recipient may do.

A relay contract should distinguish:

- Epistemic confidence: support for the stated relationship or claim.
- Transfer confidence: support for applying an operation to the declared target.
- Utilization readiness: whether a specified action is permitted under its risk and resource constraints.
- Maturity status: the lifecycle state of the artifact under its validation policy.

A high score in one dimension cannot compensate for a failed mandatory safety or validity gate. Scores are not probabilities unless calibrated for that interpretation.

```yaml
relay_id: relay-001
source_unit: rule-sos
recipient_unit: transfer-sos
artifact_type: provisional_rule
artifact_version: r17-v2
scope: synthetic-routing-instances
requested_contribution: matched_transfer_experiment
confidence:
  epistemic: provisional
  transfer: unknown
  utilization_readiness: sandbox_only
  maturity: growing
residuals:
  - effect_of_capacity_slack
allowed_actions:
  - offline_simulation
  - matched_instance_comparison
forbidden_actions:
  - production_dispatch
validation:
  independent_reviewer_required: true
  outcome_metric: feasible_vehicle_count
  retain_negative_results: true
budget:
  max_trials: 40
stop_conditions:
  - budget_exhausted
  - invalid_experimental_design
  - sufficient_evidence_for_next_decision
```

This is an illustrative interface, not a finalized schema. The relay carries both the intelligence and the conditions under which it may be used. Downstream units must not silently widen its scope.

## 7. Observational and validation planes

Rule SOS may accumulate heterogeneous events over time. Their relationships can be affected by selection, context, temporal ordering, common causes, and incomplete observations. Transfer SOS can sometimes produce more directly interpretable records because an operation is deliberately applied and its outcome measured.

GRMI therefore proposes two linked organizational planes:

- **Observational SOS:** broad discovery, directional flow, weak evidence, candidate relationships, and unresolved context.
- **Validation SOS:** controlled or otherwise independently assessed outcomes with explicit protocols, comparison conditions, and limitations.

The second plane does not replace the first. Observational evidence guides experimental selection; validation evidence refines observational interpretations. Both retain links to original events and their provenance.

A transfer experiment is not automatically causal evidence. Its evidential value depends on the design, measurement validity, comparability, interference, and external validity. A simulation result must remain distinguishable from a field observation.

The architecture is a candidate application of Multi-Plane Organizational Intelligence: distinct organizations of evidence share an underlying event ledger while supporting different computational objectives.

## 8. Residual-first coordination

A residual is an explicit difference between a desired or expected state and the evidence-supported current state. In co-evolution, residuals also serve as coordination objects.

| Residual | Candidate owner | Possible contribution |
|---|---|---|
| High directional flow but weak direct support | Rule discovery | Inspect denominators and event provenance |
| Unknown target applicability | Transfer | Run a bounded target experiment |
| Repeated transfer failure | Method learning | Generate a constrained method delta |
| Conflicting SI and LLM judgments | Evaluation | Audit criteria and seek discriminating evidence |
| Successful trials with poor generalization | Rule and transfer | Refine scope and test held-out state families |

The owner is responsible for advancing or explicitly relaying the residual, not necessarily for solving it alone. A residual should have an identifier, scope, dependency list, priority, and resolution criteria. Multiple units may contribute without duplicating the same underlying evidence.

Question generation, including AQSI-style mechanisms, can transform a residual into a discriminating question: which next observation would most effectively distinguish competing explanations?

## 9. Selecting the next learning contribution

For a candidate contribution a, an illustrative priority function is:

$$
J(a)=w_I I(a)+w_L L(a)+w_U U(a)-w_C C(a)-w_R R(a).
$$

I denotes expected information gain, L expected localization value, U expected utilization benefit, C resource cost, and R risk. Components must be defined on compatible scales or treated as a multi-objective vector. The weights are policy choices, not universal constants.

Hard constraints precede ranking: unauthorized, irreversible, or inadequately controlled actions are excluded even if their estimated score is high. Where information gain cannot be estimated reliably, simple heuristics such as matched comparisons and unresolved high-impact residuals are preferable to invented precision.

A practical scheduler should also reserve a limited exploration budget for alternative explanations. Otherwise, the system may repeatedly select experiments that confirm its current favored rule.

## 10. Evaluation method learning and LLM participation

LLMs may assist by proposing hidden perspectives, critiquing edge semantics, identifying missing evaluation branches, suggesting discriminating experiments, and comparing method proposals. Their participation can occur when an incoming delta is interpreted, not only after a rule has been extracted.

The raw observation ledger remains independent of LLM judgment. An LLM output is an interpretation or proposal, not an additional independent observation. Repeated judgments by similar models must not be counted as independent evidence merely because they are separate calls.

An Evaluation Method SOS may retain records of the form:

```text
<Evaluation Scene> <Evaluation Method> <Validated Evaluation Outcome>
```

Such records enable on-demand retrieval of evaluation procedures appropriate to a particular scene. A candidate progression is:

```text
LLM-assisted judgment
  -> explicit evaluation hypothesis
  -> independent comparison and validation
  -> reusable evaluation method
  -> optional digital plugin
```

A digital plugin is appropriate only when its operational semantics and acceptance tests are sufficiently stable. Some evaluation tasks may continue to require contextual judgment. The system should learn when to call the LLM, not assume that every node benefits from an LLM call.

## 11. CDE-governed joint evolution

Let the system state be X_t = (R_t, T_t, M_t, Q_t), representing rule, transfer, method, and evaluation repositories. Let L_t be an append-only evidence ledger. A conceptual update is:

$$
X_{t+1}=\operatorname{CDE}(X_t,\Delta_t;L_{t+1},K_t).
$$

Here Delta_t is a proposed typed change and K_t is the applicable constraint set. This is an architectural abstraction, not a proven convergence equation.

Candidate changes include adding a condition, splitting a rule, introducing a method delta, revising an evaluation criterion, restricting utilization, or retiring a contradicted artifact. Structural changes should be versioned and reversible where feasible. Rolling back an interpretation must not erase the observation that motivated it.

A change in one family may invalidate dependent artifacts in another. For example, narrowing a rule's scope should trigger re-evaluation of transfers that relied on the previous scope. Dependency-aware invalidation is essential to prevent stale confidence from propagating through the ecology.

Promotion requires the relevant independent validation gate; retirement remains available even for previously mature units.

## 12. Bottom-up example: synthetic school transport scheduling

Consider an offline vehicle-routing benchmark with synthetic passenger demand, capacity limits, and maximum journey durations. No real student data or live dispatch is required.

A Rule SOS proposes that merging nearby routes reduces vehicle count. Observational records suggest the relationship but do not establish its scope. Transfer SOS retrieves a route-merging operation and tests it on matched synthetic instances. Method learning investigates failures, while evaluation checks feasibility before counting a reduction as a success.

The following values are hypothetical illustrations, not experimental results:

| Matched group | Trials | Feasible vehicle reductions | Infeasible merges | Feasible, no reduction |
|---|---:|---:|---:|---:|
| High capacity slack | 20 | 16 | 2 | 2 |
| Low capacity slack | 20 | 5 | 11 | 4 |

The illustrative pattern suggests a residual associated with capacity slack. It does not establish causation unless the comparison design supports that conclusion. Other variables, including route duration and time windows, may explain the difference.

A possible co-evolution sequence is:

1. Rule learning proposes a narrower hypothesis involving capacity slack.
2. Transfer learning requests matched tests that vary slack while controlling other relevant conditions.
3. Method learning proposes a capacity-aware merge operation with a feasibility check and a repair step.
4. Evaluation learning identifies maximum passenger journey duration as a mandatory criterion omitted from an earlier score.
5. CDE records the new method and evaluation versions and invalidates incompatible prior acceptance decisions.
6. Independent held-out instances test the revised rule and method before promotion.

The result may be a better rule, a better method, a better evaluation procedure, or a justified rejection. The learning loop must recognize all four as legitimate outcomes. It must not reward a lower vehicle count achieved by violating passenger constraints.

## 13. Multi-center Brain Unit relay

The DGML-IFL architecture supplies a useful functional decomposition: method repository, problem slicing, proposal, engineering execution, validation and archiving, and iterative falsification/localization. GRMI does not require these functions to execute in a rigid serial order.

A proposal unit may request a rule applicability check before generating a method. A validation unit may initiate a new question. A transfer unit may discover a residual that returns directly to problem slicing. An evaluation unit may challenge the acceptance criteria of a completed experiment.

Multi-center coordination is compatible with Two-Ways CCC: one unit's proposed interpretation can be challenged by another unit's constraint or evidence structure. Boolean-compositional CCC expressions may represent compound acceptance or opposition conditions, provided unknown evidence is not treated as classical negation. See [EXT-002](../extensions/EXT-002-Boolean-Compositional-Two-Ways-CCC.md).

The engineering objective is a bounded, traceable network of learning contributions rather than an unrestricted conversation among agents.

## 14. Candidate orchestration algorithm

```python
def co_evolution_step(system, incoming_event, budget):
    event_id = system.ledger.append(incoming_event)
    interpretations = system.evaluate_delta(event_id, on_demand_llm=True)
    system.stage_interpretations(interpretations)
    residuals = system.localize_residuals(interpretations)
    requests = system.generate_learning_requests(residuals)
    candidates = system.find_partner_contributions(requests)
    eligible = [a for a in candidates if system.contract_allows(a)]
    for action in system.prioritize(eligible, budget):
        if not budget.reserve(action.cost_limit):
            continue
        result = system.execute_bounded(action)
        result_id = system.ledger.append(result.observation)
        assessment = system.independent_validate(result_id, action.contract)
        delta = system.propose_typed_delta(result_id, assessment)
        if system.cde_conforms(delta):
            system.commit_versioned(delta)
            system.invalidate_stale_dependencies(delta)
        else:
            system.retain_open_residual(delta)
        budget.settle(result.resource_use)
    return system.snapshot_with_open_residuals()
```

The pseudocode specifies responsibilities rather than an implementation. Independent validation means separation from proposal incentives and appropriate evidence controls; it does not necessarily require a separate physical process. Execution errors, budget exhaustion, and unavailable validators must yield explicit pending or failed states rather than silent promotion.

## 15. Failure modes and governance invariants

Co-evolution can amplify error as readily as intelligence. A rule can recommend a biased experiment; the resulting biased evidence can strengthen the rule; a method generator can optimize the same flawed criterion; and an LLM evaluator can endorse the entire loop.

The proposed safeguards are:

1. Preserve raw observations and their provenance independently of interpretations.
2. Count a shared evidence event only once within an evidence aggregation contract.
3. Distinguish candidate discovery scores from validated probabilities and causal claims.
4. Keep utilization permission separate from maturity.
5. Preserve negative, null, and inconclusive outcomes.
6. Require independent or held-out validation for promotion.
7. Version evaluation methods and record which version judged each artifact.
8. Propagate dependency invalidation after scope or criterion changes.
9. Bound experiments by explicit cost, risk, and stopping contracts.
10. Reserve resources for alternative hypotheses and counterexamples.
11. Permit abstention, rollback, restriction, and retirement.
12. Do not allow partner consensus alone to substitute for external evidence.

These are proposed conformance requirements. They do not establish that a compliant system will converge or improve in every environment.

## 16. MVP and comparative validation

A minimal implementation needs only a synthetic task generator, an event ledger, a typed rule repository, a transfer executor, a small method-delta grammar, and a validator. LLM assistance can be introduced as an optional plugin after the digital baseline is operational.

Compare four configurations under matched resource budgets:

| Configuration | Learning interaction |
|---|---|
| A | Isolated rule, transfer, and method learning |
| B | Passive relay of mature artifacts |
| C | Confidence-governed provisional relay |
| D | Configuration C plus residual-driven APIM and evaluation learning |

Use identical task distributions, predeclared metrics, repeated seeds, and held-out state families. Report total compute and experiment costs, including LLM calls and failed trials. An additional ablation can disable evaluation-method updates in D to distinguish APIM benefits from evaluation learning benefits.

Primary metrics include time to validated improvement, feasible task utility, rule prediction quality on held-out cases, transfer success under declared constraints, residual resolution cost, false promotion rate, and cumulative violations. Report uncertainty and failure cases rather than only best runs.

A system that improves faster but promotes more invalid artifacts has not necessarily demonstrated a net advantage. The acceptance criteria should specify this trade-off before testing.

## 17. Testable hypotheses and open residuals

| ID | Hypothesis | Potential falsifier |
|---|---|---|
| H-011-A | Typed cross-family relay reduces cost to validated improvement relative to isolated learning. | Equal or greater cost without quality gain under matched budgets. |
| H-011-B | Residual-driven controlled transfer improves rule scope discovery relative to random probing. | No improvement on held-out scope identification at equal cost. |
| H-011-C | Governed provisional relay reduces time to useful validated methods without unacceptable false promotion. | Faster proposals but no validated benefit, or excessive violations. |
| H-011-D | Evaluation method learning reduces repeated acceptance errors. | Persistent or increased error on independently judged cases. |
| H-011-E | Dependency-aware CDE reduces stale-confidence propagation. | No reduction in invalid downstream reuse relative to versioning baseline. |

Open residuals include the optimal granularity of relay objects, estimation of partner learning value, scheduling under limited resources, evidence dependence across planes, evaluation drift, and stability of mutually adaptive repositories. It is also unclear when a tightly integrated architecture outperforms simpler independent modules.

The broader Structural Intelligence Compositional Scaling Hypothesis suggests that reusable intelligence units create additional candidate learning relationships as their diversity grows. Candidate relationships are not equivalent to useful capabilities. Their discovery, validation, and maintenance costs must be measured. See [EXT-008](../extensions/EXT-008-Structural-Intelligence-Compositional-Scaling-and-Discovery.md).

## 18. Research positioning and relay

Relevant established research areas include inductive rule learning, active learning, experimental design, transfer learning, meta-learning, multi-agent learning, and adaptive evaluation. GRMI does not claim to originate these areas. Its proposed contribution is the particular integration of typed SOS evidence, provisional utilization contracts, residual-driven partner maturation, and constrained cross-family evolution. A systematic literature comparison remains pending.

The following planned repository documents provide complementary entry points:

- [GRMI-003 — Transfer SOS versus Rule SOS](GRMI-003-Transfer-SOS-versus-Rule-SOS.md)
- [GRMI-006 — Confidence Scoring Trees](GRMI-006-Confidence-Scoring-Trees-for-Growing-Rules.md)
- [GRMI-008 — Active Rule Maturation](GRMI-008-Active-Rule-Maturation-through-Controlled-Imitation-and-Transfer.md)
- [GRMI-009 — Growing Method Learning](GRMI-009-Growing-Method-Learning-and-Provisional-Method-Proposals.md)
- [GRMI-010 — LLM-Assisted Delta Scoring](GRMI-010-LLM-Assisted-Delta-Scoring-and-Rule-Graph-Evolution.md)
- [GRMI-012 — Engineering Growing Intelligence](GRMI-012-Engineering-Growing-Intelligence-under-Confidence-Governance.md)
- [SPEC-008 — Growing Intelligence Lifecycle and Relay](../specs/SPEC-008-Growing-Intelligence-Lifecycle-and-Relay.md)
- [EX-008 — Integrated Growing Rule and Method Learning Loop](../examples/EX-008-Integrated-Growing-Rule-and-Method-Learning-Loop.md)
- [Validation Roadmap](../research/VALIDATION-ROADMAP.md)

Links follow the planned repository structure; some targets may not yet exist. Cross-repository relay candidates include IBMT, DGML-IFL, SIF, CDE, UIERU, and Multi-Plane Organizational Intelligence. These are conceptual integration directions, not assertions of implemented interoperability.

## 19. Conclusion

Growing intelligence need not be confined to the internal learning process of a single unit. Rules can guide transfers; transfers can actively test rules; transfer residuals can generate methods; methods can reveal new relationships; and evaluation can improve through the failures of all three. The resulting ecology may enable intelligence units to help their partners mature while improving their own capabilities.

The value of this ecology depends on the quality of its evidence and governance, not merely the number of connections. Provisional relay must remain bounded, independent validation must remain authoritative, and the possibility of rejection must remain open. Co-evolution is a research hypothesis to be tested through comparative, bottom-up experiments.

> **Learn from the partner. Learn for the partner. Validate the contribution. Govern the co-evolution.**

From using mature intelligence to cultivating growing intelligence — together.
