# GRMI-001 — From Digital Transfer to Growing Rule and Method Intelligence

**Digital Inference, Provisional Transfer, and Confidence-Governed Evolution**

| Metadata | Value |
|---|---|
| Research program | Growing Rule and Method Intelligence (GRMI) |
| Authors | Sizhe Tan & GPT-Obot |
| Version | v0.1.0 |
| Date | 2026-11-28 |
| Status | Conceptual architecture and testable research hypotheses |
| License | Apache-2.0 |

## Abstract

Intelligence systems commonly distinguish knowledge acquisition from knowledge utilization. Yet in competitive and changing environments, waiting for a rule or method to become fully mature before using it may sacrifice opportunities for both action and learning. This paper proposes Growing Rule and Method Intelligence (GRMI), a specification-first research framework in which provisional rules, transfers, and methods can enter controlled utilization before maturity, subject to explicit confidence, scope, risk, and validation contracts.

The framework begins with a shared State–Operation–State representation for digital transfer and syllogistic inference. It distinguishes deductive inheritance from approximate transfer, and observational Rule SOS from directly validated Transfer SOS. Bidirectional flow and event-based voting are introduced as candidate rule-discovery mechanisms rather than proofs of truth. Multi-perspective scoring, LLM-assisted evaluation, controlled imitation and transfer, and Constrained Delta Evolution (CDE) form a proposed lifecycle for growing knowledge. The framework extends this lifecycle to method proposals and active cooperation between intelligence units.

The central hypothesis is that appropriately governed utilization can itself become a mechanism of intelligence maturation. This paper establishes the conceptual architecture, semantic boundaries, falsifiable claims, and bottom-up engineering entry points; it does not report completed experiments or establish superiority over existing learning methods.

**Keywords:** structural intelligence, rule learning, method learning, digital inference, provisional transfer, confidence governance, active learning, calling graph, LLM-assisted evaluation, structural evolution.

## 1. From using mature intelligence to cultivating growing intelligence

Must intelligence be mature before it becomes useful? Can one intelligence unit actively help another mature? Can a knowledge structure govern its growth at every incoming delta?

These questions motivate GRMI. A conventional rule engine primarily executes available rules. GRMI investigates the lifecycle through which rules and methods are discovered, provisionally utilized, tested, refined, and eventually promoted, restricted, or retired.

Consider a routing system that has learned a useful scheduling method in one environment. A related environment presents a new opportunity, but the method's applicability is uncertain. Waiting for exhaustive validation may be costly; immediate unrestricted deployment may be dangerous. A third option is a bounded trial that produces both operational value and information about the method's limitations.

The research object is therefore not simply an immature rule. It is an immature intelligence unit together with the mechanisms that govern its use and maturation.

![GRMI Grand Architecture](../figures/Fig-001-GRMI-Grand-Architecture.png)

*Figure 1. Planned architecture illustration: shared digital representation, growing rule and transfer knowledge, confidence governance, controlled utilization, validation, and structural evolution.*

## 2. A shared digital representation kernel

Imitation-Based Method Transfer (IBMT) motivates the representation:

```text
<Source State> <Operation> <Target State>
```

Let a knowledge record contain a source state S, an operation or relation O, and a target state T. A proposed transfer maps this record into a new context, potentially modifying the operation and target:

