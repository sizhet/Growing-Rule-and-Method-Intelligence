# GRMI — Glossary

**Growing Rule and Method Intelligence (GRMI)**  
*Digital Inference, Provisional Transfer, and Confidence-Governed Evolution*

- Version: v0.1.0
- Authors: Sizhe Tan & GPT-Obot
- License: Apache-2.0
- Status: Working terminology for a specification-first research program

## 1. Purpose and conventions

This glossary establishes a shared semantic vocabulary for GRMI papers, specifications, examples, extensions, and future implementation. Definitions are working research contracts, not claims that every proposed mechanism has been implemented or empirically validated. Established mathematical terms retain their conventional meanings. GRMI-specific extensions are explicitly identified as proposals.

Use [README](README.md) for the research overview, [START-HERE](START-HERE.md) for reading paths, and [CONTENTS](CONTENTS.md) for the asset index. Where an executable specification defines a more precise interface, that specification governs implementation. Resolve conflicting definitions through a versioned correction rather than silently changing their meaning.

## 2. Foundational intelligence vocabulary

| Term | Working definition |
|---|---|
| **GRMI — Growing Rule and Method Intelligence** | A research framework for discovering, provisionally utilizing, validating, refining, and relaying rules, transfers, methods, and evaluation methods under explicit confidence and resource governance. |
| **SI — Structural Intelligence** | Intelligence represented or supported by explicit structures, relationships, operations, constraints, evidence, and evolution mechanisms. This is the usage within the SI research program. |
| **SIF — Structural Intelligence Framework** | The broader framework for integrating structural intelligence capabilities and their interactions. |
| **Intelligence Unit (IU)** | An addressable capability with an identifiable function, interface, applicability boundary, and evidence or validation status. It need not be an autonomous agent. |
| **Growing Intelligence** | An intelligence asset whose definition, applicability, evidence, evaluation, or operational capability can evolve. Growth does not imply monotonically increasing confidence or performance. |
| **Mature Intelligence** | An asset that satisfies declared validation and governance requirements within a specified scope. Maturity is contextual and revisable, not absolute certainty. |
| **Intelligence Spillover** | A candidate capability or research direction discovered while investigating or using another capability. Its discovery does not establish its usefulness. |
| **Intelligence Relay** | The transfer of an addressable intelligence asset, evidence, residual, or learning opportunity to another unit or research program, with sufficient context for assessment and reuse. |
| **Collective Learning** | Accumulation and exchange of learning across multiple contributors or intelligence units, subject to provenance, compatibility, and independent assessment. |
| **Brain Unit (BU)** | A functional role in a modular intelligence workflow. The term does not assert biological equivalence or consciousness. |

## 3. Digital inference and transfer

| Term | Working definition |
|---|---|
| **State** | A versioned representation of relevant properties of an entity or situation under a declared perspective. |
| **Operation** | A specified transformation, action, or inference procedure with inputs, outputs, and applicability conditions. |
| **State–Operation–State Kernel** | A shared representational interface `(source_state, operation, target_state)` for expressing transitions, inference, and transfer. Sharing an interface does not make their semantics identical. |
| **Digital Inference** | Inference performed using explicitly represented premises, rules, state definitions, and operations. It may be deductive or empirical; the mode must be declared. |
| **Digital Syllogistic Inference** | Explicit deductive inheritance of a conclusion through valid premises and membership or subsumption relationships. |
| **Digital Transfer** | Explicit mapping of a source capability or operation to a target state or context, potentially requiring adaptation. |
| **IBMT — Imitation-Based Method Transfer** | The companion research direction that uses structural imitation and adaptation to transfer methods between related situations. |
| **Family Tree** | A perspective-dependent organization of related states or concepts. Edges must distinguish subsumption, instance membership, similarity, association, and part–whole relationships. |
| **Subsumption** | A semantic inclusion relation in which every member of a narrower class belongs to a broader class. |
| **Instance Membership** | The relation between an individual and a class to which it belongs. |
| **Structural Similarity** | Resemblance under a declared comparison method; it does not establish logical implication or substitutability. |
| **Applicability Contract** | Explicit conditions under which a rule, operation, or transfer may be considered for use. |
| **Transfer Delta (ΔM)** | An adaptation to a source method needed to construct a candidate target method. The notation `M_target = M_source + ΔM` is structural shorthand, not necessarily arithmetic. |
| **Strict Inheritance** | Inference licensed by valid premises and applicable logical rules, rather than by similarity alone. |
| **Default Rule** | A defeasible rule that may apply in ordinary circumstances but permits exceptions. |

