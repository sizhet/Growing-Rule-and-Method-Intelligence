# Future Directions

## Growing Rule and Method Intelligence (GRMI)
### Digital Inference, Provisional Transfer, and Confidence-Governed Evolution

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-11-28  
**License:** Apache-2.0  
**Status:** Forward-looking research agenda; proposed mechanisms and hypotheses, not validated capabilities.

> From using mature intelligence to cultivating growing intelligence.

## 1. Purpose and research horizon

GRMI investigates whether intelligence can become useful before it becomes mature, and whether appropriately governed utilization can itself contribute to maturation. Its scope connects digital inference, provisional transfer, growing rules, method learning, active experimentation, and structural evaluation.

This document identifies research opportunities beyond the initial specifications and examples. It is not a commitment to implement every opportunity. The immediate engineering priority remains the smallest independently testable intelligence loops.

The companion [Validation Roadmap](research/VALIDATION-ROADMAP.md) specifies how to test the current architecture. [Open Questions](research/OPEN-QUESTIONS.md) identifies unresolved questions. [Open Residuals and Relay](research/OPEN-RESIDUALS-AND-RELAY.md) preserves addressable opportunities for subsequent work. This document asks what new capabilities might become possible if those local mechanisms prove useful.

## 2. Three horizons of development

| Horizon | Objective | Advancement condition |
|---|---|---|
| H1 — Local intelligence | Validate digital inference, rule discovery, controlled transfer and delta evaluation | Reproducible fixtures and comparative evidence within explicit scope |
| H2 — Cooperative maturation | Connect rules, transfers, methods and evaluation methods through governed relay | Integrated loops outperform relevant isolated alternatives under comparable budgets |
| H3 — Intelligence-assisted discovery | Learn how to discover, evaluate, compose and mature new intelligence structures | Independently validated capability gains after accounting for search, maintenance and risk costs |

These horizons are conceptual rather than calendar commitments. A failed experiment may redirect development toward a simpler plugin, a narrower scope or an alternative architecture. No horizon inherits empirical support merely because a preceding horizon succeeds.

## 3. FD-001 — A growing digital inference and transfer kernel

The shared State–Operation–State representation provides a candidate interface between deductive inference and transfer. Future work should determine how much machinery can genuinely be shared without conflating their semantics.

Strict inheritance requires valid premises, applicable rules and a sound subsumption relation. Approximate transfer instead requires a correspondence between source and target states, an adaptation operation and target-specific validation. A family tree may contain both logical and similarity relations, but only appropriately typed relations license deductive inheritance.

A future kernel could support versioned state definitions, typed relation composition, operation contracts and explicit adaptation deltas. It should return a proof, a provisional proposal or an unresolved residual according to the mode of operation, rather than treating every result as a conclusion.

**Next step:** extend the small fixtures in EX-001 with conflicting inheritance, exceptions, changing definitions and partial state alignment. Compare a shared typed kernel with separate implementations. Measure semantic errors, reuse and implementation overhead.

**Boundary:** shared representation is not proof of shared validity. A useful interface may be the appropriate result even if a universal inference algorithm is not.

## 4. FD-002 — Rule SOS as a long-horizon research frontier

Transfer SOS can often accumulate relatively direct outcomes from controlled applications. Rule SOS must frequently interpret observational events with incomplete context, dependent evidence, hidden conditions and changing definitions. This asymmetry motivates a distinct research program for rule discovery and maturation.

A growing Rule SOS should preserve original observations, alternative interpretations and versioned graph projections. Future work should investigate exposure denominators, independence groups, path provenance, temporal compatibility, causal alternatives and cross-perspective evidence.

Bidirectional maximum flow remains a candidate discovery plugin. For independently computed forward and reverse flows on the same graph snapshot, the proposed directional score is `(F_plus - F_minus) / F_plus` when `F_plus > 0`. A symmetric alternative uses their sum as denominator when positive. Neither quantity is a rule probability. Reverse flow is not equivalent to counterevidence, and aggregate paths may connect incompatible events.

