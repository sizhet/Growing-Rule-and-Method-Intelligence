# Growing Rule and Method Intelligence (GRMI)

### Digital Inference, Provisional Transfer, and Confidence-Governed Evolution

**From Using Mature Intelligence to Cultivating Growing Intelligence.**

Research Program 101 · Version 0.1.0 · November 2026  
Sizhe Tan & GPT-Obot · Apache-2.0

> Intelligence does not always need to become mature before it becomes useful. Under appropriate confidence governance, controlled utilization may itself become a mechanism of intelligence maturation.

GRMI is a specification-first research program investigating how rules, transfers, methods, and evaluation methods can be discovered, provisionally utilized, independently validated, and continuously evolved. It connects digital inference with method learning and evidence-governed intelligence relay.

**Research status:** conceptual architecture, specifications, constructed examples, and proposed validation programs. Comparative performance, external validity, and general competitive advantage remain to be established. Research Program 101 is an internal series identifier, not a registered DOI.

![GRMI Grand Architecture](figures/Fig-001-GRMI-Grand-Architecture.png)

*Figure 1. Conceptual architecture. The functional modules shown are architectural roles, not evidence of an implemented runtime. The canonical six Brain Units are defined in SPEC-006.*

## 1. Three motivating questions

- Must intelligence become mature before it becomes useful?
- Can one intelligence unit actively help another intelligence unit mature?
- Can intelligence govern its own structural growth at every incoming evidence delta?

Conventional workflows often separate knowledge acquisition, validation, and deployment. GRMI investigates a controlled alternative: provisional knowledge may participate in bounded tasks and experiments, with the resulting evidence returned to its originating knowledge structure. The goal is not premature deployment, but a governed learning loop in which use, discovery, and validation can cooperate.

## 2. Four foundational research directions

| Direction | Research objective |
|---|---|
| Digital syllogistic inference | Reuse a shared State–Operation–State representation while preserving deductive semantics. |
| Growing provisional rules | Discover and refine empirical rules using evidence, counterevidence, and explicit scope. |
| Growing provisional transfer | Adapt source methods to target contexts through bounded experiments and localized deltas. |
| Growing method learning | Relay incomplete method proposals through specialized Brain Units for implementation, validation, and falsification. |

These directions share representational and governance mechanisms, but not necessarily the same inference semantics or validation requirements.

## 3. Shared digital inference and transfer kernel

A candidate intelligence object can be represented schematically as:

```text
IntelligenceUnit = <Source, Operation, Target, Evidence,
                    Confidence, Residual, Validation>
```

For strict inference, if A′ is a valid instance or subtype of A, and the rule A → B applies universally within the declared scope, then the corresponding conclusion follows for A′. Structural similarity or contextual association alone does not establish that premise.

For approximate transfer, a target method may instead be expressed as `M_target = M_source + ΔM`. The delta is a candidate adaptation, not a guarantee of success. Its validity must be assessed in the target environment.

See [GRMI-002](papers/GRMI-002-A-Shared-Digital-Kernel-for-Transfer-and-Syllogistic-Inference.md) and [SPEC-001](specs/SPEC-001-Digital-Inference-and-Transfer-Kernel.md).

## 4. Transfer SOS versus Rule SOS

SOS (State–Object–Servo) organizes state-related knowledge for retrieval and evolution. A controlled transfer can often be evaluated directly against an explicit target contract. An observational rule, by contrast, may depend on hidden perspectives, confounding, sampling bias, temporal changes, and ambiguous edge semantics.

| Transfer SOS | Rule SOS |
|---|---|
| Target-specific applicability | General or conditional regularity |
| Direct outcome checks where available | Accumulated and interpreted evidence |
| Adaptation and transfer residuals | Hidden conditions and definition residuals |
| Validated use within a contract | Scope-sensitive rule maturation |

Neither system is automatically reliable. Open-world transfer can also be difficult, and observational rules may sometimes admit direct verification. Their complementary strengths motivate active rule maturation.

## 5. Directional flow as a rule discovery mechanism

