# START HERE — Growing Rule and Method Intelligence (GRMI)

**Digital Inference, Provisional Transfer, and Confidence-Governed Evolution**

Research program 101 · v0.1.0  
Sizhe Tan & GPT-Obot · Apache-2.0

> From using mature intelligence to cultivating growing intelligence.

## 1. What is this repository about?

GRMI investigates whether intelligence can become useful before it becomes mature, and whether appropriately governed utilization can itself help intelligence mature. Its objects include rules, transfers, methods, and methods of evaluation.

Three questions motivate the program:

- Must intelligence become mature before it becomes useful?
- Can one intelligence unit actively help another intelligence unit mature?
- Can intelligence govern its structural growth at each incoming evidence delta?

This is a specification-first research program, not a claim that a complete operational system has already been validated. The proposed benefits remain conditional on evidence quality, resource constraints, risk governance, and independent validation.

![GRMI Grand Architecture](figures/Fig-001-GRMI-Grand-Architecture.png)

*Figure 1. Conceptual architecture; the diagram does not establish empirical performance.*

## 2. The five-minute entry

Start with the [README](README.md), then read the abstract and central proposition of [GRMI-001](papers/GRMI-001-From-Digital-Transfer-to-Growing-Rule-and-Method-Intelligence.md). The essential distinction is between possessing a mature capability and possessing a provisional capability with an explicit learning and utilization contract.

A candidate rule may have enough evidence to justify a reversible experiment without having enough evidence to justify general deployment. A candidate transfer may be useful within a narrow target scope without being a universally reusable method. A method proposal may be ready for a downstream Brain Unit without being ready for production.

These distinctions make maturation a distributed, evidence-governed process rather than a requirement imposed entirely on the proposing unit.

## 3. Choose a reading path

| Reader | Recommended path | Intended outcome |
|---|---|---|
| AI researcher | GRMI-001 → 003 → 008 → 011 → research | Understand the research questions and falsifiable claims |
| Algorithm engineer | EX-001 → EX-003 → SPEC-001–003 → EX-004 | Understand the digital kernel and graph discovery mechanisms |
| LLM developer | GRMI-010 → EXT-003 → EXT-004 → SPEC-007 → EX-007 | Understand on-demand semantic evaluation and delta governance |
| Method-learning researcher | GRMI-007 → 009 → SPEC-006 → EX-008 → EXT-005 | Understand provisional methods and evaluation learning |
| SI researcher | GRMI-011 → EXT-001 → EXT-002 → EXT-006 → EXT-008 | Identify structural extensions and cross-program connections |
| Experimental researcher | CLAIMS-AND-EVIDENCE → TESTABLE-HYPOTHESES → BASELINES → VALIDATION-ROADMAP | Select a controlled comparison |
| Relay contributor | OPEN-QUESTIONS → OPEN-RESIDUALS-AND-RELAY → RELAY-INVITATION | Select an addressable residual and return useful evidence |

The numbered identifiers are indexed in [CONTENTS](CONTENTS.md). The paths are suggested, not mandatory prerequisites.

## 4. Bottom-up path: learn by examples

Begin with a concrete task rather than the complete architecture.

1. [EX-001 — Digital Syllogism and Family Tree Inheritance](examples/EX-001-Digital-Syllogism-and-Family-Tree-Inheritance.md): distinguish strict inheritance from approximate transfer. A shared representation does not make the two logically equivalent.
2. [EX-002 — Transfer SOS versus Rule SOS](examples/EX-002-Transfer-SOS-versus-Rule-SOS.md): compare directly tested transfer outcomes with heterogeneous observational evidence for a rule.
3. [EX-003 — Bidirectional Max Flow](examples/EX-003-Bidirectional-Max-Flow-Rule-Discovery.md): examine directional discovery and its counterexamples.
4. [EX-004 — Hidden Perspectives](examples/EX-004-Hidden-Perspectives-and-Rule-Refinement.md): discover additional conditions and measure the confidence–coverage tradeoff.
5. [EX-005 — Controlled Transfer](examples/EX-005-Controlled-Transfer-for-Active-Rule-Maturation.md): turn a localized uncertainty into an informative experiment.
6. [EX-006 — Provisional Method Learning under Competition](examples/EX-006-Provisional-Method-Learning-under-Competition.md): compare early controlled use with waiting and ungoverned use.
7. [EX-007 — LLM-Assisted Delta Governance](examples/EX-007-LLM-Assisted-Calling-Graph-Delta-Governance.md): compare semantic evaluation at admission time with later repair.
8. [EX-008 — Integrated Learning Loop](examples/EX-008-Integrated-Growing-Rule-and-Method-Learning-Loop.md): connect the local mechanisms into a candidate engineering loop.

The examples are constructed research fixtures unless accompanied by explicit execution records. They are not evidence of general real-world superiority.

## 5. The shared digital kernel

Read [GRMI-002](papers/GRMI-002-A-Shared-Digital-Kernel-for-Transfer-and-Syllogistic-Inference.md) and [SPEC-001](specs/SPEC-001-Digital-Inference-and-Transfer-Kernel.md).