$$
(S,O,T) \rightsquigarrow (S',O',T').
$$

The same representational skeleton can express a rule and its application to a more specific state. For example, if all members of class A satisfy predicate B, and A' is a verified subclass of A, then every member of A' satisfies B, provided the predicates retain their meaning and the rule's scope is respected.

$$
\forall x\,[A(x)\Rightarrow B(x)],\quad
\forall x\,[A'(x)\Rightarrow A(x)]
\;\vdash\;\forall x\,[A'(x)\Rightarrow B(x)].
$$

A State Family Tree may support efficient inheritance and retrieval. However, a family-tree edge must carry typed semantics: logical subsumption, structural equivalence, approximate similarity, or contextual association are not interchangeable.

| Mode | Required basis | Output status |
|---|---|---|
| Deductive inheritance | Valid premises and subsumption | Logical consequence relative to premises |
| Default rule application | Defeasible rule and exception checks | Revisable conclusion |
| Approximate transfer | Relevant structural similarity and adaptation | Candidate requiring validation |
| Empirical rule discovery | Observational or experimental evidence | Hypothesis with scoped support |

A shared representation is not a shared proof procedure. In particular, similarity alone cannot justify deductive inheritance, and a successful operation in one state does not establish universal applicability.

The detailed kernel and its contracts are developed in [GRMI-002](GRMI-002-A-Shared-Digital-Kernel-for-Transfer-and-Syllogistic-Inference.md).

## 3. Transfer SOS and Rule SOS: two different evidence regimes

SOS denotes the State–Object–Servo knowledge organization used in the surrounding SI research program. Here, a Transfer SOS organizes source states, operations, target states, and transfer outcomes; a Rule SOS organizes evidence relevant to candidate relations and rules.

In a controlled transfer trial, the system can often observe whether a specified operation achieved a specified result. Such evidence is comparatively direct, although measurement error, context changes, and incomplete outcome definitions remain possible.

Observational Rule SOS is more difficult. A recorded transition from A to B may reflect causation, correlation, selection bias, an omitted condition, or a common cause. The same event can have different evidential value under different perspectives.

| Dimension | Controlled Transfer SOS | Observational Rule SOS |
|---|---|---|
| Primary record | Operation and measured outcome | Event and candidate relationship |
| Attribution | Often comparatively direct | Frequently ambiguous |
| Context interference | Can sometimes be controlled | Often extensive |
| Main residual | Adaptation or execution failure | Definition, scope, confounding, attribution |
| Growth mechanism | Repeated trials and adaptation | Evidence accumulation, refinement, active testing |

This is a distinction between evidence regimes, not an absolute classification of every transfer or rule. Observational transfers can be ambiguous, and experimentally tested rules can have relatively clean evidence.

A central GRMI opportunity is to convert selected observational rule-discovery problems into more controlled validation problems. See [GRMI-003](GRMI-003-Transfer-SOS-versus-Rule-SOS.md) and [GRMI-008](GRMI-008-Active-Rule-Maturation-through-Controlled-Imitation-and-Transfer.md).

## 4. Directional flow and vote-based rule discovery

A Rule Calling Graph may represent states as nodes and observed transitions as directed edges. Event counts, after explicit provenance and deduplication checks, may supply edge capacities. Let F+ be the maximum flow from A to B and F− the maximum flow from B to A, computed separately on the same eligible graph snapshot.

The original directional vote proposal is:

$$
D_1(A,B)=\frac{F_+-F_-}{F_+},\qquad F_+>0.
$$

A bounded alternative is:

$$
D_2(A,B)=\frac{F_+-F_-}{F_++F_-},\qquad F_++F_->0.
$$

The first score is undefined when F+ is zero and can be negative without a finite lower bound. The second lies between −1 and 1. Neither score is a calibrated probability of rule correctness. If both flows are zero, the bounded score is undefined rather than evidence of neutrality.

Circulating flow need not contribute to the net source-to-sink maximum flow; this does not justify discarding every edge belonging to a cycle. Path eligibility, temporal consistency, subject identity, and evidence dependence must be addressed separately. Aggregated edges may otherwise construct paths that no actual event sequence supports.

For example, 100 observed A-to-B transitions and zero reverse transitions may produce a directional score of 1. If 900 additional eligible A observations do not exhibit B, the direct conditional frequency is only 0.10. Reverse transitions are not equivalent to counterexamples A AND NOT B.

GRMI therefore treats flow as a replaceable discovery and localization plugin. Direct support, counterevidence, exposure counts, evidence independence, and controlled validation remain distinct scoring inputs. See [GRMI-005](GRMI-005-Directional-Flow-and-Vote-Based-Rule-Discovery.md).

## 5. Growing provisional intelligence

A provisional intelligence unit is a candidate rule, transfer, or method that has sufficient support for a specified bounded use, but has not satisfied its maturity criteria.

GRMI separates four evaluation dimensions:

- **Epistemic confidence:** support for a knowledge claim within its declared scope.
- **Transfer confidence:** support for applicability to a target state or scene.
- **Utilization readiness:** authorization under a specific action, risk, and resource contract.
- **Maturity status:** lifecycle state supported by validation history and unresolved residuals.

A discovery threshold, a utilization threshold, and a maturity threshold may differ. For a particular comparable scoring dimension, an illustrative policy could permit bounded utilization when a candidate exceeds a minimum threshold but remains below the maturity threshold. Actual authorization must additionally satisfy hard safety constraints, scope checks, reversibility requirements, and evidence-quality gates.

For a simplified binary decision with calibrated success probability p, gain G, failure loss L, and action cost C, expected net utility is:

$$
U=pG-(1-p)L-C.
$$

This is a decision illustration, not a complete governance algorithm. Waiting costs, information value, uncertainty, tail risks, and alternative actions must be considered. An uncalibrated Scoring Tree score must not be substituted for p. High-impact irreversible actions may be prohibited regardless of expected utility.

Competitive pressure motivates the research hypothesis; it does not override safety or establish that early utilization is always advantageous.

## 6. Confidence Scoring Trees and structural residuals

A growing rule requires more than an aggregate score. Its Scoring Tree should expose the evidence and residuals behind its evaluation.

```text
Growing Rule Evaluation
├── Directional flow and vote
├── Direct support and counterevidence
├── Evidence volume and independence
├── Scope and perspective coverage
├── Path integrity and temporal stability
├── Semantic and structural evaluation
└── Controlled validation results
```

The branches need not share a numerical scale. Missing evidence is distinct from negative evidence; hard constraints cannot be compensated for by unrelated high scores. Aggregation requires explicit semantics and calibration where applicable.

Suppose a candidate rule A → B has observed support of 0.70. Under two equally represented contexts C and NOT C, the support rates are 0.95 and 0.45. These hypothetical observations suggest that C may be a useful perspective for refinement. They do not establish that C causes the difference.

A candidate structural refinement is A AND C → B. It must be evaluated against held-out evidence, complexity cost, coverage loss, and competing explanations. The residual is not merely a low number: it is a localization signal for possible knowledge-structure evolution.

CDE can govern candidate changes such as node splitting, condition addition, exception representation, and rule retirement. Changes should be versioned, constrained, and reversible where feasible.

## 7. Active rule maturation through controlled imitation and transfer

Passive observation is valuable but may accumulate ambiguous evidence indefinitely. GRMI proposes Active Rule Maturation through Controlled Imitation and Transfer (ARM-CIT): use a candidate rule to design informative, bounded transfer experiments.

```mermaid
flowchart TD
    A[Observational Rule SOS] --> B[Candidate Rule and Residual]
    B --> C[Select Informative Target States]
    C --> D[Controlled Imitation or Transfer]
    D --> E[Measured Outcomes]
    E --> F[Validation and Falsification]
    F --> G[Promote Refine Split or Retire]
    G --> A
```

A State Family Tree can help select a positive test, a boundary test, and a contrasting test. Where feasible, target states should differ primarily along the suspected interfering perspective. Randomization, matched comparisons, repeated measurements, or appropriate causal designs can improve attribution.

For instance, a scheduling method may work well in a small routing network but fail when capacity constraints change. Instead of waiting for more uncontrolled events, the system can vary capacity in a simulator while holding other conditions fixed. The resulting evidence may localize the method's applicability boundary. Simulation outcomes must remain labeled as simulation evidence until external validity is established.

The goal is intelligent evidence acquisition, not evidence fabrication or confirmation of a preferred hypothesis. Experiments may invalidate the rule, reveal a different mechanism, or show that the question cannot be resolved with available resources.

This mechanism links Rule SOS and Transfer SOS as complementary organizational planes: rules guide experiment selection; validated transfer outcomes feed back into rule learning.

## 8. Growing method learning and active partner maturation

The same principle applies to the Method Proposal Brain Unit in Dynamic and Growing Method Learning through Iterative Falsification and Localization (DGML-IFL).

A proposal unit need not solve every downstream validation problem before emitting a candidate. It should instead provide a confidence contract that enables a downstream unit to evaluate, constrain, adapt, or reject the proposal.

A conceptual lifecycle is:

```text
Question / Residual
  → Method Retrieval and Proposal
  → Provisional Confidence Contract
  → Bounded Execution or Low-Cost Probe
  → Validation and Falsification
  → Residual Localization
  → Method Refinement / Promotion / Retirement
  → Method Repository and Relay
```

The contract should identify the method, intended scope, evidence basis, unresolved residuals, permitted actions, risk budget, stopping conditions, validation requirements, and responsible downstream unit.

This leads to Active Partner Intelligence Maturation (APIM): an intelligence unit uses its comparative advantage to actively create informative learning opportunities for another unit. A transfer unit may design experiments for a rule-learning unit; a validation unit may return localized failures to a proposal unit; a question-generation unit may identify the next useful probe.

APIM is broader than passive feedback. Its proposed distinguishing feature is deliberate selection of learning opportunities for a partner. Whether this yields better system-level learning than ordinary feedback is an empirical question.

## 9. LLM-assisted scoring and in-situ delta governance

LLMs can serve as initial knowledge providers and fallback solvers. GRMI proposes additional roles inside the growing knowledge structure: co-evaluation, structural critique, and candidate delta proposal.

An LLM may suggest hidden conditions, alternative explanations, semantic distinctions, duplicate evidence risks, inappropriate state granularity, or new scoring perspectives. Its judgment is heuristic unless independently validated; agreement among models does not establish independent evidence.

Crucially, evaluation can begin when a new event enters the Rule Calling Graph, rather than only after a rule has been extracted. An incoming event may trigger an edge update, a candidate node split, a new perspective, or a pending interpretation requiring further evidence.

Three logical layers should remain distinct:

1. Raw event records and provenance, preserved independently of model judgments.
2. Interpretations, heuristic scores, competing hypotheses, and proposed structural deltas.
3. Governed graph versions containing accepted structural changes and traceable evidence links.

An LLM must not erase an observation merely because it conflicts with prior knowledge. Suspected invalid or duplicate records can be flagged, with the reason and original record retained under the applicable data governance policy. Structural changes require appropriate conformance checks and validation.

A conceptual interface is:

$$
G_{t+1}=\operatorname{CDE}(G_t,\Delta E_t,\Delta S_t),
$$

where the evidence delta and candidate structural delta remain distinguishable. This is an architectural interface, not a completed update algorithm.

LLM calls should be on demand: routine, well-defined updates can use digital algorithms; novel, ambiguous, or contradictory deltas can trigger richer evaluation. Differences between SI and LLM evaluations become residuals for investigation, provided the evaluation targets are aligned. Validated evaluation experience can itself populate an Evaluation Method SOS.

## 10. A unified intelligence lifecycle without semantic collapse

A conceptual GRMI intelligence unit is represented as:

$$
I=\langle S,O,T,E,C,R,V\rangle,
$$

where S is the source state, O the operation or typed relation, T the target, E the evidence, C the confidence and utilization contract, R the residual set, and V the validation and version history.

This shared envelope supports interoperability; each unit type retains its own semantics. A deductive rule requires valid inference, an empirical rule requires evidence assessment, and a transferred method requires target-scene validation.

Candidate lifecycle states include discovered, provisional, validated within scope, restricted, suspended, and retired. Promotion is not necessarily monotonic: new evidence may require demotion, splitting, or withdrawal. Relay should preserve the contract and residuals rather than present a provisional unit as mature knowledge.

The proposed lifecycle is thus discovery → governed utilization → validation → evolution → relay → further discovery. Utilization is optional, and independent validation must remain possible even when operational use is prohibited.

## 11. Intelligence spillover and research boundaries

GRMI also preserves several related research openings without making them prerequisites for its MVP:

- Boolean-Compositional Two-Ways CCC: opposing or supporting evaluation processes may be composed through typed Boolean expressions. Unknown and weak evidence must not be conflated with classical falsehood.
- Active Partner Intelligence Maturation: cooperative units deliberately create learning opportunities for one another.
- Evaluation Method Learning: learn when and how different evaluation methods provide useful judgments.
- Multi-Plane Evidence Intelligence: separate observational and validation organization while maintaining traceable cross-plane relay.
- Structural Intelligence Compositional Scaling: a growing library of interoperable structures may increase the discoverability of new methods and research residuals. Candidate combination counts alone do not establish useful intelligence scaling.

These directions are preserved in the [extensions directory](../extensions/). Their names and architectures are proposed research constructs, not claims of established novelty or demonstrated effectiveness.

## 12. Bottom-up validation program

The first implementation should avoid dependence on a comprehensive autonomous intelligence platform. Small synthetic or controlled tasks can isolate the main mechanisms.

| Experiment | Comparison | Primary measurements |
|---|---|---|
| Digital inference and transfer | Typed inheritance versus similarity-only application | Invalid inference rate, scope violations |
| Flow-based discovery | Max flow versus direct conditional frequency and path-count baselines | Candidate ranking quality, false positives, computation cost |
| Active maturation | Passive observation versus random probes versus residual-driven controlled transfer | Validation cost, boundary recovery, held-out accuracy |
| Provisional utilization | Mature-only versus governed early use versus unrestricted early use in simulation | Cumulative utility, losses, constraint violations, time to maturity |
| LLM delta evaluation | Digital-only versus post-hoc LLM versus in-situ LLM | Graph errors, provenance retention, held-out rule quality, latency and cost |
| Partner maturation | Ordinary feedback versus deliberate partner-oriented probes | Learning efficiency, residual resolution, coordination overhead |

Experiments should use matched resource budgets, explicit ground truth where feasible, independent held-out validation, and repeated runs. LLM experiments should record model versions, prompts, evaluation rubrics, and variability. Report negative results and ablations rather than selecting only successful examples.

### 12.1 Falsifiable hypotheses

- **H1 — Shared kernel:** typed shared representations can reduce duplicated interfaces without increasing semantic errors. Failure: no meaningful interface benefit or increased invalid inference.
- **H2 — Provisional utilization:** governed early use can improve cumulative utility in selected environments under matched risk constraints. Failure: no improvement or unacceptable losses.
- **H3 — Active maturation:** residual-driven experiments can resolve rule boundaries more efficiently than passive or random acquisition. Failure: equal or worse performance at matched cost.
- **H4 — In-situ evaluation:** LLM-assisted delta governance can improve downstream graph and rule quality relative to post-hoc evaluation. Failure: no net benefit after accounting for bias, cost, and latency.
- **H5 — Partner maturation:** deliberate partner-oriented learning opportunities can improve system-level learning efficiency. Failure: coordination overhead or correlated errors erase the benefit.

All five hypotheses are open. No numerical experimental results are claimed in this paper.

## 13. Relationship to the broader SI research program

| Research direction | Role in GRMI |
|---|---|
| IBMT | Digital imitation, transfer, and controlled experiments |
| CEVI | Equivalence, scope, and inference boundaries |
| WE-SIO / SIF | Object organization, SOS, Scoring Trees, CCC |
| CDE | Constrained structural delta evolution |
| BM-ODWEI | Directional weak evidence and unknown perspectives |
| SP-READTI | Pre-confidence and active waiting |
| AQSI | Residual-driven question generation |
| DGML-IFL | Method proposal, validation, and iterative localization |
| MES-SI / Multi-Plane | Complementary organizational planes |
| UIERU | Intelligence lifecycle and relay |
| BLB-SHI | Hybrid LLM–SI intelligence |
| ISGFTR | Spillover, transfer, and further discovery |

GRMI's proposed contribution is the integration of these mechanisms around provisional intelligence maturation, rather than reintroducing every component as a new invention.

Relevant external research areas include defeasible reasoning, inductive logic programming, causal inference, active learning, experimental design, online learning, decision theory, and LLM-as-a-judge. A systematic comparison and novelty assessment remain necessary; see the planned [Baselines and Related Work](../research/BASELINES-AND-RELATED-WORK.md).

## 14. Reading and implementation roadmap

| Papers | Purpose |
|---|---|
| GRMI-002–004 | Representation, evidence regimes, and provisional utilization |
| GRMI-005–007 | Flow discovery, confidence scoring, and growing transfer |
| GRMI-008–010 | Active maturation, method proposals, and LLM delta governance |
| GRMI-011–012 | Co-evolution and engineering integration |

The [specifications](../specs/) will define interfaces and conformance requirements. The [examples](../examples/) will provide bottom-up laboratories. The [research layer](../research/) will preserve claims, evidence, baselines, hypotheses, and unresolved residuals. The [implementation directory](../implementation/) is an engineering entry point, not evidence of an existing runtime. The [relay directory](../relay/) provides a home for subsequent research increments.

## 15. Conclusion

Digital inference and digital transfer can share a representational foundation without sharing identical semantics. Rule SOS and Transfer SOS can cooperate without conflating observational evidence with controlled validation. Provisional intelligence can be considered for bounded utilization without being mistaken for mature knowledge.

The central GRMI research proposition is that intelligence maturation can become an actively governed computational process. A system may discover a candidate, expose its uncertainty, authorize a bounded trial, acquire informative evidence, localize failure, evolve its structure, and relay the resulting knowledge with its remaining residuals intact.

LLM-assisted evaluation extends this governance to the point at which new evidence enters a growing structure. Active partner maturation extends it to cooperation among intelligence units. Method learning extends it to the methods by which intelligence itself grows.

The practical ambition is not to eliminate uncertainty before intelligence becomes useful, nor to tolerate uncertainty indiscriminately. It is to make uncertainty explicit, actionable, testable, and capable of driving further learning.

**From using mature intelligence to cultivating growing intelligence.**

---

*Research status: v0.1.0 conceptual proposal. Companion documents and the figure referenced here are planned repository assets. This paper establishes a research direction and validation agenda; it does not claim completed implementation, empirical confirmation, or priority over existing research.*