A typed evidence Calling Graph can assign nonnegative capacities to edges using event counts or an explicitly declared weighting policy. Compute independent maximum flows F+ from A to B and F− from B to A on the same graph snapshot.

The original candidate directional score is:

`D1 = (F+ − F−) / F+`, when F+ > 0.

A symmetric alternative is `D2 = (F+ − F−) / (F+ + F−)` when the denominator is positive. D1 is not bounded below; D2 lies in [−1, 1]. Undefined cases remain explicit.

These scores measure directional asymmetry, not the probability or causal validity of a rule. Reverse flow is not equivalent to counterevidence. Ordinary max flow does not ensure compatible event provenance or independent observations.

For example, 100 positive A outcomes, 900 negative A outcomes, and zero reverse flow can yield D1 = 1 while the observed conditional success frequency is only 0.10. Directional flow therefore belongs in a discovery or scoring branch, not an automatic proof mechanism.

See [GRMI-005](papers/GRMI-005-Directional-Flow-and-Vote-Based-Rule-Discovery.md), [SPEC-003](specs/SPEC-003-Directional-Flow-and-Vote-Scoring.md), and [EX-003](examples/EX-003-Bidirectional-Max-Flow-Rule-Discovery.md).

## 6. Confidence-governed provisional intelligence

A Scoring Tree can organize directional evidence, direct support, counterevidence, scope coverage, path integrity, stability, and validation results. Its branches should retain their semantics and residuals rather than hide disagreements behind a single aggregate score.

GRMI distinguishes epistemic confidence, transfer confidence, utilization readiness, and maturity status. A threshold crossing does not by itself authorize deployment. Hard constraints, risk budgets, reversibility, independent checks, and stopping rules govern provisional use.

Possible actions include UTILIZE, PILOT, PROBE, WAIT, and EXIT. Early use may provide immediate value and learning return, but may also incur losses, repair costs, and misleading feedback. Mature-only policies may be preferable in irreversible or high-risk settings.

See [SPEC-004](specs/SPEC-004-Growing-Rule-Confidence-Contract.md) and [EXT-007](extensions/EXT-007-Competitive-Intelligence-and-Early-Utilization.md).

## 7. Active Rule Maturation through Controlled Imitation and Transfer (ARM-CIT)

A central GRMI hypothesis is that some difficult observational rule discovery problems can be transformed into relatively cleaner validation problems by actively designing controlled imitation and transfer experiments.

```mermaid
flowchart TD
 A[Observational Rule SOS] --> B[Candidate rule and localized residual]
 B --> C[IBMT and experiment selection]
 C --> D[Authorized controlled transfer]
 D --> E[Independent outcome assessment]
 E --> F[Validation SOS]
 F --> G[CDE: refine, split, promote or retire]
 G --> A
```

The experiment may replicate a positive case, probe a boundary, seek a counterexample, or test a repair delta. Evidence is acquired through actual observation or execution, not generated by assertion. Simulation evidence remains distinct from real-world evidence.

A failed experiment may be especially valuable if it localizes a hidden condition. Active maturation is not a commitment to making every candidate rule succeed.

See [GRMI-008](papers/GRMI-008-Active-Rule-Maturation-through-Controlled-Imitation-and-Transfer.md), [SPEC-005](specs/SPEC-005-Controlled-Imitation-and-Transfer-Experiment.md), and [EX-005](examples/EX-005-Controlled-Transfer-for-Active-Rule-Maturation.md).

## 8. Growing method learning and Brain Unit relay

The Method Proposal Brain Unit need not complete the entire maturation process before proposing a useful candidate. A provisional proposal can carry its scope, assumptions, evidence, uncertainty, residuals, test plan, risk budget, and next authorized action to downstream units.

The canonical DGML-IFL relay roles are:

1. Method Repository
2. Problem Slicing and Localization
3. Method Proposal
4. Engineering Implementation
5. Validation and Archiving
6. Falsification and Iteration

These roles may operate asynchronously or recursively. Proposal is not authorization; authorization is not validation; validation within one scope is not universal maturity.