The common State–Operation–State representation makes it possible to organize inference and transfer with shared interfaces. Strict syllogistic inheritance requires valid premises and applicable subsumption or membership relations. Approximate transfer requires alignment, scope, residuals, and target-specific validation. A family-tree link alone is not a proof of applicability.

## 6. Rule SOS: the deep-water research region

Read [GRMI-003](papers/GRMI-003-Transfer-SOS-versus-Rule-SOS.md), [GRMI-005](papers/GRMI-005-Directional-Flow-and-Vote-Based-Rule-Discovery.md), and [GRMI-006](papers/GRMI-006-Confidence-Scoring-Trees-for-Growing-Rules.md).

Transfer SOS can accumulate directly evaluated outcomes in controlled settings. Rule SOS must often interpret observational evidence affected by hidden perspectives, confounding, selection, dependence, and changing definitions.

For a directed evidence graph, let F+ and F− be independently computed maximum flows from A to B and B to A on the same snapshot. The proposed directional score is (F+ − F−)/F+ when F+ > 0. A symmetric alternative divides by F+ + F− when that denominator is positive.

These scores measure directional asymmetry, not rule truth probabilities. Reverse flow is not equivalent to counterevidence. For example, 100 positive A-to-B outcomes, zero reverse flow, and 900 negative eligible A exposures give a directional score of 1 but a resolved conditional frequency of 0.1.

See [SPEC-002](specs/SPEC-002-Rule-SOS-and-Evidence-Calling-Graph.md) and [SPEC-003](specs/SPEC-003-Directional-Flow-and-Vote-Scoring.md) for graph semantics and discovery boundaries.

## 7. Provisional intelligence and confidence governance

Read [GRMI-004](papers/GRMI-004-The-Competitive-Value-of-Provisional-Intelligence.md), [GRMI-007](papers/GRMI-007-Growing-Provisional-Transfer-Intelligence.md), and [SPEC-004](specs/SPEC-004-Growing-Rule-Confidence-Contract.md).

Keep epistemic confidence, transfer confidence, utilization readiness, and maturity status distinct. A high score does not override a failed hard constraint. A provisional utilization contract should identify scope, evidence, residuals, authorization, risk budget, stopping conditions, and the next validation action.

Waiting can be optimal when failure is irreversible or evidence is insufficient. Controlled early use is a candidate policy, not a universal obligation.

## 8. Active rule maturation: a central research opportunity

Read [GRMI-008](papers/GRMI-008-Active-Rule-Maturation-through-Controlled-Imitation-and-Transfer.md), [SPEC-005](specs/SPEC-005-Controlled-Imitation-and-Transfer-Experiment.md), and EX-005.

ARM-CIT proposes using controlled imitation and transfer to actively acquire informative evidence. Instead of only interpreting accumulated observations, a system may select an experiment that distinguishes competing explanations or localizes a boundary.

```mermaid
flowchart TD
 A[Observational Rule SOS] --> B[Candidate and residual]
 B --> C[Controlled transfer experiment]
 C --> D[Independent outcome evaluation]
 D --> E[Validation SOS]
 E --> F[CDE rule evolution]
 F --> A
```

The return may be support, counterevidence, a refined scope, or an unresolved residual. Not all observational questions admit safe interventions, and simulation results require external validation before generalization.

## 9. Growing method learning and Brain Unit relay

Read [GRMI-009](papers/GRMI-009-Growing-Method-Learning-and-Provisional-Method-Proposals.md), [SPEC-006](specs/SPEC-006-Provisional-Method-Proposal-and-Validation.md), and EX-008.

The six Brain Unit roles are Method Repository, Problem Slicing, Method Proposal, Engineering Implementation, Validation and Archiving, and Falsification and Iteration. They are functional roles, not a mandatory fixed sequence of six agents.

A proposal is not an authorization; an authorization is not a validation; a validation is not unconditional maturity. The proposing unit can relay an incomplete method under a contract rather than solving every downstream problem itself.

## 10. LLM-assisted evaluation at the incoming delta

Read [GRMI-010](papers/GRMI-010-LLM-Assisted-Delta-Scoring-and-Rule-Graph-Evolution.md), [SPEC-007](specs/SPEC-007-LLM-Assisted-Delta-Evaluation.md), and EX-007.

LLMs may serve as first-pass proposers, fallback resources, co-evaluators, structural critics, and partners in evaluation-method evolution. At graph construction time, they may suggest hidden conditions, semantic distinctions, granularity changes, and alternative interpretations.

Preserve three distinct layers: raw observation ledger, versioned interpretation, and governed Calling Graph. An LLM judgment must not silently replace an observation or count as independent outcome evidence. Uncertain interpretations may be deferred. CDE governs admission, revision, and rollback; independent validation governs promotion.

## 11. Eight extensions: choose a research frontier