The long-term opportunity is to learn which discovery algorithm is useful under which graph conditions, rather than requiring maximum flow to solve every rule-learning problem.

**Next step:** compare direct conditional frequency, path statistics, max flow and provenance-aware alternatives on controlled graphs with known ground truth. Include sparse evidence, shared episodes, confounding and changing contexts.

**Relay:** SIF, WE-SIO, CEVI and CDE. See GRMI-003 through GRMI-006 and SPEC-002 through SPEC-004.

## 5. FD-003 — Learning rule definitions and confidence structures

A rule may grow by changing its definition rather than merely increasing its score. For example, a candidate `A -> B` may become `A AND C -> B` after a hidden condition is localized. A further exception or alternative condition may require a different expression topology.

A future rule-learning system could learn predicates, perspective selection, granularity, scoring branches and the organization of evidence. A Scoring Tree should expose residuals at individual branches, not merely provide a scalar ranking. Confidence, coverage, complexity, stability and validation status must remain separately inspectable.

Candidate refinements should be evaluated against held-out cases. Narrowing scope can improve observed success rates while reducing usefulness. Excessive refinement can memorize observations rather than discover reusable structure.

**Next step:** test residual-guided predicate discovery against fixed-rule scoring, decision-tree or rule-induction baselines. Measure held-out performance, coverage, complexity and the cost of discovering a useful refinement.

## 6. FD-004 — Active rule maturation through controlled transfer

ARM-CIT proposes a change in the acquisition of evidence: instead of only interpreting events that have already occurred, an intelligence unit can design informative, authorized experiments.

IBMT can select a related target state, apply a controlled operation, vary a suspected condition and return independently checked outcomes to Rule SOS. Positive replication, boundary probing, exception probing and delta repair are complementary modes. The most informative experiment may be one expected to fail under a particular competing explanation.

```mermaid
flowchart TD
    A[Observational Rule SOS] --> B[Candidate rule and localized residual]
    B --> C[AQSI and experiment selection]
    C --> D[Authorized controlled imitation or transfer]
    D --> E[Independent outcome validation]
    E --> F[Validation SOS]
    F --> G[CDE rule refinement or falsification]
    G --> A
    E --> H[Transfer and method learning]
```

This loop could reduce the ambiguity of some rule-learning problems by controlling relevant variables. It cannot eliminate every source of confounding, and simulated outcomes require separate external validation before real-world generalization.

**Next step:** compare passive observation, random probing, standard active learning and residual-guided controlled transfer. Align trial budgets and report information gain, boundary error, cost and false promotion.

**Relay:** IBMT, AQSI and DGML-IFL. See GRMI-008, SPEC-005 and EX-005.

## 7. FD-005 — Competitive intelligence before maturity

A provisional rule, transfer or method may have practical value before its evidence is sufficient for unrestricted reuse. Future work should learn when to utilize, pilot, probe, wait or exit.

The policy must distinguish epistemic confidence, transfer confidence, utilization readiness and maturity status. An eligibility score cannot replace authorization, safety constraints or independent validation. Opportunity cost and learning value may favor early controlled use; irreversible harm or uncertain downside may favor waiting.

A candidate decision objective is expected utility minus execution, learning and risk costs, plus the value of information. Probabilities must be calibrated before they are used as probabilities in such an objective. Hard risk gates take precedence over a favorable aggregate score.

**Next step:** compare mature-only, governed provisional and ungoverned early-use policies in reversible synthetic environments. Vary uncertainty, opportunity cost, failure cost and the availability of informative feedback. Report cumulative utility alongside losses, coverage and maturation latency.

**Relay:** SP-READTI, DGML-IFL and EXT-007.

## 8. FD-006 — Growing method learning and Brain Unit relay

Method Proposal should not be required to finish the work of every downstream Brain Unit. A provisional proposal can carry a bounded method, its assumptions, residuals, evidence, risk budget and validation contract to the appropriate recipient.

