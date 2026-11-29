# GRMI v0.1.0 — Initial Research and Specification Release

## Growing Rule and Method Intelligence (GRMI)
### Digital Inference, Provisional Transfer, and Confidence-Governed Evolution

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**License:** Apache-2.0  
**Release status:** Initial research and specification baseline

> **From using mature intelligence to cultivating growing intelligence.**

## 1. Release overview

Must intelligence become mature before it becomes useful? Can one intelligence unit actively help another intelligence unit mature? Can an intelligence system govern its structural growth at the point where new evidence arrives?

GRMI introduces a specification-first research program addressing these questions through a shared digital inference and transfer kernel, growing rule and method representations, confidence-governed provisional utilization, controlled experiments, and structural evolution.

The central hypothesis is that, under appropriate authorization, risk constraints and independent validation, provisional intelligence can sometimes provide useful capabilities before reaching maturity. Its controlled utilization may also create opportunities for further learning. This is a conditional research proposition, not a claim that premature utilization is universally beneficial.

![GRMI Grand Architecture](figures/Fig-001-GRMI-Grand-Architecture.png)

*Conceptual architecture; the specifications govern the precise semantics and interfaces.*

## 2. Four foundational research directions

- **Digital syllogistic inference:** investigate a shared State–Operation–State representation for deductive inference and method transfer, while preserving their distinct semantic and validation requirements.
- **Growing provisional rules:** organize observational evidence through Rule SOS and typed Calling Graphs, discover candidate rules, localize hidden perspectives, and refine their definitions and applicability boundaries.
- **Growing provisional transfer:** represent incomplete transfer knowledge explicitly, permit controlled adaptation within an authorized scope, and learn from localized success and failure.
- **Growing method learning:** allow provisional method proposals to participate in a governed Brain Unit relay, with downstream implementation, independent validation, falsification and iteration.

## 3. Research highlights

### Transfer SOS versus Rule SOS

A controlled transfer attempt can produce a directly assessable outcome under a specified operation and acceptance contract. Observational rule discovery, by contrast, may involve confounding, missing context, dependent observations, heterogeneous edge semantics and changing definitions. GRMI distinguishes these evidence regimes instead of treating their accumulated scores as interchangeable.

### Directional flow and vote-based discovery

The release investigates bidirectional maximum flow as a candidate-discovery mechanism over evidence Calling Graphs. For forward flow F+ and reverse flow F−, the proposed directional score is (F+ − F−)/F+ when F+ is positive. A symmetric alternative uses (F+ − F−)/(F+ + F−) when the denominator is positive.

These are directional structural indicators, not calibrated probabilities or deductive proofs. Reverse flow is not necessarily counterevidence. Exposure counts, independent evidence, path provenance, contextual applicability and validation remain separate requirements.

### Confidence-governed provisional intelligence

GRMI separates epistemic confidence, transfer confidence, utilization readiness and maturity status. A candidate may qualify for a bounded pilot without qualifying as a mature reusable method. Hard safety constraints, authorization, reversibility, resource budgets and stopping conditions govern actual execution. A numerical score alone cannot authorize utilization or promotion.

### ARM-CIT — Active Rule Maturation through Controlled Imitation and Transfer

Rather than relying exclusively on passive accumulation of ambiguous observations, a transfer intelligence unit may propose targeted experiments that distinguish competing rule hypotheses or localize hidden conditions. Controlled imitation and transfer can thereby turn selected rule-discovery questions into more tractable validation questions.

This approach connects IBMT with Rule SOS and the DGML-IFL learning loop. Experimental outcomes can support, refine, contradict or retire a candidate rule. Simulation results do not automatically establish real-world validity.

### APIM — Active Partner Intelligence Maturation

APIM extends the research meaning of intelligence relay: an intelligence unit may use its comparative advantage to design learning opportunities for another unit. The recipient retains its own acceptance criteria and evolution authority. The contribution is not merely a task result, but a learning opportunity together with independently assessable evidence and remaining residuals.

### LLM-assisted in-situ delta governance

LLMs may assist not only in method proposals and fallback reasoning, but also in structural evaluation as incoming evidence is interpreted and incorporated into a Calling Graph. Candidate roles include identifying semantic mismatches, hidden perspectives, inappropriate granularity, ambiguous edge types and missing validation opportunities.

Raw observations, interpretations and evolving graph structures remain distinct. LLM judgments are not observations, and contradictory evidence must not be discarded merely because it conflicts with a model's prior judgment. CDE-style versioned structural changes and independent checks govern admission and revision.

## 4. Eight research extensions