For example, if `A′ ⊆ A` and every member of `A` satisfies `B`, then every member of `A′` satisfies `B`. An empirical association between `A` and `B` does not license the same deduction. An approximate transfer must instead be tested within its target scope.

## 4. SOS and evidence organization

| Term | Working definition |
|---|---|
| **SOS — State–Object–Servo** | A structural organization and retrieval mechanism for state-related objects, transitions, and associated knowledge. |
| **Rule SOS** | An SOS organization of rule candidates, observations, supporting and opposing evidence, scope, residuals, and validation history. |
| **Transfer SOS** | An SOS organization of source-to-target mappings, transferred operations, adaptations, and assessed target outcomes. |
| **Method SOS** | An SOS organization of problem contexts, methods, applicability, outcomes, and method evolution. |
| **Evaluation Method SOS** | An SOS organization of evaluation contexts, assessment methods, judgments, and independently assessed evaluator performance. |
| **Observational SOS** | Evidence organization derived from observed events without assuming experimental control. |
| **Validation SOS** | Evidence organization for explicitly designed tests, assessed outcomes, and their declared validation scope. |
| **Raw Evidence** | Original recorded observations and provenance, distinct from later interpretations. Corrections must be traceable; retention remains subject to applicable privacy and data governance. |
| **Interpretation Layer** | Versioned semantic judgments about observations, including state mappings, context, edge meaning, and uncertainty. |
| **Evidence Identity** | A canonical identifier for an observation or experiment outcome, allowing references across multiple SOS planes without counting it as multiple independent observations. |
| **Independence Group** | A grouping of observations that may share a source, episode, or dependency and therefore must not automatically be treated as independent samples. |
| **Exposure** | An eligible opportunity for a rule outcome to occur, including positive, negative, and unresolved outcomes. |
| **Counterevidence** | Evidence that challenges a claim within its declared applicability conditions. |
| **Weak Evidence** | Partial, indirect, noisy, or context-dependent evidence whose contribution requires explicit qualification. |
| **Evidence Coverage** | The fraction of a declared eligible population or exposure set for which a relevant outcome or condition is resolved. The denominator must be stated. |

Transfer SOS can accumulate relatively direct target-test outcomes when transfer experiments are controlled. Rule SOS often accumulates observations whose interpretation requires further investigation. Neither organization is automatically free of bias, confounding, or measurement error.

## 5. Calling Graph and directional discovery

| Term | Working definition |
|---|---|
| **Calling Graph** | A directed graph of addressable states or intelligence objects and typed relationships, with evidence and provenance references. |
| **Rule Calling Graph** | A Calling Graph used to organize candidate rule relationships and associated observations. Its edges are not automatically logical implications. |
| **Calling Path** | A sequence of connected graph relationships. Structural reachability, an observed trajectory, a validated operation chain, and a deductive proof are distinct path types. |
| **Event Count** | The number of eligible unique observations assigned to a relationship under a declared counting policy. |
| **Edge Capacity** | A nonnegative numerical limit used by a flow algorithm. Event count is one possible capacity policy. |
| **Max Flow** | The maximum feasible net flow between a specified source and sink under capacity and flow-conservation constraints. |
| **Forward Flow (F+)** | Maximum flow from A to B in a declared graph snapshot. |
| **Reverse Flow (F−)** | Maximum flow from B to A, computed separately in the same graph snapshot. |
| **Directional Flow Score (DFC)** | A proposed directional-asymmetry feature derived from forward and reverse flow, used for candidate discovery rather than as a calibrated truth probability. |
| **Vote Model** | An evidence aggregation model in which eligible observations contribute according to declared counting, weighting, and dependence policies. |
| **Path Provenance** | The evidence identities, contexts, time ordering, and semantic types needed to assess whether a graph path has the interpretation claimed for it. |
| **Graph Snapshot** | A versioned graph state with fixed definitions, capacities, evidence references, and aggregation policies. |

Two candidate directional features are:

```text
D1 = (F+ - F-) / F+          when F+ > 0
D2 = (F+ - F-) / (F+ + F-)   when F+ + F- > 0
```