The six Brain Units — Method Repository, Problem Slicing, Method Proposal, Engineering Implementation, Validation and Archiving, and Falsification and Iteration — provide a candidate division of labor. Their interfaces should preserve accountability and allow asynchronous exploration without making the main execution path dependent on every exploratory branch.

Future work should learn not only methods but also proposal strategies, slicing methods, validation methods and relay policies. A failed proposal can yield a reusable boundary or repair method when the failure is localized and independently assessed.

**Next step:** implement one small end-to-end proposal loop using EX-008. Compare mature-only retrieval with provisional proposal plus downstream repair. Measure validated reuse, failure localization, execution cost and the burden transferred to downstream units.

**Relay:** DGML-IFL, MET and the method-learning Relay Pieces. See GRMI-009 and SPEC-006.

## 9. FD-007 — Active Partner Intelligence Maturation (APIM)

Calling obtains a capability from a partner. Feedback returns information about an outcome. Relay transfers a reusable asset or learning opportunity. APIM emphasizes an additional objective: using one intelligence unit's comparative advantage to actively improve another unit's capability.

For example, a Transfer Servo may identify a low-cost controlled experiment that resolves a Rule SOS residual. A Validation Unit may design a counterexample that improves a Method Proposal Unit. An SI checker may supply verified counterexamples that improve an LLM-assisted evaluator's external method repository.

Future research should investigate partner selection, learning-opportunity discovery, recipient-specific objectives, mutual maturation and the economics of cooperative learning. The recipient must be able to reject a proposed learning opportunity. A partner's assertion of improvement is not sufficient evidence of improvement.

**Next step:** compare passive feedback, requested assistance, random proactive assistance and residual-driven APIM under equal budgets. Evaluate recipient performance on held-out tasks, residual resolution and coordination overhead.

**Relay:** UIERU, IBMT and DGML-IFL. See EXT-001 and Fig-011.

## 10. FD-008 — Boolean-compositional Two-Ways CCC

A particularly valuable spillover from GRMI is the hypothesis that the opposing side of Two-Ways CCC need not be a single CCC. It may be a typed Boolean expression over multiple CCCs:

```text
CCC_positive <-> Phi_negative(CCC_1, CCC_2, ..., CCC_n)

Example:
CCC_positive <-> ((CCC_1 AND CCC_2) OR CCC_3)

Further hypothesis:
Phi_positive(...) <-> Phi_negative(...)
```

The arrows denote a proposed structural relationship, not logical equivalence. The inherited meaning of CCC should remain governed by its originating SI specifications.

Future work should investigate alignment across predicates, unknown values, graded evidence, expression simplification and structural search. A CDE delta may add or remove a component, replace an operator, introduce an exception or alter a component's granularity. Such changes require semantic checks and independent validation.

Classical Boolean operators apply only when the operands have appropriate Boolean semantics. A three-valued interpretation may preserve unknown as unknown; continuous scores require a separately specified evaluation algebra. Absence of evidence is not logical negation.

**Next step:** build a small typed expression evaluator and compare fixed paired CCC with compositional alternatives on cases containing exceptions and interacting conditions. Evaluate correctness, complexity, coverage and interpretability.

**Relay:** SIF, WE-SIO, SELS-P and CEVI. See EXT-002 and Fig-012.

## 11. FD-009 — LLM-assisted evaluation at the point of structural growth

LLMs may serve as first-line proposal engines, fallback engines, co-evaluators, structural critics and co-evolution partners. In GRMI, an important extension is to invoke them when a new delta enters the Rule Calling Graph, not only after a rule has been extracted.

The architecture should separate the observation ledger, interpretation layer and evolving graph. LLM judgments can propose state alignment, semantic typing, hidden perspectives, alternative explanations and structural changes. They must not erase counterevidence, create fictitious observations or grant their own proposals validated status.