| Extension | Entry question |
|---|---|
| [EXT-001](extensions/EXT-001-Active-Partner-Intelligence-Maturation.md) | Can one unit actively design learning opportunities for another? |
| [EXT-002](extensions/EXT-002-Boolean-Compositional-Two-Ways-CCC.md) | Can the opposing side of Two-Ways CCC be a Boolean composition of several CCCs? |
| [EXT-003](extensions/EXT-003-LLM-Assisted-Scoring-and-Structural-Evaluation.md) | Can LLMs improve evaluation structure, not just individual scores? |
| [EXT-004](extensions/EXT-004-LLM-Assisted-In-Situ-Delta-Governance.md) | Can semantic errors be localized before graph admission? |
| [EXT-005](extensions/EXT-005-Learning-the-Methods-of-Evaluation.md) | Can evaluation methods themselves be learned and validated? |
| [EXT-006](extensions/EXT-006-Multi-Plane-Evidence-and-Validation-Intelligence.md) | Can multiple organizational planes cooperate without duplicating evidence? |
| [EXT-007](extensions/EXT-007-Competitive-Intelligence-and-Early-Utilization.md) | When does controlled early utilization outperform waiting? |
| [EXT-008](extensions/EXT-008-Structural-Intelligence-Compositional-Scaling-and-Discovery.md) | Can a growing repository improve validated discovery yield under a fixed budget? |

These extensions preserve research opportunities rather than mandate immediate implementation. Boolean negation must not be confused with missing evidence; compositional candidate-space growth must not be confused with validated intelligence growth.

## 12. Start an engineering MVP

Consult the [implementation entry](implementation/README.md) and [VALIDATION-ROADMAP](research/VALIDATION-ROADMAP.md).

| Program | First useful deliverable |
|---|---|
| Phase 0 | Versioned contracts, evidence identity, deterministic fixtures |
| MVP-A | Typed graph and directional discovery compared with direct frequency and path-count baselines |
| MVP-B | Residual-driven controlled experiments compared with random and passive evidence acquisition |
| MVP-C | Digital-only, post-hoc, and in-situ LLM evaluation compared under matched budgets |
| MVP-D | Risk-governed provisional utilization policies |
| MVP-E | Evaluation-method learning and cross-plane evidence identity |
| MVP-F | Resource-normalized compositional discovery |

Prioritize A–C, beginning with their smallest independently testable components. Use the same task distributions, evaluation criteria, and comparable resource budgets. Record abstentions, failures, and costs as well as successes. Do not build the full ecosystem before validating its local loops.

## 13. Evidence and research navigation

- [CLAIMS-AND-EVIDENCE](research/CLAIMS-AND-EVIDENCE.md): claim and evidence boundaries.
- [TESTABLE-HYPOTHESES](research/TESTABLE-HYPOTHESES.md): experiments and falsifiers.
- [OPEN-QUESTIONS](research/OPEN-QUESTIONS.md): unresolved research questions.
- [BASELINES-AND-RELATED-WORK](research/BASELINES-AND-RELATED-WORK.md): comparison candidates and academic context.
- [STRUCTURAL-CLAIMS-REGISTRY](research/STRUCTURAL-CLAIMS-REGISTRY.md): stable claim identity and evolution.
- [VALIDATION-ROADMAP](research/VALIDATION-ROADMAP.md): staged engineering validation.
- [OPEN-RESIDUALS-AND-RELAY](research/OPEN-RESIDUALS-AND-RELAY.md): addressable research residuals and relay opportunities.

A specification is not an experiment. A constructed example is not a population estimate. A conformance test is not a comparative performance result. A supported claim remains bounded by its tested scope.

## 14. Join the intelligence relay

Read [RELAY-INVITATION](RELAY-INVITATION.md) and the [relay entry](relay/README.md). Select one residual rather than attempting to solve the entire research program.

A useful contribution may be a counterexample, a stronger baseline, an interface correction, a reproducible fixture, an experiment result, or a better evaluation method. Record the target claim or residual ID, source version, assumptions, procedure, evidence, remaining limitations, and proposed next action. Preserve negative results and distinguish proposed changes from accepted changes.

Cross-program relay opportunities include IBMT, DGML-IFL, MET, SIF, WE-SIO, CDE, UIERU, BLB-SHI, MES-SI, AQSI, and ISGFTR. These are candidate connections, not claims of completed integration.

## 15. Navigation and citation

Use [CONTENTS](CONTENTS.md) for the complete document index, [GLOSSARY](GLOSSARY.md) for terminology, [FIGURE-INDEX](FIGURE-INDEX.md) for illustrations, and [FUTURE-DIRECTIONS](FUTURE-DIRECTIONS.md) for longer-horizon research. See [CHANGELOG](CHANGELOG.md), [CITATION.cff](CITATION.cff), and [LICENSE](LICENSE) for versioning, citation, and licensing.

The DOI should be added only after registration. Repository links in this guide follow the planned v0.1.0 layout and should be checked against the release tree.

---

**Start with one useful example. Localize one meaningful residual. Validate one small intelligence loop. Relay what has been learned.**

From using mature intelligence to cultivating growing intelligence — one independently validated step at a time.