See [GRMI-009](papers/GRMI-009-Growing-Method-Learning-and-Provisional-Method-Proposals.md) and [SPEC-006](specs/SPEC-006-Provisional-Method-Proposal-and-Validation.md).

## 9. LLM-assisted structural evaluation and in-situ delta governance

LLMs may complement digital SI evaluation through semantic interpretation, hidden perspective discovery, structural critique, and candidate evaluation-method generation. Their role extends beyond first-response and fallback assistance to on-demand co-evaluation during graph construction.

Three layers must remain distinguishable:

- Raw observation ledger: preserve original evidence and provenance, subject to lawful data governance.
- Interpretation layer: record SI and LLM judgments, uncertainty, competing explanations, and residuals.
- Evolving Calling Graph: admit versioned structural deltas under CDE constraints.

An LLM judgment is not an independent observation or a calibrated probability by default. Disagreement is a research residual rather than a reason to average incompatible scores or suppress inconvenient evidence. Evaluation methods themselves may become learning objects and, after validation, reusable digital plugins.

See [GRMI-010](papers/GRMI-010-LLM-Assisted-Delta-Scoring-and-Rule-Graph-Evolution.md), [SPEC-007](specs/SPEC-007-LLM-Assisted-Delta-Evaluation.md), and EXT-003–005.

## 10. Intelligence spillovers and extensions

| Extension | Research opportunity |
|---|---|
| [EXT-001](extensions/EXT-001-Active-Partner-Intelligence-Maturation.md) | APIM: one intelligence unit actively designs learning opportunities for another. |
| [EXT-002](extensions/EXT-002-Boolean-Compositional-Two-Ways-CCC.md) | Extend the opposing CCC to a Boolean composition of multiple CCCs; explore composition on both sides. |
| [EXT-003](extensions/EXT-003-LLM-Assisted-Scoring-and-Structural-Evaluation.md) | LLM-assisted scoring and structural critique. |
| [EXT-004](extensions/EXT-004-LLM-Assisted-In-Situ-Delta-Governance.md) | Govern evidence interpretation and graph deltas at admission time. |
| [EXT-005](extensions/EXT-005-Learning-the-Methods-of-Evaluation.md) | Learn and validate evaluation methods themselves. |
| [EXT-006](extensions/EXT-006-Multi-Plane-Evidence-and-Validation-Intelligence.md) | Coordinate observational, transfer, validation, and evaluation-method planes without duplicating evidence. |
| [EXT-007](extensions/EXT-007-Competitive-Intelligence-and-Early-Utilization.md) | Compare controlled early utilization against mature-only and ungoverned policies. |
| [EXT-008](extensions/EXT-008-Structural-Intelligence-Compositional-Scaling-and-Discovery.md) | Investigate whether interoperable intelligence assets improve validated discovery yield under resource constraints. |

For Boolean-compositional Two-Ways CCC, an opposing structure may take the form `(CCC1 AND CCC2) OR CCC3`. This is not merely forward construction versus reverse decomposition. Unknown evidence is not false evidence, and continuous scores require explicitly defined semantics before Boolean composition.

Combinatorial candidate growth is mathematically distinct from useful intelligence growth. The latter remains a testable hypothesis.

## 11. Repository navigation

| Entry | Purpose |
|---|---|
| [START-HERE.md](START-HERE.md) | Recommended reading paths |
| [CONTENTS.md](CONTENTS.md) | Detailed repository index |
| [GLOSSARY.md](GLOSSARY.md) | Terminology and semantic boundaries |
| [FIGURE-INDEX.md](FIGURE-INDEX.md) | Twelve conceptual architecture illustrations |
| [FUTURE-DIRECTIONS.md](FUTURE-DIRECTIONS.md) | Research evolution opportunities |
| [RELAY-INVITATION.md](RELAY-INVITATION.md) | Contribution and collective learning entry |
| [implementation/](implementation/README.md) | Planned engineering implementation |
| [relay/](relay/README.md) | Incremental Relay Pieces |