Future work should learn when LLM evaluation is worth its cost. Novel states, ambiguous edge semantics, conflicting evidence and high-impact structural deltas are plausible triggers. Routine cases may be handled by validated digital plugins. Disagreement between SI and LLM evaluations should become an addressable evaluation residual.

**Next step:** compare digital-only, post-hoc LLM, in-situ LLM and asynchronous hybrid evaluation using the same event streams and comparable call budgets. Measure semantic errors, cumulative error exposure, correction costs, abstention, latency and evidence preservation. Include incorrect LLM suggestions and adversarial inputs.

**Relay:** BLB-SHI, CDE and SIF. See EXT-003, EXT-004 and SPEC-007.

## 12. FD-010 — Learning the methods of evaluation

Evaluation itself is an intelligence capability. A system may learn which evaluator, scoring structure or validation method is appropriate for a particular scene.

An Evaluation Method SOS could index scene characteristics, evaluation methods, independent outcomes, resource costs and failure residuals. Learning may occur at parameter, operation, structural and governance levels. A repeatedly validated LLM-assisted evaluation method could become a digital plugin, while unfamiliar cases remain eligible for on-demand LLM assistance.

The central danger is circular justification: an evaluator must not be promoted solely because it agrees with its own prior judgments or the method it evaluates. Independent outcome checks, held-out cases and explicit evaluator versions are required.

**Next step:** compare fixed and learned evaluators on known outcomes and unseen boundary cases. Include missing context, abstention and evaluation cost. Measure false acceptance and false rejection separately.

**Relay:** MET, DGML-IFL and EXT-005.

## 13. FD-011 — Multi-plane evidence and validation intelligence

Observational Rule SOS, Transfer SOS, Validation SOS and Evaluation Method SOS may organize the same underlying world events differently. A native observation plane can preserve canonical identity while specialized planes provide different retrieval, evaluation and learning capabilities. Method SOS can additionally index reusable operations and their validated applicability.

Future research should investigate plane discovery, cross-plane addressing, provenance-preserving relay and perspective-dependent aggregation. The same experiment may be indexed in multiple planes, but those indexes do not create additional independent observations. Cross-plane disagreement may identify a missing perspective rather than an error that should immediately be averaged away.

**Next step:** compare a single graph with typed multi-plane organization on tasks requiring evidence retrieval, controlled transfer and validation. Measure duplicate counting, localization quality, retrieval cost and maintenance overhead.

**Relay:** MES-SI and Multi-Plane Organizational Intelligence. See EXT-006.

## 14. FD-012 — Structural intelligence compositional scaling and discovery

As an intelligence repository grows, its assets create new candidate combinations, transfers and critique relationships. With `N` distinct assets, there are `N(N-1)` ordered pairs of distinct assets. This is a combinatorial count, not a law of effective intelligence growth.

The Structural Intelligence Compositional Scaling Hypothesis (SICSH) proposes that relevant, interoperable and validated assets may improve the yield or efficiency of independently validated discoveries under a bounded resource budget. Incompatible semantics, redundant assets and search overhead may instead reduce yield.

Future work should distinguish the existence of a useful combination, its discoverability and its engineering realizability. Candidate discovery operators include extension, composition, transfer, critique, reorganization, maturation and governance. AQSI, residual-first search, multi-plane indexing and LLM-assisted proposal generation may help prioritize candidates.

**Next step:** compare random composition, typed retrieval, semantic retrieval, LLM-only proposals and residual-guided hybrid discovery. Measure validated novelty per unit cost, false promotion, maintenance burden and generalization. Report negative scaling regimes as well as positive ones.

**Relay:** ISGFTR, SIF, AQSI and UIERU. See EXT-008.

## 15. From individual capabilities to cooperative intelligence ecology

```mermaid
flowchart LR
    K[Digital kernel] --> R[Growing Rule SOS]
    K --> T[Growing Transfer SOS]
    R --> P[Provisional methods]
    T --> P
    P --> V[Independent validation]
    V --> M[Method SOS]
    V --> E[Evaluation Method SOS]
    E --> R
    M --> T
    R --> A[APIM learning opportunities]
    A --> T
    T --> A
    M --> D[Compositional discovery]
    E --> D
    D --> K
```

