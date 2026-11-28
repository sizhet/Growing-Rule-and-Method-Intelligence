# Baselines and Related Work

## Growing Rule and Method Intelligence (GRMI)

**Version:** v0.1.0  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0  
**Status:** Preliminary research positioning and proposed evaluation protocol; not a systematic literature review.

## 1. Purpose

GRMI investigates digital inference, provisional transfer, active rule maturation, and confidence-governed method evolution. Its central question is whether intelligence can become useful before full maturation and whether governed utilization can itself contribute to maturation.

This document identifies established alternatives against which the proposed architecture should be evaluated. A related-work relationship is not evidence of novelty, superiority, or equivalence. The references below are starting points from established literature; bibliographic details and coverage should be checked before publication. No fresh literature search or empirical benchmark is claimed here.

## 2. Comparison principles

Compare mechanisms at the same semantic level. A rule-discovery score is not a probability estimator, a method proposal is not execution authorization, and a graph traversal is not a causal intervention. Compare both individual components and the integrated lifecycle. Use strong tuned baselines, not deliberately weak implementations.

All comparisons should record the data snapshot, scope, train/validation/test partition, resource budget, tuning protocol, random seeds, implementation version, and unresolved residuals. Report negative results and abstentions. Use temporal or group splits where observations share subjects, episodes, or provenance. Freeze held-out evaluation before structural refinement.

## 3. Digital inference and rule learning

Classical deductive logic, Datalog, production rules, and inductive logic programming (ILP) provide established foundations for rule representation and inference. ILP learns logical hypotheses from examples and background knowledge [1]. Association-rule mining identifies statistical co-occurrence patterns using support and confidence [2]. Decision trees and rule learners provide interpretable conditional partitions [3].

GRMI proposes a shared State–Operation–State representation for digital transfer and syllogistic inference, while retaining distinct validity conditions. Strict inheritance requires actual subsumption or membership and applicable premises; similarity alone does not justify deduction. Default rules and exceptions require explicit semantics.

**Baselines:** B01 typed deductive engine; B02 association rules with minimum support and confidence; B03 decision tree or rule learner; B04 ILP with equivalent background knowledge.

**Comparison:** logical soundness on strict cases, exception leakage, predictive precision and recall, coverage, complexity, runtime, and effort required to represent transfer and inference together. Compare shared versus separate kernels with identical semantics. A shared representation may reduce duplication without improving predictive accuracy; that is a legitimate outcome.

## 4. Directional flow and Rule SOS

Maximum flow is an established network optimization method [4]. Graph-based link prediction offers alternative structural discovery signals [5]. GRMI proposes forward and reverse flow as candidate directional evidence, not a new maximum-flow algorithm.

For a fixed typed graph snapshot, let F+ and F− denote independent maximum-flow computations in opposite directions. D1 = (F+ − F−)/F+ when F+ > 0; D2 = (F+ − F−)/(F+ + F−) when the denominator is positive. Undefined values remain explicit. D1 can be negative without a finite lower bound; D2 lies in [−1,1]. Neither measures the probability of a rule. Reverse transitions are not counterexamples to forward implications.

**Baselines:** B05 direct edge count; B06 resolved conditional frequency with exposure coverage; B07 smoothed conditional frequency; B08 bounded path count or weighted reachability; B09 graph link-prediction model; B10 forward-only maximum flow.

Compare each against bidirectional flow alone and bidirectional flow as an additional Scoring Tree branch. Evaluate candidate precision@k, recall@k, ranking quality, discovery cost, and false promotion. Include graph fixtures with cycles, shared evidence, incompatible episodes, hidden contexts, missing exposures, and asymmetric transitions. Ordinary flow conservation does not guarantee provenance independence. Use a canonical observation ledger and distinguish structural reachability from validated paths.

A simple counterexample is 100 successful A exposures, 900 failed A exposures, and zero reverse transitions. Directional asymmetry can be maximal while the observed conditional success fraction is 0.1. The appropriate claim is incremental discovery value, not replacement of direct outcome evidence.

## 5. Hidden perspectives and causal inference

Causal inference distinguishes observational associations from intervention effects and makes identification assumptions explicit [6,7]. Experimental design provides established methods for selecting and controlling interventions [8]. GRMI's Perspective refinement, Variable-Block and Residual localization should be compared with conditional modeling, stratification, interaction discovery, and causal methods where assumptions permit.

**Baselines:** B11 unstratified rule; B12 stratified conditional model; B13 regularized tree or interaction model; B14 causal adjustment or randomized intervention under an appropriate identification design.

Measure held-out rule quality, subgroup coverage, boundary error, complexity, and stability across environments. A discovered predicate can be predictive without being causal. Do not condition on post-treatment variables as if they were pre-action predictors. If the relevant effect is not identifiable, record the residual rather than asserting causality.