D1 is at most 1 and can be arbitrarily negative; D2 lies in [-1, 1]. Undefined cases remain undefined. Reverse flow is not equivalent to a counterexample of `A → B`. Flow scores do not measure exposure denominators, causal effects, or independent evidence counts. Residual-network reverse arcs used by a max-flow algorithm are computational artifacts, not observed reverse events.

## 6. Confidence and competitive utilization

| Term | Working definition |
|---|---|
| **Confidence Governance** | Explicit control of how evidence, uncertainty, applicability, risk, and validation status influence intelligence utilization and evolution. |
| **Scoring Tree** | A hierarchical evaluation structure with typed branches, aggregation policies, evidence references, and localized residuals. |
| **Epistemic Confidence** | Assessment of how strongly evidence supports a claim within a declared scope. A numerical score is not automatically a probability. |
| **Transfer Confidence** | Assessment of the suitability and expected performance of a transfer in its target context. |
| **Utilization Readiness** | Assessment of whether a candidate is eligible for a particular action under its operational constraints and risk budget. |
| **Maturity Status** | Lifecycle classification determined by explicit validation requirements, not merely by a score threshold. |
| **Calibration** | Assessment of agreement between predicted probabilities and observed frequencies over a defined population. |
| **Confidence Contract** | A structured declaration of scope, evidence, score semantics, residuals, permitted use, validation requirements, and stopping conditions. |
| **Growing Provisional Rule (GPR)** | A rule candidate that may be considered for bounded use or testing before satisfying maturity requirements. |
| **Growing Provisional Transfer (GPTransfer)** | A candidate transfer whose mapping, adaptation, scope, and evidence evolve through controlled assessment. GPTransfer is preferred here to the ambiguous abbreviation GPT. |
| **Provisional Utilization** | Authorized, bounded use of a non-mature capability under explicit controls. |
| **Competitive Early Utilization** | The hypothesis that appropriately governed early use can produce net utility or learning advantages over waiting for maturity in some environments. |
| **Active Waiting** | Deliberate deferral accompanied by monitoring, information acquisition, or preparation for a later decision. |
| **Risk Budget** | An explicit bound on permitted exposure to loss or harm, with declared accounting and stopping rules. |
| **Hard Gate** | A mandatory condition that must be satisfied regardless of aggregate score or expected utility. |
| **Learning Value** | Expected or measured value of information and capability improvement obtained through an action, distinguished from its immediate operational reward. |

A utilization threshold is not a maturity threshold. Neither threshold overrides authorization, safety constraints, or missing critical evidence. A failed trial may increase knowledge while decreasing confidence in the tested candidate.

## 7. Active maturation and method learning

| Term | Working definition |
|---|---|
| **ARM-CIT — Active Rule Maturation through Controlled Imitation and Transfer** | A proposed mechanism for selecting and executing controlled imitation or transfer experiments to acquire informative evidence about a growing rule. |
| **Controlled Transfer Experiment** | A transfer test with explicit target scope, manipulated or matched conditions, outcome measures, constraints, and assessment protocol. |
| **Active Evidence Acquisition** | Deliberate selection or design of observations and experiments to obtain real, informative outcomes. It never means fabricating evidence. |
| **Positive Replication** | Testing whether a candidate capability reproduces an expected outcome under comparable conditions. |
| **Boundary Probe** | A test near a suspected applicability limit, intended to identify where a rule or method changes behavior. |
| **Exception Probe** | A test designed to expose a plausible counterexample or excluded condition. |
| **Residual-Driven Experiment Selection** | Choosing a test according to its expected ability to resolve a localized uncertainty, subject to resource and risk constraints. |
| **APIM — Active Partner Intelligence Maturation** | A proposed mechanism in which one intelligence unit uses its capabilities to create an explicit learning opportunity for another unit, with independently assessable outcomes. |
| **Growing Method Learning** | Learning in which candidate methods, adaptations, and applicability contracts evolve through proposal, implementation, assessment, and falsification. |
| **Provisional Method Proposal (PMP)** | A candidate method accompanied by an explicit scope, assumptions, evidence, risks, residuals, and validation plan. |
| **DGML-IFL** | Dynamic and Growing Method Learning through Iterative Falsification and Localization, the companion research program supporting method-learning loops. |
| **MET** | Method-learning and transfer research direction within the wider SI program. |
| **AQSI — Autonomous Questioning Structural Intelligence** | The companion research direction for generating and selecting informative questions and research actions. |
| **Servo** | An on-demand retrieval, search, or organizational capability that responds to a declared task or residual. |
| **Independent Validation** | Assessment sufficiently separated from proposal generation to detect errors and conflicts of interest, with its degree of independence documented. |