The proposed ecology is a functional architecture, not a proof of intelligence emergence. Feedback paths indicate opportunities for learning and structural evolution, not circular evidence dependencies. Each capability should remain replaceable, inspectable and independently testable.

## 16. Prioritization and resource governance

| Priority | Future directions | Reason |
|---|---|---|
| P1 | FD-001, FD-002, FD-004, FD-009 | Establish core semantics and three small discovery, maturation and governance loops |
| P2 | FD-003, FD-005, FD-006, FD-007, FD-008, FD-010, FD-011 | Extend validated local mechanisms and investigate cooperation |
| P3 | FD-012 and broader ecology | Investigate discovery scaling after useful assets and interfaces exist |

Priorities are provisional. The cost of discovering a research opportunity, preserving it and implementing it should be governed separately. A low-cost extension or residual record may preserve a valuable idea without committing scarce engineering resources.

Promote a direction when it has an explicit question, a feasible probe, a relevant baseline and a meaningful outcome. Defer it when prerequisites are missing. Reopen it when new evidence or a partner contribution changes its feasibility. Retire a proposed mechanism when evidence shows it is inferior within its intended scope, while preserving the learning record.

## 17. Future Relay package

A candidate future Relay Piece should follow the modular organization of a main text, specifications, examples, extensions, research records and figures only as needed. The smallest useful package may be a single counterexample or reproducible experiment.

```yaml
relay_candidate:
  id: GRMI-FD-004-RP-candidate
  status: proposed
  source_direction: FD-004
  receiving_program: IBMT
  learning_objective: test controlled transfer as a rule-maturation mechanism
  required_inputs:
    - versioned_rule_candidate
    - localized_residual
    - authorized_experiment_contract
  expected_return:
    - canonical_observation_ids
    - independent_validation_results
    - remaining_residuals
    - proposed_rule_delta
  acceptance: independent_review_within_declared_scope
  external_validity: unresolved
```

This is a proposed contract, not an executed relay. Receiving repositories need not adopt GRMI's terminology or architecture wholesale. A useful plugin, a falsifier or a refined interface is a valid return.

## 18. Research integrity and navigation

The directions in this document are hypotheses, design opportunities or proposed engineering activities. No experimental superiority, autonomous maturation or compositional scaling law is established by this agenda. Related work must be checked before making novelty claims. Any future empirical result should identify its data, code, evaluator, baseline, resource budget, scope and remaining residuals.

- [README](README.md) — research positioning.
- [START-HERE](START-HERE.md) — role-oriented reading paths.
- [CONTENTS](CONTENTS.md) — asset index.
- [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md) — evidence boundaries.
- [Testable Hypotheses](research/TESTABLE-HYPOTHESES.md) — falsifiable proposals.
- [Structural Claims Registry](research/STRUCTURAL-CLAIMS-REGISTRY.md) — identity and evolution.
- [Baselines and Related Work](research/BASELINES-AND-RELATED-WORK.md) — comparison framework.
- [Validation Roadmap](research/VALIDATION-ROADMAP.md) — immediate engineering priorities.
- [Open Residuals and Relay](research/OPEN-RESIDUALS-AND-RELAY.md) — addressable research opportunities.

The cross-program relay destinations and internal asset references are based on the planned v0.1.0 organization and require release-time verification.

## 19. Closing perspective

The long-term opportunity of GRMI is not merely to accumulate more rules or methods. It is to investigate whether intelligence structures can learn how to discover, evaluate, utilize and actively mature other intelligence structures under explicit constraints.

Preserve the distinction between possibility and evidence. Validate the smallest useful loop. Learn from failure. Help partner intelligence grow. Relay the learning opportunity without relaying unsupported confidence.

**From using mature intelligence to cultivating growing intelligence — toward intelligence-assisted intelligence discovery, one independently validated structural delta at a time.**