## 6. Active rule maturation through controlled imitation and transfer

Active learning selects informative observations or labels [9]. Optimal experimental design selects informative experiments [8]. Transfer learning studies reuse of knowledge across tasks and domains [10]. ARM-CIT combines these concerns in a proposed lifecycle: observational rule residual → controlled transfer design → independently evaluated outcome → rule refinement or falsification.

**Baselines:** B15 passive observation; B16 random eligible experiment; B17 uncertainty sampling; B18 expected information gain or disagreement-based selection; B19 domain-expert experimental design; B20 residual-driven ARM-CIT.

Use the same eligible experiment pool, outcome oracle, risk constraints, and intervention budget for active policies. Compare passive observation separately by elapsed time and acquisition cost. Report residual resolution, boundary identification, false promotion, held-out rule performance, intervention count, and total cost. An experiment that falsifies a rule can be more valuable than a successful replication.

ARM-CIT is not assumed to outperform active learning. Its proposed contribution is explicit cross-unit relay of transfer capability and validation evidence into a growing Rule SOS. Ablate the transfer library, residual selector, and cross-plane feedback independently.

## 7. Competitive provisional utilization

Sequential decision theory, multi-armed bandits, and reinforcement learning study exploration, exploitation, and delayed reward [11,12]. GRMI adds an explicit provisional intelligence contract, separating epistemic confidence, transfer confidence, utilization readiness, and maturity status.

**Baselines:** B21 mature-only utilization; B22 ungoverned early utilization (simulation only); B23 fixed-threshold pilot; B24 constrained bandit or risk-aware sequential policy; B25 confidence-governed adaptive pilot/probe/wait/exit policy.

Compare cumulative utility, time to useful action, learning cost, worst-case loss, budget violations, and eventual held-out quality. Use identical opportunity streams and risk limits for admissible policies. Ungoverned simulation is a diagnostic contrast, not an acceptable deployment policy. Include settings where waiting is optimal, learning has no value, and failures are irreversible. Calibrate probability estimates separately from heuristic scores. No expected utility can override a hard authorization gate.

## 8. Growing method learning and partner maturation

Case-based reasoning retrieves and adapts previous solutions [13]. Automated algorithm selection and configuration address the choice of methods for particular instances [14]. Meta-learning investigates learning to learn [15]. GRMI and DGML-IFL propose explicit method objects, provisional proposals, Brain Unit responsibilities, and independent validation and falsification relay.

**Baselines:** B26 static method library; B27 retrieval and adaptation; B28 algorithm selection/configuration; B29 LLM-only proposal with the same execution checker; B30 governed multi-unit method learning.

For Active Partner Intelligence Maturation (APIM), compare passive feedback, requested assistance, random proactive assistance, and residual-directed assistance. Keep recipient validation independent of the assisting unit. Measure recipient held-out improvement, learning opportunity cost, harmful assistance, and reusable method yield. Do not equate increased interaction volume with maturation.

## 9. LLM-assisted scoring and in-situ delta governance

LLM-as-a-judge research studies model-based evaluation and documents limitations such as position and verbosity biases [16]. Retrieval-augmented generation provides a mechanism for conditioning model outputs on retrieved information [17]. GRMI treats LLM judgments as versioned interpretations and candidate structural critiques, not independent empirical observations.

**Baselines:** B31 deterministic SI checks; B32 post-hoc LLM review; B33 in-situ LLM review; B34 on-demand hybrid review; B35 independent expert adjudication on a blinded sample.

Use identical event streams and comparable review budgets. Separate fixed model/prompt effects from timing effects. Report graph error exposure over time, final graph accuracy, false rejection of valid observations, unresolved backlog, repair cost, token cost, latency, and downstream decision error. Preserve raw observations even when interpretations are rejected. Test prompt injection in incoming data, ambiguous state identity, contradictory evidence, duplicate events, and stale graph versions. Treat multiple LLM judgments as potentially correlated. Do not use the proposing model as the sole ground-truth evaluator.

## 10. Evaluation method learning

Meta-learning, algorithm selection, calibration, and selective prediction provide relevant foundations. A selective classifier can abstain rather than force a prediction [18]. GRMI proposes Evaluation Method SOS as an addressable repository of evaluators, rubrics, scopes, failures, and independently validated outcomes.

**Baselines:** B36 fixed rubric; B37 tuned thresholds; B38 learned evaluator; B39 LLM rubric generation without structured reuse; B40 versioned Evaluation Method SOS with controlled transfer and CDE governance.

Compare error at matched coverage, calibration where probabilities are meaningful, abstention quality, transfer performance, evaluation cost, and drift robustness. Use separate data for evaluator construction and final assessment. Evaluate whether a learned evaluator improves downstream decisions rather than merely agreeing with the original evaluator. Preserve evaluator residuals and avoid circular justification.