The six functional Brain Units used in GRMI are: Method Repository; Problem Slicing and Localization; Method Proposal; Engineering Implementation; Validation and Archiving; and Falsification and Iteration. These roles can be implemented by different components or by separated processes within a smaller system. Independence must be assessed rather than assumed from role names.

## 8. LLM-assisted evaluation and delta governance

| Term | Working definition |
|---|---|
| **LLM — Large Language Model** | A language model used in GRMI for candidate generation, semantic analysis, critique, evaluation assistance, or fallback. |
| **LLM First** | A workflow policy that initially solicits an LLM proposal or analysis where appropriate. |
| **LLM Fallback** | On-demand LLM assistance when existing digital capabilities cannot resolve a task. |
| **LLM Co-Evaluator** | An LLM contributing a qualified judgment alongside structural or numerical evaluators. |
| **Structural Critique** | Assessment of missing conditions, unsuitable granularity, semantic mismatch, conflicting evidence, or evaluation-structure defects. |
| **LLM-Assisted Structural Evaluation** | Use of LLM judgments to support evaluation of intelligence assets and the structures used to evaluate them. |
| **In-Situ Delta Evaluation** | Assessment of incoming evidence or proposed structural changes at or near the point of graph construction, rather than exclusively after graph aggregation. |
| **Delta Governance** | Admission, rejection, deferral, refinement, or rollback of proposed changes under versioned constraints. |
| **Evidence-Based Score** | A score calculated from declared observations and a specified evaluation procedure. |
| **LLM Judgment Score** | A model-generated assessment whose provenance, assumptions, and uncertainty are recorded separately from observations. |
| **Validated Assessment** | An assessment supported by a declared validation protocol and outcome evidence. |
| **Evaluation Residual** | A meaningful discrepancy or unresolved issue among evaluations, their assumptions, or their observed performance. |
| **Evaluation Method Learning** | Improvement of the parameters, operations, structures, or governance of evaluation methods through assessment of their performance. |
| **Digital Plugin** | A reusable explicit algorithm or capability that can be integrated into the framework through a declared interface and conformance contract. |

LLM judgments may suggest how to interpret observations but must not silently replace them. Multiple model judgments do not necessarily constitute independent evidence. A validated evaluation method may become a digital plugin where its behavior can be specified and tested.

## 9. Structural evolution and composition

| Term | Working definition |
|---|---|
| **CDE — Constrained Delta Evolution** | A structural evolution mechanism that represents proposed changes explicitly and governs their application through constraints, versioning, validation, and rollback where applicable. |
| **Delta (Δ)** | A declared change relative to an identified base version; it may modify evidence interpretation, structure, operation, or definition. |
| **Residual** | An unresolved difference, failure, missing condition, uncertainty, or limitation relative to a declared objective or expectation. |
| **Localization** | Identifying the particular component, condition, relationship, or scope associated with a residual. |
| **Residual-First** | A research or engineering strategy that uses explicit residuals to guide the next informative action. |
| **Perspective** | A declared view specifying which properties, definitions, contexts, and evaluation criteria are relevant. |
| **Hidden Perspective** | A candidate explanatory or discriminating dimension not represented in the current structure. |
| **Granularity** | The level of detail at which a state, operation, condition, or evidence unit is represented. |
| **Definition Evolution** | Versioned modification of the meaning, scope, or membership criteria of an intelligence object. |
| **CCC** | An existing SI structural capability or unit used in Two-Ways CCC. GRMI treats its internal semantics as an imported interface rather than redefining the acronym. |
| **Two-Ways CCC** | An SI architecture involving interacting forward and opposing CCC capabilities, whose relationship must be explicitly specified. |
| **BC-CCC — Boolean-Compositional Two-Ways CCC** | A proposed extension in which the opposing side may consist of a Boolean expression over multiple CCC predicates. Composition of both sides is a further research hypothesis. |
| **Unaligned AND** | A conjunction-oriented structural search or evaluation problem whose component conditions may require explicit alignment across different representations or granularities. |
| **Variable-Block** | A structural organization using blocks whose size or granularity can vary according to the relevant problem and perspective. |
| **Multi-Center CCC** | Organization of CCC capabilities around multiple interacting centers rather than a single fixed center. |

The defining BC-CCC extension is, schematically:

```text
CCC_positive <-> Phi(CCC_1, CCC_2, ..., CCC_n)
Phi = (CCC_1 AND CCC_2) OR CCC_3
```

Boolean composition requires predicates with declared truth semantics. In a three-valued implementation, unknown is distinct from false; under Strong Kleene semantics, NOT unknown remains unknown. A continuous confidence score is not a Boolean truth value without an explicit mapping. Logical implication is not causal inference. The opposing CCC is not necessarily logical negation of the forward CCC.

## 10. Multi-plane organization and discovery

| Term | Working definition |
|---|---|
| **Native Plane** | The primary representation in which an object or event is recorded or operated upon. |
| **Organizational Plane** | An additional indexing or relationship structure supporting retrieval, comparison, or evaluation without necessarily replacing the native representation. |
| **Multi-Plane Evidence Intelligence** | Organization of evidence across observational, transfer, validation, evaluation, or other planes with explicit cross-plane identity and semantics. |
| **Cross-Plane Relay** | Transfer of references, residuals, or learning opportunities between planes while preserving their evidence identity and interpretation boundaries. |
| **MES — Mountain-Echo Search** | The companion SI search hypothesis using calling, echoing, and grouping as an additional organizational dimension. |
| **UIERU — Universal Intelligence Evolution and Relay Unit** | The companion framework for addressable intelligence evolution and relay. |
| **Compositional Candidate Space** | The set of syntactically possible combinations of available intelligence assets under declared composition rules. |
| **SICSH — Structural Intelligence Compositional Scaling Hypothesis** | The conditional hypothesis that growth in relevant, interoperable, validated intelligence assets can improve discovery yield or efficiency under bounded resources. |
| **Discoverability** | The ability to locate a candidate capability under a search policy and resource budget. |
| **Realizability** | The ability to implement and validate a candidate capability under actual constraints. |
| **Intelligence-Assisted Intelligence Discovery** | Using existing intelligence assets to generate, localize, assess, and test candidate new capabilities. |

For N distinct assets, N(N−1) counts ordered pairs without self-pairing. It does not count useful, compatible, or validated capabilities. Combinatorial possibility is not an empirical scaling law.

## 11. Research and validation terminology

| Term | Working definition |
|---|---|
| **Structural Claim** | A stable, addressable statement about a proposed structure, mechanism, formal property, or empirical expectation. |
| **Testable Hypothesis** | A claim with specified observable outcomes, comparison conditions, and criteria that could contradict it. |
| **Open Question** | A research problem whose resolution remains incomplete or unspecified. |
| **Open Residual** | An addressable unresolved research issue with context, evidence, and a possible next action or relay target. |
| **Baseline** | A relevant alternative method or policy against which a proposed capability is compared. |
| **Ablation** | A controlled comparison removing or replacing a component to assess its contribution. |
| **Conformance Test** | A test of whether an implementation satisfies a declared specification. |
| **Constructed Example** | An illustrative fixture or scenario used to explain a mechanism or demonstrate a logical possibility or counterexample. |
| **Controlled Experiment** | An executed study with declared intervention, comparison, measurement, and control conditions. |
| **External Validation** | Assessment on independent data, contexts, or implementations beyond the original development setting. |
| **Falsification** | Evidence-based rejection or restriction of a claim within a specified scope. |
| **MVP — Minimum Viable Product / Prototype** | In GRMI, the smallest useful engineering loop capable of testing a specified mechanism. |
| **Spec-First** | Establishing explicit interfaces, semantics, constraints, and expected behavior before substantial implementation. |
| **Conformance Before Runtime** | Checking the essential contracts and fixtures before relying on a broader runtime system. |
| **Bottom-Up** | Developing and validating small useful mechanisms before integrating a larger intelligence ecosystem. |
| **Explicit Leftover** | Preserving unresolved work and limitations as identifiable assets rather than concealing them or treating them as resolved. |

## 12. Lifecycle and status vocabulary

| Status | Meaning |
|---|---|
| DISCOVERED | Candidate identified; no authorization or validation implied. |
| PROVISIONAL | Candidate has a declared contract for assessment or bounded use, subject to authorization. |
| VALIDATING | A declared validation process is underway. |
| MATURE | Declared maturity requirements have been met within scope. |
| SUSPENDED | Use is restricted or halted pending review. |
| SUPERSEDED | A newer version or replacement has been designated. |
| RETIRED | Active use has ended; historical provenance may remain. |