| Extension | Research direction |
|---|---|
| EXT-001 | [Active Partner Intelligence Maturation](extensions/EXT-001-Active-Partner-Intelligence-Maturation.md) |
| EXT-002 | [Boolean-Compositional Two-Ways CCC](extensions/EXT-002-Boolean-Compositional-Two-Ways-CCC.md) |
| EXT-003 | [LLM-Assisted Scoring and Structural Evaluation](extensions/EXT-003-LLM-Assisted-Scoring-and-Structural-Evaluation.md) |
| EXT-004 | [LLM-Assisted In-Situ Delta Governance](extensions/EXT-004-LLM-Assisted-In-Situ-Delta-Governance.md) |
| EXT-005 | [Learning the Methods of Evaluation](extensions/EXT-005-Learning-the-Methods-of-Evaluation.md) |
| EXT-006 | [Multi-Plane Evidence and Validation Intelligence](extensions/EXT-006-Multi-Plane-Evidence-and-Validation-Intelligence.md) |
| EXT-007 | [Competitive Intelligence and Early Utilization](extensions/EXT-007-Competitive-Intelligence-and-Early-Utilization.md) |
| EXT-008 | [Structural Intelligence Compositional Scaling and Discovery](extensions/EXT-008-Structural-Intelligence-Compositional-Scaling-and-Discovery.md) |

These extensions preserve research spillovers as independently addressable assets. In particular, Boolean-Compositional Two-Ways CCC investigates opposing CCC structures expressed through typed AND, OR and NOT compositions; evaluation method learning investigates the maturation of evaluators themselves; and compositional scaling remains a testable hypothesis rather than an established scaling law.

## 5. Research assets

The v0.1.0 release manifest is designed around the following assets:

| Asset category | Planned count |
|---|---:|
| Research papers | 12 |
| Specifications | 8 |
| Worked examples and laboratory designs | 8 |
| Research extensions | 8 |
| Research governance documents | 7 |
| Conceptual figures | 12 |
| **Core research assets** | **55** |

The complete planned repository includes 71 files, including navigation, implementation and relay entry points, citation metadata, license and release materials. See [CONTENTS.md](CONTENTS.md) for the detailed manifest and [FIGURE-INDEX.md](FIGURE-INDEX.md) for figure placement and interpretation boundaries.

## 6. Bottom-up implementation priorities

| MVP | Scope | Proposed comparison |
|---|---|---|
| A — Rule discovery | Digital inference, directional flow, hidden perspectives | Flow-based discovery versus direct conditional frequencies and provenance-aware alternatives |
| B — Active maturation | Controlled transfer, residual localization, partner learning | Passive acquisition versus random and residual-guided experiments |
| C — Delta governance | SI checks, LLM-assisted evaluation, graph evolution | Digital-only versus post-hoc and in-situ semantic evaluation |

Later investigations address competitive provisional utilization, evaluation method learning, multi-plane evidence organization and compositional discovery. Comparisons should control relevant budgets, preserve evidence identity, measure errors and costs, and use independent acceptance criteria.

## 7. Research status and limitations

This release establishes a conceptual and specification baseline. It does not announce a production-ready Rules Engine, an implemented autonomous method-learning platform, or independently replicated performance improvements.

Worked examples and synthetic fixtures illustrate proposed mechanisms. Conceptual figures and illustrative curves are not empirical performance measurements. Formal conformance, comparative experiments, calibration, external validation and systematic related-work assessment remain necessary. The research registry distinguishes hypotheses from supporting evidence and records unresolved residuals.

- [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md)
- [Testable Hypotheses](research/TESTABLE-HYPOTHESES.md)
- [Structural Claims Registry](research/STRUCTURAL-CLAIMS-REGISTRY.md)
- [Validation Roadmap](research/VALIDATION-ROADMAP.md)
- [Open Residuals and Relay](research/OPEN-RESIDUALS-AND-RELAY.md)

## 8. Getting started

Begin with [START-HERE.md](START-HERE.md) for role-oriented reading paths, or follow the examples from digital syllogism through the integrated growing rule and method-learning loop. Use [GLOSSARY.md](GLOSSARY.md) for semantic boundaries and [implementation/README.md](implementation/README.md) for proposed engineering entry points.

## 9. Collective Learning and Intelligence Relay

GRMI invites contributions from researchers and engineers working on rule learning, causal discovery, active learning, experiment design, method transfer, LLM evaluation, multi-agent learning and structural computation.

A useful contribution may be a single counterexample, a reproducible fixture, a better baseline, a clarified interface, a localized residual, or a controlled experiment that helps a partner intelligence unit mature. Negative results are welcome.

Candidate relay directions connect GRMI with IBMT, DGML-IFL, MET, SIF, WE-SIO, UIERU, CDE, BLB-SHI, AQSI, SP-READTI and multi-plane organizational intelligence. These are proposed research connections, not claims of completed integrations.

See [RELAY-INVITATION.md](RELAY-INVITATION.md), [FUTURE-DIRECTIONS.md](FUTURE-DIRECTIONS.md) and [relay/README.md](relay/README.md).

## 10. Citation and license

Use [CITATION.cff](CITATION.cff) for citation metadata. Cite the specific version and registered DOI when available. The DOI and publication date are determined by the actual release and archive registration; no identifier is asserted here.

The intended repository license is Apache-2.0; see [LICENSE](LICENSE). Authors: Sizhe Tan & GPT-Obot.

---

**Discover intelligence. Utilize it under explicit constraints. Help it mature. Preserve its residuals. Relay its learning opportunities.**

**From using mature intelligence to cultivating growing intelligence — through independent validation, active partnership, and confidence-governed evolution.**