## 11. Boolean-compositional Two-Ways CCC

Boolean logic, three-valued logic, rule composition, and constraint programming are established tools. GRMI proposes that an opposing CCC may be a Boolean expression over several typed CCC predicates rather than a single CCC. A further hypothesis permits compositional expressions on both sides.

**Baselines:** B41 paired CCC; B42 flat weighted score; B43 fixed Boolean expression; B44 typed compositional CCC with versioned structural evolution.

Compare exception handling, false admission, abstention, expression complexity, coverage, and held-out generalization. Only aligned predicates enter a declared Boolean semantics. Unknown is not false; opposition is not necessarily logical complement. Hard constraints remain separate from compensatory scores. Test whether learned expression topology improves outcomes beyond threshold tuning.

## 12. Multi-plane evidence and validation

Database views, provenance systems, and multi-view learning offer relevant concepts for multiple representations of shared data [19,20]. GRMI distinguishes native observations, observational rule organization, transfer experience, validation, and evaluator learning as candidate organizational planes.

**Baselines:** B45 single typed evidence store; B46 multiple independent stores; B47 shared canonical ledger with multiple indexed views; B48 cross-plane residual relay with active acquisition.

Compare query cost, duplicate counting, provenance traceability, residual resolution, validation latency, and storage/maintenance overhead. A well-designed single store may reproduce much of the proposed functionality; compare against it rather than an artificially impoverished store. Shared identity prevents duplicate votes but does not establish statistical independence. Separate observational and experimental estimands.

## 13. Compositional scaling and discovery

Compositional generalization and program synthesis investigate reuse and structured composition [21]. GRMI's Structural Intelligence Compositional Scaling Hypothesis concerns useful discovery from a growing addressable intelligence repository under finite resources.

**Baselines:** B49 random composition; B50 exhaustive enumeration on small spaces; B51 typed compatibility filtering; B52 embedding or semantic retrieval; B53 residual-directed multi-plane discovery with LLM/SI proposals.

For N distinct assets, N(N−1) counts ordered pairs without repetition. It does not count valid compositions or effective intelligence. Measure validated useful discoveries per unit resource, novelty relative to the repository, duplicate proposals, false compatibility, and engineering realization rate. Use held-out tasks and independently defined usefulness criteria. Vary repository size and quality independently. A saturation or decline in discovery efficiency is a valid falsifying result for a proposed scaling regime.

## 14. Prioritized benchmark matrix

| Program | Primary comparison | Key metrics | Proposed priority |
|---|---|---|---|
| MVP-A | B05–B10 plus perspective refinement | ranking gain, false promotion, cost | First |
| MVP-B | B15–B20 | residual resolution, held-out quality, experiment cost | First |
| MVP-C | B31–B35 | error exposure, preservation, repair cost | First |
| MVP-D | B21–B25 | utility, risk, opportunity cost | Second |
| MVP-E | B36–B48 | evaluator quality, coverage, provenance | Second |
| MVP-F | B49–B53 | validated discovery yield per resource | Relay |

The 53 baseline identifiers describe candidate comparator configurations, not 53 implemented algorithms. Select a minimal credible subset for each MVP and add stronger comparators as resources permit.

## 15. Ablation and reporting contract

For each integrated experiment, remove one mechanism at a time: directional-flow branch, perspective refinement, active transfer, provisional contract, LLM critique, in-situ timing, evaluator learning, or cross-plane relay. Match budgets and preserve safety gates. Where removing a gate would create unsafe behavior, restrict that comparison to simulation.

```yaml
benchmark_id: GRMI-MVP-B-001
hypothesis_ref: H-007
claim_ref: CL-009
status: PLANNED
comparators: [B16, B17, B18, B20]
resource_budget: null  # preregister before execution
split_policy: group_and_temporal_holdout
primary_metric: residual_resolution_per_cost
secondary_metrics: [heldout_quality, false_promotion, coverage]
independent_evaluator_ref: null
seed_manifest_ref: null
raw_results_ref: null
limitations: [external_validity_unresolved]
```

Report effect sizes and uncertainty intervals where justified, not only averages. Predefine minimum practically meaningful improvement and sample size. Record tuning budgets, failed runs, and exclusions. For sequential experiments, avoid treating repeated dependent outcomes as independent samples. Publish reproducible configurations and counterexamples.

## 16. Internal research relay

The following planned repository documents provide the local research context:

- [Claims and evidence](CLAIMS-AND-EVIDENCE.md), [testable hypotheses](TESTABLE-HYPOTHESES.md), and [open questions](OPEN-QUESTIONS.md).
- [Validation roadmap](VALIDATION-ROADMAP.md) and [structural claims registry](STRUCTURAL-CLAIMS-REGISTRY.md).
- [Active partner maturation](../extensions/EXT-001-Active-Partner-Intelligence-Maturation.md), [compositional CCC](../extensions/EXT-002-Boolean-Compositional-Two-Ways-CCC.md), [evaluation method learning](../extensions/EXT-005-Learning-the-Methods-of-Evaluation.md), and [compositional discovery](../extensions/EXT-008-Structural-Intelligence-Compositional-Scaling-and-Discovery.md).

Cross-project relay targets include IBMT, DGML-IFL, MET, SIF, CDE, CEVI, SP-READTI, MES-SI, UIERU and ISGFTR. Their interface compatibility and publication identifiers require release-time verification.

## 17. Selected foundational references

These references are a preliminary reading list, not an exhaustive or current survey. Citation metadata has not been independently checked in this drafting session.

1. Muggleton, S. (1991). Inductive Logic Programming. *New Generation Computing*, 8, 295–318.
2. Agrawal, R., Imieliński, T., & Swami, A. (1993). Mining association rules between sets of items in large databases. *ACM SIGMOD*.
3. Quinlan, J. R. (1986). Induction of decision trees. *Machine Learning*, 1, 81–106.
4. Ford, L. R., Jr., & Fulkerson, D. R. (1956). Maximal flow through a network. *Canadian Journal of Mathematics*, 8, 399–404.
5. Liben-Nowell, D., & Kleinberg, J. (2007). The link-prediction problem for social networks. *Journal of the American Society for Information Science and Technology*, 58, 1019–1031.
6. Pearl, J. (2009). *Causality*, 2nd ed. Cambridge University Press.
7. Hernán, M. A., & Robins, J. M. (2020). *Causal Inference: What If*. Chapman & Hall/CRC. https://www.hsph.harvard.edu/miguel-hernan/causal-inference-book/
8. Montgomery, D. C. (2017). *Design and Analysis of Experiments*, 9th ed. Wiley.
9. Settles, B. (2009). *Active Learning Literature Survey*. University of Wisconsin–Madison, Technical Report 1648.
10. Pan, S. J., & Yang, Q. (2010). A survey on transfer learning. *IEEE Transactions on Knowledge and Data Engineering*, 22, 1345–1359.
11. Lattimore, T., & Szepesvári, C. (2020). *Bandit Algorithms*. Cambridge University Press.
12. Sutton, R. S., & Barto, A. G. (2018). *Reinforcement Learning: An Introduction*, 2nd ed. MIT Press.
13. Aamodt, A., & Plaza, E. (1994). Case-based reasoning: Foundational issues, methodological variations, and system approaches. *AI Communications*, 7, 39–59.
14. Rice, J. R. (1976). The algorithm selection problem. *Advances in Computers*, 15, 65–118.
15. Finn, C., Abbeel, P., & Levine, S. (2017). Model-agnostic meta-learning for fast adaptation of deep networks. *ICML*. https://arxiv.org/abs/1703.03400
16. Zheng, L., et al. (2023). Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena. *NeurIPS Datasets and Benchmarks*. https://arxiv.org/abs/2306.05685
17. Lewis, P., et al. (2020). Retrieval-augmented generation for knowledge-intensive NLP tasks. *NeurIPS*. https://arxiv.org/abs/2005.11401
18. El-Yaniv, R., & Wiener, Y. (2010). On the foundations of noise-free selective classification. *Journal of Machine Learning Research*, 11, 1605–1641.
19. Green, T. J., Karvounarakis, G., & Tannen, V. (2007). Provenance semirings. *ACM PODS*.
20. Xu, C., Tao, D., & Xu, C. (2013). A survey on multi-view learning. https://arxiv.org/abs/1304.5634
21. Lake, B. M., & Baroni, M. (2018). Generalization without systematicity: On the compositional skills of sequence-to-sequence recurrent networks. *ICML*. https://arxiv.org/abs/1711.00350

Further literature review should cover nonmonotonic logic, knowledge graph rule mining, constrained reinforcement learning, safe exploration, machine teaching, cooperative multi-agent learning, continual learning, evaluator calibration, truth maintenance, and recent LLM evaluation and agentic method-learning work. Record search dates, inclusion criteria, and conflicting results in a subsequent revision.

## 18. Research position

GRMI does not require every component to be novel. Its proposed contribution is an explicit architecture in which discovery, provisional utilization, controlled transfer, independent validation, partner maturation, and evaluation-method learning can relay intelligence under confidence and resource governance.

Whether this integration provides measurable advantages remains an open empirical question. If established methods achieve the same outcomes at lower cost, adopt them as plugins or revise the architecture. Preserve negative results as addressable intelligence.

> Compare against the strongest relevant alternatives. Preserve semantic boundaries, measure the cost of maturation, and let independent evidence determine which intelligence deserves to grow.