Research hypothesis states are separate: NOT_TESTED, INCONCLUSIVE, SUPPORTED_IN_SCOPE, CONTRADICTED_IN_SCOPE, and SUPERSEDED. Open residuals may be OPEN, PROBING, PARTIALLY_RESOLVED, RESOLVED_IN_SCOPE, or SUPERSEDED. These labels describe different objects and must not be substituted for one another.

## 13. Semantic guardrails

| Do not equate | Reason |
|---|---|
| Similarity with subsumption | Approximate resemblance does not license deduction. |
| Graph reachability with proof | Edge semantics and composition must be validated. |
| Reverse flow with counterevidence | B-to-A events do not establish A-and-not-B. |
| Directional score with probability | Asymmetry lacks the required probabilistic interpretation. |
| Event count with independent sample count | Observations may share dependencies. |
| Missing evidence with negative evidence | Unknown outcomes require separate representation. |
| LLM judgment with observation | A judgment is an interpretation, not a new observed event. |
| Provisional eligibility with authorization | Actual use requires applicable operational gates. |
| Higher confidence with wider scope | Refinement can improve performance by narrowing applicability. |
| Validation with maturity | A single test need not satisfy all maturity requirements. |
| Partner feedback with APIM | APIM explicitly targets a partner's learning opportunity and assessable maturation. |
| Cyclic learning with circular justification | Feedback loops are permitted; unsupported self-confirmation is not. |
| Combinatorial growth with capability growth | Useful combinations require compatibility and validation. |

## 14. Notation reference

| Symbol | Meaning |
|---|---|
| A, B, C | States, predicates, or conditions as explicitly typed in context. |
| A′ | A related or narrower state; the relationship must be specified. |
| S, O, T | Source state, operation, target state. |
| E, C, R, V | Evidence, confidence assessment, residual, validation/evolution record in the proposed IU tuple. Here C is overloaded with condition notation and must be disambiguated locally. |
| ΔE, ΔS, ΔM | Evidence, structural, and method changes respectively. |
| F+, F− | Forward and reverse maximum flows. |
| D1, D2 | Candidate directional asymmetry features. |
| ∧, ∨, ¬ | Logical conjunction, disjunction, negation. |
| Φ | A typed compositional expression. |
| p | A probability only where a probabilistic interpretation is established. |
| T_u, T_m | Illustrative utilization and maturity score thresholds, not universal constants. |
| J(a) | A candidate action-selection objective with declared units, weights, and constraints. |

## 15. Source map and terminology governance

The following planned repository assets provide more detailed contracts:

- [Digital inference and transfer kernel](specs/SPEC-001-Digital-Inference-and-Transfer-Kernel.md)
- [Rule SOS and evidence graph](specs/SPEC-002-Rule-SOS-and-Evidence-Calling-Graph.md)
- [Directional flow scoring](specs/SPEC-003-Directional-Flow-and-Vote-Scoring.md)
- [Growing rule confidence contract](specs/SPEC-004-Growing-Rule-Confidence-Contract.md)
- [Controlled transfer experiments](specs/SPEC-005-Controlled-Imitation-and-Transfer-Experiment.md)
- [Provisional method proposals](specs/SPEC-006-Provisional-Method-Proposal-and-Validation.md)
- [LLM-assisted delta evaluation](specs/SPEC-007-LLM-Assisted-Delta-Evaluation.md)
- [Lifecycle and relay](specs/SPEC-008-Growing-Intelligence-Lifecycle-and-Relay.md)
- [APIM](extensions/EXT-001-Active-Partner-Intelligence-Maturation.md)
- [BC-CCC](extensions/EXT-002-Boolean-Compositional-Two-Ways-CCC.md)
- [Structural claims registry](research/STRUCTURAL-CLAIMS-REGISTRY.md)
- [Open residuals and relay](research/OPEN-RESIDUALS-AND-RELAY.md)

When introducing or changing a term, record its stable identifier, definition version, semantic type, scope, source references, incompatible interpretations, and migration requirements. An unresolved definition conflict should become an explicit research residual. In particular, imported SI terminology and abbreviations should be reconciled with their originating repositories before release. The links above follow the planned repository layout and require final repository-level verification.

**Preserve semantic boundaries. Make intelligence addressable. Let definitions evolve without losing their provenance.**

*From using mature intelligence to cultivating growing intelligence.*
