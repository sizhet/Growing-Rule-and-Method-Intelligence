# GRMI-004 — The Competitive Value of Provisional Intelligence

**Growing Rule and Method Intelligence (GRMI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-11-28  
**Status:** Conceptual research paper and testable hypotheses  
**License:** Apache-2.0

## Abstract

An intelligence system that waits for every rule, transfer, or method to mature before using it may sacrifice opportunities for both immediate performance and subsequent learning. In competitive and changing environments, waiting is itself a decision with consequences. Conversely, premature utilization can amplify errors, contaminate evidence, and create irreversible losses. This paper investigates the intermediate regime: confidence-governed provisional intelligence. A provisional intelligence unit is neither an established rule nor an unrestricted guess. It is an addressable, scoped, revisable candidate with explicit evidence, residuals, utilization constraints, and a validation contract. We distinguish epistemic confidence, transfer confidence, utilization readiness, and maturity; introduce a decision model that accounts for waiting costs and information value; and connect controlled utilization to active rule maturation, Growing Provisional Transfer, and Growing Method Learning. We propose a lifecycle, governance invariants, and comparative experiments. The central hypothesis is conditional: under suitable risk and evidence constraints, early controlled utilization can improve cumulative utility and accelerate intelligence maturation relative to mature-only utilization. No empirical superiority is claimed in this release.

**Keywords:** provisional intelligence, competitive intelligence, confidence governance, active learning, rule maturation, method learning, opportunity cost, structural intelligence.

## 1. Introduction: Must Intelligence Mature Before It Becomes Useful?

A conventional engineering workflow separates knowledge acquisition from knowledge utilization. A rule is discovered, tested, approved, and then deployed. This separation is indispensable in many safety-critical applications. Yet it is not the only possible organization of learning and action.

Consider a system that discovers a promising scheduling heuristic. Its initial evidence is insufficient for general deployment, but the heuristic can be tested on a small reversible workload. The system may gain useful performance and learn about the heuristic at the same time. Waiting for exhaustive validation could consume the very opportunities that would have provided informative evidence.

The GRMI research program treats this tension as a structural intelligence problem rather than a simple choice between caution and speed. The question is not whether uncertainty should be ignored. It is how uncertainty should be represented, governed, reduced, and exploited when appropriate.

> Intelligence does not always need to become mature before it becomes useful. Under appropriate confidence governance, utilization itself can become a mechanism of intelligence maturation.

This paper develops that proposition as a research hypothesis with explicit failure boundaries.

## 2. Competitive Pressure and the Cost of Waiting

Biological adaptation provides a motivating analogy. Organisms operate with incomplete information and cannot generally postpone every action until uncertainty disappears. A partially reliable response may be advantageous when delay is costly and errors are recoverable. However, biological success does not establish epistemic truth, and evolutionary outcomes do not justify unsafe engineering practices.

The analogous engineering problem has three dimensions:

- **Performance opportunity:** an available candidate may improve the current task.
- **Learning opportunity:** applying the candidate may reveal information unavailable through passive observation.
- **Exposure:** application may create losses, biased observations, or irreversible consequences.

Competitive pressure may increase the cost of waiting, but it does not increase the truth of a rule. A deadline changes the decision context, not the underlying evidence. In some environments, waiting, abstention, or using a reliable baseline remains the best policy.

The design objective is therefore not maximum speed. It is sustainable cumulative performance and learning under explicit constraints.

## 3. Provisional Intelligence as an Addressable Object

A provisional intelligence unit (PIU) is a proposed representation for a candidate rule, transfer, or method that is sufficiently specified to be evaluated and potentially used within a bounded context.

```text
PIU = <identity, type, source, operation, target,
       scope, evidence, confidence, residuals,
       utilization_contract, validation_plan, version>
```

A PIU may originate from a Rule SOS, a Transfer SOS, an LLM proposal, a human hypothesis, or a composition of existing methods. Its origin is retained as provenance, not treated as proof.

The term provisional describes governance status, not an arbitrary numerical confidence interval. A candidate may have strong evidence in a narrow scope and weak evidence outside it. A candidate with an apparently high score may remain provisional because its validation is incomplete or its consequences are unacceptable.

A PIU must remain identifiable across revisions. When its semantics change substantially, a new version or derived identity should be created, preserving the evidence associated with the earlier definition.

## 4. Four Distinct Dimensions of Confidence Governance

| Dimension | Question | Example |
|---|---|---|
| Epistemic confidence | How well is the claim supported? | Observational support for a rule |
| Transfer confidence | How applicable is it to this target? | Similarity and verified scope of a scheduling method |
| Utilization readiness | May it be used for this action under current constraints? | Permission for a reversible sandbox trial |
| Maturity status | What validation and review milestones have been completed? | Provisional, scoped-validated, or retired |

These dimensions must not be collapsed into a single unqualified probability. A directional-flow score, an LLM judgment, and an empirically calibrated success probability have different semantics.

A Scoring Tree may organize evidence volume, counterevidence, path integrity, context coverage, transfer applicability, stability, and risk. Its outputs should retain branch-level residuals. A high aggregate score must not override a failed mandatory safety constraint.

### 4.1 Utilization threshold versus maturity threshold

For a specific, comparable score and scope, an illustrative policy may define a lower utilization threshold and a higher maturity threshold. Between them, a candidate can become eligible for bounded trials, but not automatically authorized.

```text
Below utilization threshold: retain, investigate, or abstain.
Between thresholds: consider controlled provisional utilization.
Above maturity threshold: consider scoped promotion after validation gates.
```

Thresholds are context-dependent policy parameters, not universal constants. Where scores are not calibrated or comparable, use typed gates rather than numeric threshold comparisons.

![Fig-004 — Provisional Intelligence and Competitive Utilization](../figures/Fig-004-Provisional-Intelligence-and-Competitive-Utilization.png)

*Planned figure: separate utilization eligibility, maturity, risk exposure, and the feedback path from controlled practice to evidence. Thresholds are illustrative.*

## 5. A Decision Model for Early Utilization

Let an action policy a be selected from a reliable baseline, a controlled trial, immediate broader deployment, or waiting. A conceptual decision objective is:

$$
J(a)=\mathbb{E}[U(a)]-C(a)+V_I(a)-W(a)
$$

where U is task utility including adverse outcomes, C is execution and validation cost, V_I is the expected incremental value of information for future decisions, and W is opportunity cost attributable to delay. These terms must be defined on compatible units and without double-counting costs or future benefits.

The choice is constrained by authorization, scope, reversibility, and an explicit risk budget. For example:

$$
\Pr(L(a)>L_{\max})\leq\epsilon.
$$

This constraint is meaningful only when the loss distribution is adequately estimated. Unknown tail risk is not zero risk. Where reliable estimation is unavailable, hard exposure limits, sandboxing, or abstention may be required instead.

### 5.1 A small numerical illustration

Suppose a reversible trial has a calibrated probability of success of 0.65, a benefit of 10 utility units on success, a loss of 4 on failure, and a trial cost of 1. Its expected immediate net utility is:

$$
0.65(10)-0.35(4)-1=4.1.
$$

If its incremental information value is estimated at 2 units, the illustrative total is 6.1. A mature baseline with net utility 5 may therefore be less attractive over the chosen horizon. If the failure loss increases to 20, the trial's immediate utility becomes -1.5 and its total becomes 0.5, making the baseline preferable under the same assumptions.

These are invented values, not experimental results. They demonstrate why confidence alone cannot determine action. An LLM score of 0.65 or a max-flow ratio of 0.65 must not be substituted for the calibrated probability in this calculation.

### 5.2 Active waiting

Waiting can be an intelligent action. A system may monitor incoming evidence, seek a cheaper probe, prepare a rollback mechanism, or wait for a safer opportunity. This connects GRMI to the SP-READTI concepts of pre-confidence and Active Waiting. The relevant comparison is between complete policies, not between action and inactivity.

## 6. The Lifecycle of Growing Provisional Intelligence

```mermaid
flowchart TD
    A[Candidate discovery] --> B[Evidence and residual assessment]
    B --> C{Utilization gates satisfied?}
    C -->|No| D[Retain or actively investigate]
    C -->|Yes| E[Bounded trial]
    E --> F[Independent outcome validation]
    F --> G{Lifecycle decision}
    G --> H[Promote within scope]
    G --> I[Refine or split]
    G --> J[Suspend or retire]
    I --> B
    D --> B
    H --> K[Monitor and relay]
    K --> B
```

Promotion is not necessarily monotonic. New counterevidence, distribution shift, or changed scene boundaries may cause a mature rule to return to provisional status. Retirement preserves provenance and negative results so that failed proposals are not repeatedly rediscovered without new evidence.

CDE (Constrained Delta Evolution) provides the conceptual mechanism for governed revisions: proposed changes are explicit, checked against constraints, versioned, and reversible where possible. A failed experiment should not be erased by a subsequent rule refinement.

## 7. Growing Rules: From Passive Evidence to Active Maturation

Rule SOS is typically populated by observations that may contain confounding, missing denominators, context interference, and dependent evidence. A Calling Graph can expose promising directional relationships, but directional asymmetry does not establish rule validity.

For forward and reverse maximum flows F+ and F-, a candidate directional score is:

$$
D=(F_+-F_-)/F_+,\qquad F_+>0.
$$

The score is undefined when F+ is zero and may be negative without a lower bound. Reverse flow is not equivalent to a counterexample to a forward rule. A symmetric normalization can be investigated separately. Neither normalization supplies a calibrated probability of truth.

A provisional rule can nevertheless be valuable as a target for active investigation. For example, an observational rule that a scheduling policy reduces completion time may motivate matched workloads differing in one suspected condition. Controlled transfer of the policy can reveal where the rule holds, fails, or requires refinement.

The proposed architecture distinguishes Observational SOS from Validation SOS. Evidence moves between them through typed relay interfaces. Experimental evidence is recorded with its intervention, outcome, comparator, and scope; observational evidence retains its original provenance.

This conversion from discovery to validation is central to GRMI-008. It is not universally feasible: interventions may be unethical, expensive, impossible, or insufficiently controlled.

## 8. Growing Provisional Transfer

IBMT (Imitation-Based Method Transfer) provides a complementary mechanism. A source method may be transferred to a target before all adaptation requirements are known:

$$
M_{target}=M_{source}+\Delta M.
$$

The plus sign denotes a proposed structural adaptation, not necessarily arithmetic addition. The initial adaptation can be incomplete. A bounded trial may localize the missing Delta, reveal an incompatible precondition, or demonstrate that the transfer should be abandoned.

Strict digital syllogistic inference must remain distinct from this process. A logically valid inheritance under verified premises does not become provisional merely because its representation resembles a transfer. Uncertainty may instead reside in the premises or applicability checks. Approximate transfer requires its own validation contract.

## 9. Growing Method Learning and Partner Maturation

In DGML-IFL, the Method Proposal Brain Unit need not solve every downstream implementation and validation problem before submitting a proposal. It should provide an explicit contract that allows downstream units to determine whether a trial is warranted.

A proposal can carry unresolved residuals, expected benefits, assumptions, required resources, stopping conditions, and a recommended validation method. The execution and validation units return outcomes and localized failures. The method repository then updates the candidate and its applicability knowledge.

This organization enables **Active Partner Intelligence Maturation (APIM)**: a unit can use its comparative advantage to actively design learning opportunities for another unit. A transfer unit may help a rule unit acquire discriminating evidence; a validation unit may help a proposal unit identify a systematic weakness.

Partner assistance should not be confused with uncritical reinforcement. Negative feedback, independent validation, and the ability to reject a partner's proposal are essential.

## 10. LLM-Assisted Confidence and In-Situ Delta Governance

LLMs can participate before, during, and after candidate utilization. They may identify hidden conditions, suggest counterexamples, propose alternative explanations, or recommend lower-cost experiments. Their judgments should be recorded as heuristic evaluations with explicit uncertainty and provenance.

At the Rule Calling Graph entrance, an incoming Event Delta may trigger a proposed structural change rather than merely an increment to an edge count. An LLM may suggest splitting a node, distinguishing causal from temporal edges, or identifying a new perspective. CDE and digital checks govern whether that proposal is accepted.

The raw event must remain preserved even if the LLM disagrees with it. Otherwise the system risks suppressing genuinely novel evidence that contradicts its prior knowledge.

LLM calls should be on demand, especially when novelty, disagreement, or unresolved semantic ambiguity justifies the cost. Multiple model judgments are not automatically independent votes. The quality and cost of this mechanism require empirical comparison with digital-only and post-hoc evaluation baselines.

## 11. Bottom-Up Example: A Reversible Scheduling Lab

Consider a simulated dispatch system with a reliable baseline scheduler and a new heuristic that prioritizes tasks with short predicted processing times. Initial observations suggest reduced mean completion time, but the candidate may increase delays for long tasks.

A provisional utilization contract could specify:

```yaml
candidate_id: method-short-first-v1
status: provisional
scope: synthetic_dispatch_workloads
baseline: existing_scheduler
trial:
  environment: isolated_simulation
  paired_workloads: true
  max_trial_workloads: 100
  rollback: restore_baseline
metrics:
  - mean_completion_time
  - tail_wait_time
  - deadline_violations
  - compute_cost
hard_constraints:
  - no_external_dispatch
  - no_unbounded_task_starvation
validation:
  holdout_workloads: required
  retain_negative_results: true
  promotion: scoped_review_required
```

The numerical trial budget is illustrative. Actual thresholds and workload sizes should be preregistered based on the experiment's objectives and statistical precision requirements.

The first trial may reveal a residual concentrated in high-load workloads. The system can propose an aging mechanism or a workload-dependent applicability condition. A subsequent paired trial tests the revised method. A held-out workload set evaluates whether the refinement generalizes.

The learning outcome may be a better method, a narrower rule, or a well-supported rejection. All three are potentially valuable. A failed candidate is not automatically a failed learning process.

## 12. Comparative Validation Program

Compare the following policies on identical workload distributions and matched resource budgets:

| Policy | Description |
|---|---|
| Mature-only | Use baseline until predefined maturity criteria are met |
| Controlled provisional | Allow bounded trials under confidence and risk contracts |
| Ungoverned early use | Apply candidates without provisional governance, in simulation only |
| Random probing | Use a matched trial budget without residual-driven selection |

All policies should have access to the same initial evidence. Report both equal-resource and equal-time comparisons where feasible. Separate training, adaptive trial, and held-out evaluation data. Use multiple random seeds and uncertainty intervals; report negative results and policy violations.

Primary metrics include cumulative net utility, time to scoped validation, maximum loss, constraint violations, evidence acquisition cost, and held-out generalization. Secondary metrics include residual localization accuracy, candidate retirement rate, rollback cost, and computational overhead.

An important confound is that a policy with more trial opportunities may acquire more evidence simply because it spends more resources. Matched budgets and explicit accounting are therefore essential.

## 13. Testable Hypotheses and Falsification

| ID | Hypothesis | Evidence against the hypothesis |
|---|---|---|
| GRMI-H2a | Controlled provisional utilization improves cumulative utility over mature-only utilization in some bounded, changing environments. | No improvement or worse utility under matched budgets and declared conditions. |
| GRMI-H2b | Controlled trials accelerate scoped maturation without exceeding the risk budget. | Slower maturation, excessive loss, or unreliable promotion decisions. |
| GRMI-H2c | Residual-driven probing is more informative per unit cost than random probing. | Equal or lower held-out improvement or information yield. |
| GRMI-H2d | Explicit provisional contracts reduce harmful exposure relative to ungoverned early use. | Comparable or greater violations after accounting for trial opportunity and cost. |

These hypotheses refine the repository-level Provisional Utilization Hypothesis. They are not claims of established novelty or demonstrated performance. A useful research outcome may be a map of conditions under which early utilization is inferior.

## 14. Failure Modes and Governance Invariants

Early utilization can create a self-confirming evidence loop: the system chooses only favorable contexts, records only successful outcomes, and promotes the candidate based on biased observations. Other risks include correlated evidence, reward hacking, hidden distribution shift, underestimated tail losses, and escalating commitment to an unsuccessful method.

The proposed invariants are:

1. Preserve raw evidence, provenance, and counterevidence.
2. Never treat a heuristic score as a calibrated probability without validation.
3. Keep utilization authorization separate from epistemic confidence and maturity.
4. Enforce hard constraints independently of aggregate scores.
5. Bound trial exposure and define stopping and rollback procedures before execution.
6. Require independent or held-out validation for promotion.
7. Preserve negative results and versioned rule definitions.
8. Reassess maturity when the scene boundary changes.
9. Do not let competitive pressure override non-negotiable safety or authorization constraints.

In high-consequence or irreversible domains, provisional use may be limited to simulation, offline analysis, or explicitly authorized supervised experiments. A successful simulation does not establish real-world safety.

## 15. Related Research and Relay Interfaces

The proposed framework intersects with established work on sequential decision-making, exploration versus exploitation, active learning, Bayesian decision theory, value of information, safe exploration, experimental design, and online learning. These connections should be examined systematically in the planned related-work document. This paper does not claim that provisional decision-making itself is new.

The GRMI research contribution to investigate is the integration of provisional rules, transfers, and methods as addressable evolving intelligence objects, with explicit cross-unit relay and structural residual governance.

| Research component | Relay role |
|---|---|
| IBMT | Controlled transfer and adaptation |
| SP-READTI | Pre-confidence and Active Waiting |
| SIF | Typed Scoring Tree and structural integration |
| CDE | Governed structural revisions |
| DGML-IFL | Proposal, execution, validation, and iterative localization |
| UIERU | Partner maturation and collective relay |
| AQSI | Residual-driven question and experiment generation |

### Repository navigation

- [GRMI-001 — From Digital Transfer to Growing Rule and Method Intelligence](GRMI-001-From-Digital-Transfer-to-Growing-Rule-and-Method-Intelligence.md)
- [GRMI-003 — Transfer SOS versus Rule SOS](GRMI-003-Transfer-SOS-versus-Rule-SOS.md)
- [GRMI-006 — Confidence Scoring Trees for Growing Rules](GRMI-006-Confidence-Scoring-Trees-for-Growing-Rules.md)
- [GRMI-007 — Growing Provisional Transfer Intelligence](GRMI-007-Growing-Provisional-Transfer-Intelligence.md)
- [GRMI-008 — Active Rule Maturation](GRMI-008-Active-Rule-Maturation-through-Controlled-Imitation-and-Transfer.md)
- [GRMI-009 — Growing Method Learning](GRMI-009-Growing-Method-Learning-and-Provisional-Method-Proposals.md)
- [SPEC-004 — Growing Rule Confidence Contract](../specs/SPEC-004-Growing-Rule-Confidence-Contract.md)
- [EX-006 — Provisional Method Learning under Competition](../examples/EX-006-Provisional-Method-Learning-under-Competition.md)
- [EXT-007 — Competitive Intelligence and Early Utilization](../extensions/EXT-007-Competitive-Intelligence-and-Early-Utilization.md)
- [Validation Roadmap](../research/VALIDATION-ROADMAP.md)

Links to subsequent planned assets are intentional placeholders for the complete v0.1.0 repository.

## 16. Conclusion

The competitive value of provisional intelligence is not simply the value of acting sooner. It is the potential value of organizing action, evidence acquisition, and structural learning as a governed lifecycle.

A growing intelligence ecosystem should be able to retain promising but incomplete candidates, authorize bounded use when justified, actively obtain discriminating evidence, revise or reject its candidates, and relay validated improvements to other intelligence units. It should also be able to wait intelligently when the expected benefits do not justify the exposure.

The central research challenge is to discover the conditions under which utilization becomes a productive mechanism of maturation rather than a mechanism of error amplification.

**Do not confuse early utilization with premature certainty. Cultivate intelligence through controlled practice, independent evidence, and continuous correction.**
