# GRMI-008 — Active Rule Maturation through Controlled Imitation and Transfer

**Research program:** Growing Rule and Method Intelligence (GRMI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-11-28  
**Status:** Conceptual research paper; candidate architecture and testable hypotheses  
**License:** Apache-2.0

## Abstract

Rule discovery in an observational State–Object–Servo (SOS) environment is frequently burdened by hidden perspectives, heterogeneous event semantics, dependent evidence, and incomplete counterexamples. In contrast, a controlled imitation or transfer operation can often be evaluated against an explicit target, a known intervention, and a declared validation contract. This difference motivates Active Rule Maturation through Controlled Imitation and Transfer (ARM-CIT): an architecture in which a transfer intelligence actively designs and executes bounded experiments to help a growing rule intelligence acquire more discriminating evidence. Rather than waiting for naturally occurring events to mature a rule, the system identifies an unresolved structural residual, retrieves suitable source and target states, proposes a controlled operation, and returns independently evaluated outcomes to the Rule SOS. Positive, negative, and inconclusive outcomes can all contribute to structural learning. The architecture integrates Confidence Scoring Trees, Autonomous Questioning Structural Intelligence (AQSI), Imitation-Based Method Transfer (IBMT), Constrained Delta Evolution (CDE), and the Brain Unit relay of Dynamic and Growing Method Learning through Iterative Falsification and Localization (DGML-IFL). It further motivates Active Partner Intelligence Maturation (APIM), in which one intelligence deliberately employs its comparative advantage to improve the learning conditions of another. The proposed architecture does not eliminate causal ambiguity or guarantee successful transfer. Its central hypothesis is that, where informative and sufficiently controlled experiments are feasible, residual-directed evidence acquisition can improve rule maturation efficiency relative to passive observation or undirected experimentation.

**Keywords:** structural intelligence; active learning; rule discovery; controlled transfer; SOS; residual localization; experimental design; provisional intelligence; confidence governance; method learning; partner maturation.

## 1. From evidence processing to evidence acquisition

A conventional rule-learning system receives observations and attempts to extract regularities. Its intelligence is primarily expressed through the quality of its interpretation of available evidence. A growing intelligence may additionally influence which evidence becomes available.

This distinction is particularly important when observations accumulate without resolving the uncertainty that matters. A large number of events may reinforce an already well-supported context while leaving a critical boundary untested. More evidence is not necessarily more informative evidence.

GRMI therefore distinguishes three learning modes:

1. Learning from events that have already occurred.
2. Actively searching for existing events that can resolve a question.
3. Designing and carrying out permissible events whose outcomes can resolve a question.

The third mode is the focus of this paper. It is not the manufacture of favorable evidence. It is the design of informative conditions under which genuine evidence can be obtained, including evidence that rejects the proposed rule.

> Do not only improve the intelligence that processes evidence. Improve the intelligence that obtains evidence.

## 2. Why Transfer SOS and Rule SOS have different maturation costs

Consider a source state, an operation, and an observed target state:

```text
<State A> -- <Operation O> --> <State B>
```

In a controlled transfer setting, the operation is recorded, the intended target is declared, and an evaluation method can compare the observed outcome with that target. This does not guarantee that all confounding factors are removed, but it can make the validation question relatively well defined.

An observational Rule SOS may instead contain a heterogeneous collection of transitions that appear to support `A -> B`. The transitions may arise from different subjects, environments, operations, time horizons, and measurement definitions. Some may be duplicates or consequences of a common cause. Others may be incompatible with the candidate rule's scope.

The distinction is therefore one of evidence contracts rather than graph syntax:

| Dimension | Observational Rule SOS | Controlled Transfer SOS |
|---|---|---|
| Event origin | Naturally occurring or historical | Deliberately selected or executed |
| Operation identity | Sometimes unknown | Explicitly recorded where feasible |
| Target criterion | May emerge during discovery | Declared before evaluation |
| Context | Heterogeneous, partly hidden | Selected, measured, or constrained |
| Negative evidence | Often missing or ambiguous | Can be deliberately sought |
| Main task | Discover and refine candidate rules | Evaluate a bounded transfer claim |

The distinction is not absolute. An observational record can be exceptionally clean, and a transfer experiment can be poorly controlled. ARM-CIT seeks to exploit the difference when it actually exists.

See [GRMI-003](GRMI-003-Transfer-SOS-versus-Rule-SOS.md) for the underlying evidence architecture.

## 3. The ARM-CIT hypothesis

Let a provisional rule be represented as

$$
r_t = (A, B, K_t, E_t, C_t, R_t, V_t),
$$

where $K_t$ is the current applicability context, $E_t$ the evidence references, $C_t$ the typed confidence assessment, $R_t$ the unresolved residuals, and $V_t$ the validation history.

The rule may have emerged from directional flow, direct observations, an LLM proposal, or a previously validated method. Its origin does not establish its truth.

ARM-CIT proposes a transformation of the learning task:

```text
Observational Rule Discovery
    -> Localized Rule Residual
    -> Controlled Transfer Question
    -> Bounded Experiment
    -> Independently Evaluated Outcome
    -> Rule Refinement / Rejection / Promotion
```

The transformation is partial. It applies only to residuals for which an informative experiment can be constructed and ethically and operationally executed. Unresolved observational, causal, or external-validity questions remain explicit.

![Fig-008 — Active Rule Maturation through Controlled Transfer](../figures/Fig-008-Active-Rule-Maturation-through-Controlled-Transfer.png)

*Figure 8. Proposed bidirectional relay between growing Rule SOS and controlled Transfer SOS. The figure is a planned companion asset.*

## 4. Residual-first experimental question generation

The next experiment should not merely repeat the most successful previous transfer. It should address a consequential uncertainty.

A Confidence Scoring Tree can expose residuals such as:

- insufficient independent support;
- an untested subgroup or boundary condition;
- a possible hidden prerequisite;
- ambiguity between temporal succession and causal effect;
- disagreement between digital evaluation and LLM judgment;
- a contradiction between two apparently comparable transitions;
- instability after a change in environment or definition.

AQSI converts a selected residual into an addressable question. For example, a provisional rule `A -> B` may be refined into the competing hypotheses `A -> B` and `A AND C -> B`. The useful question is then whether changing or selecting the condition C changes the observed outcome under otherwise comparable circumstances.

A question object should identify the rule version, residual identifier, competing hypotheses, observable discriminator, feasible state family, required controls, and stopping condition. This makes a question a relayable computational object rather than an informal request for more data.

## 5. State Family Trees as experiment-addressing structures

A State Family Tree organizes related states by declared perspectives. It can support retrieval of a familiar positive case, a near-boundary case, and a candidate counterexample.

Suppose a source state $A_0$ supports operation $O$ and target $B$. A transfer intelligence may retrieve:

- $A_1$: a close relative expected to preserve the known applicability conditions;
- $A_2$: a state near a suspected applicability boundary;
- $A_3$: a state differing in a condition hypothesized to be necessary.

These are experimental roles, not predetermined outcomes. A negative-test state may unexpectedly succeed; that result is informative and may refute the hypothesized boundary.

A family relationship is also not proof of logical subsumption or causal comparability. The perspective, distance measure, inherited constraints, and remaining differences must be recorded. Multi-perspective indexing can expose a state that is close along one dimension but distant along another.

The family tree is thus an experiment-addressing structure. Its value depends on whether its organization helps locate informative and feasible contrasts.

## 6. Controlled imitation and transfer as an experimental operator

IBMT supplies the candidate operation and its transfer adaptation. Let

$$
O_i = O_0 \oplus \Delta O_i,
$$

where $\oplus$ denotes a typed method composition, not necessarily arithmetic addition. The adaptation may alter a parameter, substitute a submethod, or change an applicability guard.

A critical experimental distinction is whether the test concerns the original operation or the adapted operation. If both the state and method change, the outcome cannot automatically be attributed to the state difference alone.

ARM-CIT therefore distinguishes:

- **Fixed-operation contrast:** hold the method constant and vary a declared state condition.
- **Fixed-state contrast:** compare method variants under comparable target conditions.
- **Adapted-transfer test:** evaluate a specified state–method combination as a joint claim.
- **Factorial or sequential contrast:** vary multiple dimensions under a design capable of separating at least some of their effects.

Where randomization, matched controls, repeated trials, or independent replication are possible, they should be considered. Where they are not possible, the interpretation must remain appropriately limited.

## 7. Experiment selection under bounded resources

Not every residual deserves immediate experimentation. A proposed selection objective is

$$
J(e)=\alpha I(e)+\beta L(e)+\gamma U(e)-\lambda C(e)-\mu H(e),
$$

where $I$ is expected information gain, $L$ is expected localization value, $U$ is anticipated operational utility, $C$ is experiment cost, and $H$ is expected harm or disruption. The coefficients express a declared policy and require calibration or sensitivity analysis. These quantities are candidate estimates, not measured facts before execution.

If a defensible probabilistic model is available, information gain may be estimated from expected posterior entropy reduction. Otherwise, an ordinal rubric can rank candidate experiments without pretending to have calibrated probabilities.

Hard safety, authorization, and reversibility constraints precede this objective. An experiment with high predicted information value must still be rejected when it violates a hard constraint. A no-experiment decision is valid when no admissible candidate is sufficiently informative.

This selection mechanism links AQSI question generation, On-Demand Servo retrieval, and method planning. The goal is to find the next useful experiment, not to enumerate every possible state–operation combination.

## 8. Candidate experiment contract

The following illustrative interface separates hypotheses, intervention, evaluation, and governance. It is not a finalized implementation schema.

```yaml
experiment_id: arm-cit-001
rule_ref: rule-17@v3
residual_ref: residual-hidden-prerequisite
hypotheses:
  - A_implies_B_within_K
  - A_and_C_imply_B_within_K
source_state_ref: state-A0
target_state_refs: [state-A1, state-A2, state-A3]
operation_ref: method-O@v2
adaptation_ref: none
comparison_design: matched_state_contrast
controls:
  - fixed_operation_version
  - comparable_measurement_window
  - recorded_context_differences
outcome_contract:
  primary_metric: declared_target_metric
  success_criterion: preregistered_threshold
  possible_results: [support, counterevidence, inconclusive]
  evaluator_ref: independent-validator-v1
execution_governance:
  environment: sandbox
  authorization_required: true
  cost_budget: declared_before_execution
  stop_conditions: [budget_exhausted, invariant_violation]
  rollback_required: true
status: proposed
```

A proposal is not an executed experiment. An executed experiment is not necessarily a valid experiment. A valid outcome is not necessarily support for the rule. Each transition must be represented separately.

See [SPEC-005](../specs/SPEC-005-Controlled-Imitation-and-Transfer-Experiment.md) for the planned normative interface.

## 9. Two-plane evidence organization

ARM-CIT preserves two complementary organizational planes:

```mermaid
flowchart TD
    O[Observational Rule SOS] --> R[Residual localization]
    R --> Q[Question and experiment proposal]
    Q --> G{Admissible experiment?}
    G -->|Yes| T[Controlled Transfer SOS]
    G -->|No| W[Deferred residual]
    T --> V[Independent outcome evaluation]
    V --> E[Typed evidence relay]
    E --> D[CDE rule evolution]
    D --> O
    V --> M[Transfer method refinement]
    M --> Q
```

The observational plane supplies breadth, candidate rules, naturally occurring exceptions, and emerging perspectives. The validation plane supplies targeted evidence under explicit contracts. Neither plane should erase the other.

A shared evidence identifier can link the same underlying event across planes without counting it twice. The provenance of the experiment, selection policy, operation version, and evaluation method must survive the relay.

This organization is consistent with Multi-Plane Organizational Intelligence: distinct planes can maintain different algorithms and semantics while exchanging typed evidence at controlled interfaces.

## 10. Bottom-up example: learning a scheduling rule

Consider a synthetic school-transport scheduling environment. An observational Rule SOS suggests that merging two geographically adjacent routes reduces the number of vehicles required. However, adjacent routes may differ in capacity, school arrival windows, and maximum student ride duration.

Define A as geographic adjacency and B as a feasible reduction of one vehicle. Let C denote compatible capacity and time-window conditions. The provisional rule is `A -> B`; the candidate refinement is `A AND C -> B`.

A controlled transfer intelligence retrieves matched synthetic route pairs and applies a fixed merge-and-validate operation. The following numbers are constructed for illustration, not empirical findings.

| Experimental group | Trials | Feasible vehicle reduction | Infeasible or no reduction |
|---|---:|---:|---:|
| Adjacent, compatible | 20 | 18 | 2 |
| Adjacent, incompatible | 20 | 3 | 17 |

The contrast suggests that compatibility may be an important perspective. It does not prove that C is sufficient, necessary, or causal in all routing environments. The groups may differ in other respects, and the deliberately balanced sample does not estimate the natural prevalence of compatibility.

The two failures in the compatible group remain residuals. The three successes in the incompatible group also require investigation: the compatibility definition may be too coarse, or a valid alternative arrangement may exist.

The next experiment can isolate capacity from time-window compatibility rather than treating C as a single opaque Boolean condition. The system may eventually learn a compositional applicability expression or a more useful variable-granularity definition.

Operational constraints must be evaluated independently of vehicle reduction. A reduction that violates a ride-duration limit is not a successful transfer under this contract. Real student transportation is outside this synthetic MVP and would require separate authorization, safety evaluation, and external validation.

## 11. From outcomes to rule evolution

The experiment returns a typed evidence delta rather than an unconditional confidence increment.

Possible CDE operations include:

| Outcome | Candidate structural action |
|---|---|
| Repeated support within scope | Strengthen the scoped evidence record |
| Localized counterexample | Add a guard or split a rule hypothesis |
| Contradictory valid outcomes | Discover a missing perspective |
| Failed measurement or control | Revise the experiment, not the rule score |
| Broad replicated counterevidence | Retire or substantially revise the rule |
| No discriminating information | Retain the residual and reconsider experiment selection |

All structural changes require versioning, provenance, and an explicit validation decision. Refinement on the same examples used for discovery must not be confused with independent confirmation. A refined rule should be tested on held-out cases or independently generated trials.

A rule may become more accurate while covering fewer states. Confidence, coverage, complexity, and utilization readiness must therefore be assessed separately.

## 12. Confidence Scoring Tree and LLM co-evaluation

The Confidence Scoring Tree should retain separate branches for direct support, counterevidence, evidence independence, scope coverage, experimental quality, directional flow, and stability. The new experiment updates only the branches it actually informs.

An LLM may help propose hidden conditions, critique matching assumptions, identify measurement ambiguities, suggest a cheaper discriminating test, or evaluate whether a proposed graph delta changes edge semantics. These are useful candidate judgments, especially when a digital evaluator lacks a mature perspective.

LLM judgments are not experimental outcomes. They must be stored separately from raw observations and independently validated scores. An LLM's agreement with a rule must not be counted as an additional observed success. Disagreement between the LLM and the digital evaluator can instead become an Evaluation Residual and motivate a new question.

The raw event layer remains append-only or otherwise audit-preserving. The interpretation layer and evolving Rule Calling Graph may be revised through CDE. See [GRMI-006](GRMI-006-Confidence-Scoring-Trees-for-Growing-Rules.md) and the planned [GRMI-010](GRMI-010-LLM-Assisted-Delta-Scoring-and-Rule-Graph-Evolution.md).

## 13. Active Partner Intelligence Maturation

ARM-CIT reveals a broader form of intelligence cooperation. A transfer intelligence can use its ability to retrieve related states, adapt operations, and execute bounded experiments to improve the evidence conditions of a rule intelligence. The rule intelligence, in return, can provide more reliable applicability guards and better source-selection criteria for transfer.

This is a candidate instance of Active Partner Intelligence Maturation (APIM). It differs from merely delivering an answer or passing a completed method to another unit. The helping unit deliberately creates a learning opportunity for its partner.

The partner retains responsibility for interpreting and validating the returned evidence. Assistance must not become unilateral authority over the partner's confidence or maturity status.

The same pattern may extend to a validation unit designing counterexamples for a proposal unit, or a question-generation unit targeting residuals in a method repository. Such extensions are hypotheses rather than demonstrated universal properties. See [EXT-001](../extensions/EXT-001-Active-Partner-Intelligence-Maturation.md).

## 14. DGML-IFL Brain Unit relay

A minimal division of responsibilities is:

| Brain Unit | Input | Output |
|---|---|---|
| Rule discovery | Observational graph | Provisional rule and residuals |
| Question generation | Prioritized residual | Discriminating question |
| Servo and planning | Question and state families | Feasible experimental candidates |
| Method proposal | Candidate source and target | Provisional transfer contract |
| Execution | Authorized contract | Raw outcome and trace |
| Validation and IFL | Outcome and evaluation contract | Typed evidence, falsification, localization |
| Repository governance | Evidence delta | Versioned rule and method updates |

These are logical responsibilities, not a requirement for seven separate agents. A small MVP may implement them as functions in one process. Independence of validation is a governance property, not merely a count of agents or LLM calls.

The proposal unit need not solve every residual before relaying a method. It must expose the unresolved conditions and obtain authorization for the bounded experiment. This allows early utilization without prematurely declaring maturity.

## 15. Candidate algorithm

```text
function mature_rule(rule_id, budget):
    while budget remains:
        r = load_current_rule(rule_id)
        residual = select_actionable_residual(r.scoring_tree)
        if residual is absent: return REVIEW_MATURITY

        question = generate_discriminating_question(r, residual)
        candidates = retrieve_and_plan_transfers(question)
        admissible = filter_by_controls_and_hard_constraints(candidates)
        if admissible is empty:
            preserve_deferred_residual(residual)
            return DEFERRED

        experiment = select_by_expected_value(admissible, budget)
        freeze_contract(experiment, r.version)
        outcome = execute_in_authorized_environment(experiment)
        append_raw_event(outcome)
        assessment = independently_validate(outcome, experiment)
        charge_actual_cost(budget, outcome)

        if assessment.invalid_or_inconclusive:
            preserve_experiment_residual(assessment)
            continue

        delta = construct_typed_evidence_delta(assessment)
        proposals = propose_rule_and_method_changes(r, delta)
        commit_only_conforming_versioned_changes(proposals)
        if stopping_condition_met(): break

    return REVIEW_OR_DEFER
```

Production implementations need explicit iteration limits, duplicate detection, version-conflict handling, authorization checks, and failure recovery. The pseudocode is a design sketch and has not been executed as an implementation.

## 16. Bottom-up validation roadmap

The first experiment should use a synthetic environment with known hidden rule structure, controllable state variables, and inexpensive independent validation. A routing simulator is one candidate; a Boolean rule environment provides an even smaller starting point.

Compare the following policies under matched initial data and resource budgets:

1. Passive observational accumulation.
2. Random admissible transfer experiments.
3. Uncertainty-driven active experiments without structural residual localization.
4. Residual-directed ARM-CIT with the same admissible experiment pool.

Add LLM assistance only after establishing a digital baseline, then compare digital-only, post-hoc LLM evaluation, and in-situ LLM-assisted proposals. Record model cost and latency.

Primary metrics should include held-out rule precision and recall, scope coverage, structural recovery of hidden conditions, valid counterexample discovery, cost to reach a preregistered maturity criterion, and the rate of incorrect promotion. Record inconclusive trials and failed experiments rather than dropping them from the denominator.

Use multiple random seeds and independent test distributions, report uncertainty intervals, and compare results at both equal observation counts and equal total cost. Passive observation and active experiments may have different acquisition costs; both comparisons are useful.

A later stage can introduce nonstationarity, imperfect matching, dependent events, noisy evaluators, and irreversible operations that must be excluded by governance. The architecture should demonstrate graceful deferral rather than forced experimentation.

## 17. Testable hypotheses and falsification conditions

| ID | Hypothesis | Evidence against the hypothesis |
|---|---|---|
| H008-1 | Residual-directed transfer improves rule recovery per unit cost in controllable environments. | No reproducible improvement over random or uncertainty-based acquisition. |
| H008-2 | State-family addressing reduces the cost of finding informative contrasts. | Retrieval overhead offsets benefits or systematically misses important counterexamples. |
| H008-3 | Separating observational and validation evidence reduces erroneous rule promotion. | Equivalent or higher false-promotion rates under matched evidence budgets. |
| H008-4 | Bidirectional rule–transfer relay improves both held-out rule quality and transfer selection. | One or both units fail to improve relative to isolated learning, or feedback amplifies errors. |
| H008-5 | LLM-assisted experiment critique improves localization of hidden perspectives in selected complex cases. | Added cost, bias, or false hypotheses outweigh independently measured gains. |

These hypotheses are conditional and unvalidated. A negative result can identify a useful boundary of ARM-CIT rather than requiring the architecture to be preserved unchanged.

## 18. Boundaries, open residuals, and research positioning

Active experimentation is not a universal substitute for observational discovery. Some events are rare, historical, ethically inaccessible, or too expensive to reproduce. Simulated evidence may fail to generalize. Intervention effects can differ from naturally occurring associations. Adaptive experiment selection can introduce selection bias, and repeated inspection of results can invalidate naive statistical inference.

The architecture must also resist self-confirmation: a rule should not determine both the experimental conditions and the definition of success without independent review. Deliberate counterexample search, held-out evaluation, explicit missingness, and audit-preserving records are essential.

ARM-CIT is conceptually adjacent to active learning, sequential experimental design, causal intervention, falsification, transfer learning, and automated scientific discovery. The research contribution proposed here is their structural integration with SOS, typed intelligence relay, residual-directed maturation, and confidence-governed rule evolution. No claim of priority or superiority over existing research is made. A systematic literature comparison remains an open task.

Key open residuals include experiment selection under weak evidence, transferability of validation methods, multi-perspective matching, dependent evidence accounting, statistical validity under adaptive selection, and governance of partner-assisted learning.

## 19. Research relay and companion assets

- [GRMI-003 — Transfer SOS versus Rule SOS](GRMI-003-Transfer-SOS-versus-Rule-SOS.md)
- [GRMI-005 — Directional Flow and Vote-Based Rule Discovery](GRMI-005-Directional-Flow-and-Vote-Based-Rule-Discovery.md)
- [GRMI-007 — Growing Provisional Transfer Intelligence](GRMI-007-Growing-Provisional-Transfer-Intelligence.md)
- [GRMI-009 — Growing Method Learning and Provisional Method Proposals](GRMI-009-Growing-Method-Learning-and-Provisional-Method-Proposals.md)
- [SPEC-005 — Controlled Imitation and Transfer Experiment](../specs/SPEC-005-Controlled-Imitation-and-Transfer-Experiment.md)
- [EX-005 — Controlled Transfer for Active Rule Maturation](../examples/EX-005-Controlled-Transfer-for-Active-Rule-Maturation.md)
- [EXT-001 — Active Partner Intelligence Maturation](../extensions/EXT-001-Active-Partner-Intelligence-Maturation.md)
- [EXT-006 — Multi-Plane Evidence and Validation Intelligence](../extensions/EXT-006-Multi-Plane-Evidence-and-Validation-Intelligence.md)
- [Validation Roadmap](../research/VALIDATION-ROADMAP.md)

Companion assets are part of the planned GRMI v0.1.0 repository; links may remain unresolved until those assets are generated. Potential cross-repository relays include IBMT, DGML-IFL, AQSI, SIF, CDE, and UIERU.

## 20. Conclusion

The difficult part of Rule SOS maturation is not always the lack of a better scoring algorithm. Sometimes the decisive limitation is the quality and distribution of the evidence available to that algorithm.

Controlled imitation and transfer provide a potential mechanism for changing those learning conditions. A growing rule can guide a transfer intelligence toward a useful question; the transfer intelligence can return evidence that improves, narrows, or rejects the rule. Both can learn through the relay.

The engineering objective is not to force every rule to mature, nor to replace observation with experimentation. It is to make evidence acquisition itself an addressable, learnable, and governed intelligence function.

> **Discover the residual. Design the informative transfer. Obtain independent evidence. Help the partner intelligence grow.**