The v0.1.0 documentation plan contains 12 papers, 8 specifications, 8 examples, 8 extensions, 7 research documents, and 12 figures, plus navigation and publication assets. Links to planned assets become operational when those files are installed in the repository.

## 12. Research and validation assets

- [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md): evidence classification and claim boundaries.
- [Testable Hypotheses](research/TESTABLE-HYPOTHESES.md): 15 candidate hypotheses and falsification criteria.
- [Open Questions](research/OPEN-QUESTIONS.md): 24 research questions.
- [Baselines and Related Work](research/BASELINES-AND-RELATED-WORK.md): comparison candidates and preliminary literature positioning.
- [Structural Claims Registry](research/STRUCTURAL-CLAIMS-REGISTRY.md): 18 addressable structural claims.
- [Validation Roadmap](research/VALIDATION-ROADMAP.md): staged engineering validation.
- [Open Residuals and Relay](research/OPEN-RESIDUALS-AND-RELAY.md): 18 initial residuals and relay opportunities.

## 13. Bottom-up MVP roadmap

| Program | Validation target | Priority |
|---|---|---|
| A | Shared kernel and directional rule discovery against direct frequency and graph baselines | P1 |
| B | Residual-driven controlled transfer against random probing and active learning | P1 |
| C | Digital-only versus post-hoc and in-situ LLM delta evaluation | P1 |
| D | Mature-only versus governed provisional and ungoverned utilization | P2 |
| E | Evaluation method learning and multi-plane evidence governance | P2 |
| F | Resource-normalized compositional discovery | P3 |

Start with deterministic fixtures, explicit contracts, and independent checkers. Then compare alternative policies under comparable resource budgets. Integrate only after the smallest useful loops have been tested. Report negative results, coverage, costs, uncertainty, and unresolved residuals.

The implementation directory is a planned engineering entry point, not a claim that a production runtime or empirical benchmark already exists.

## 14. Relationship to the wider SI research program

GRMI builds upon Structural Intelligence Framework (SIF), Imitation-Based Method Transfer (IBMT), DGML-IFL, Method Evolution and Transfer (MET), Constrained Delta Evolution (CDE), Autonomous Questioning Structural Intelligence (AQSI), UIERU, and Multi-Plane Organizational Intelligence. Additional relay opportunities connect CEVI, WE-SIO, BLB-SHI, SP-READTI, and ISGFTR.

The objective is not to replace established rule learning, causal inference, active learning, transfer learning, or decision-theoretic algorithms. GRMI investigates how such methods can participate as interoperable plugins in a governed, evolving intelligence framework. Novelty and comparative advantages require systematic literature comparison and independent validation.

## 15. Contribution and research integrity

Contributions may include counterexamples, stronger baselines, semantic corrections, executable fixtures, reproducible experiments, improved specifications, or localized residuals. A negative result is welcome when it clarifies the boundary of a claim.

Please preserve evidence identity, distinguish constructed examples from executed experiments, document assumptions, and avoid circular justification across collaborating intelligence units. Relay learning opportunities and reusable evidence rather than unsupported confidence.

## 16. Citation and license

Authors: Sizhe Tan & GPT-Obot.  
Title: *Growing Rule and Method Intelligence: Digital Inference, Provisional Transfer, and Confidence-Governed Evolution*.  
Version: 0.1.0 (2026).

See [CITATION.cff](CITATION.cff) for citation metadata and [LICENSE](LICENSE) for Apache-2.0 terms. A DOI should be added only after registration and verification. See [CHANGELOG.md](CHANGELOG.md) for version history.

---

## 📚 DBM-SI Series Navigation

See:\
[./research/DBM-SI-Series-of-gitHub-Repositories/DBM-SI-Series-of-gitHub-Repositories.md](./research/DBM-SI-Series-of-gitHub-Repositories/DBM-SI-Series-of-gitHub-Repositories.md)

---

**Discover intelligence. Utilize it under explicit constraints. Help it mature. Preserve its residuals. Relay its learning opportunities.**

*From using mature intelligence to cultivating growing intelligence — through independent validation, active partnership, and confidence-governed evolution.*
