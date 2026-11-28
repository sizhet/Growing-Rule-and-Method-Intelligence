# EXT-001 — Active Partner Intelligence Maturation (APIM)

**Growing Rule and Method Intelligence (GRMI) — DOI 101 research program**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | **Status:** Research extension and testable architectural proposal  
**License:** Apache-2.0

## Abstract

Intelligence units ordinarily exchange requests, results, methods, and evidence. This extension proposes a further organizational capability: an intelligence unit may actively use its comparative advantage to improve the learning conditions of another intelligence unit. We call this Active Partner Intelligence Maturation (APIM).

The motivating example is the relationship between Rule SOS and imitation-based method transfer (IBMT). Observational rule discovery frequently encounters confounding perspectives, ambiguous evidence, and uncertain applicability boundaries. Transfer intelligence can respond not merely by supplying an existing method but by designing controlled transfer experiments that discriminate competing rule hypotheses. Independently reviewed outcomes can then improve both Rule SOS and Transfer SOS. This converts part of an otherwise difficult discovery problem into a more tractable validation problem.

APIM generalizes this relationship to method proposal, question generation, evaluation, structural evolution, and collective learning. It is a proposed organizational mechanism, not a claim that cooperation necessarily improves intelligence or that the architecture has already been empirically validated.

## 1. From intelligence utilization to intelligence cultivation

A conventional calling relationship asks a partner to solve a task. A feedback relationship returns information about the task outcome. A relay relationship makes an intelligence asset available for reuse, adaptation, or further evolution.

APIM adds an explicit learning objective directed at the partner itself. The assisting unit asks: **What can I do, using my own comparative advantage, to make this partner better able to solve future tasks?**

| Relationship | Primary output |
|---|---|
| Calling | Task result |
| Feedback | Outcome information |
| Relay | Reusable intelligence asset |
| APIM | A learning opportunity and independently assessable maturation evidence |

These categories overlap. A feedback or relay operation becomes an APIM operation when it deliberately targets a partner's learning residual and establishes a way to assess improvement. APIM does not require anthropomorphic intention, consciousness, or a human-like understanding of partnership. An explicit policy and learning contract are sufficient for the proposed engineering interpretation.

## 2. The motivating asymmetry: Transfer SOS and Rule SOS

SOS denotes State–Object–Servo organization in this research program. In controlled transfer, a source method is applied to a target state under a declared operation and acceptance test. The resulting success, failure, or unknown outcome can often be recorded directly within that experimental scope.

Rule SOS, by contrast, may aggregate observations from heterogeneous subjects, contexts, times, and acquisition processes. Directional flow and vote-based evidence can suggest a rule without establishing its validity. Hidden perspectives can make a seemingly strong rule unreliable or make a useful scoped rule appear weak.

The asymmetry is conditional: uncontrolled transfer is not automatically clean evidence, and a deductively established rule does not require statistical maturation. The important opportunity arises when a partner possesses a more controllable way to investigate a particular uncertainty.

## 3. The APIM mechanism

Let U be an assisting intelligence unit and V a recipient. Let R_V denote an addressable learning residual of V, K_U the capabilities of U, and B a resource and risk budget.

A proposed assistance operation is

```text
APIM(U, V, R_V, K_U, B)
  -> LearningOpportunity
  -> AuthorizedExperimentOrReview
  -> IndependentOutcome
  -> RecipientEvolutionProposal
  -> ValidatedMaturationOrExplicitResidual
```

The recipient may accept, reject, refine, or defer the opportunity. The assisting unit does not acquire unrestricted authority over the recipient. A successful task is not sufficient evidence of durable maturation: the recipient must demonstrate an improvement on a declared learning objective, such as better held-out performance, improved boundary localization, or reduced uncertainty.

The output can also be a justified suspension, narrower applicability scope, or retirement of a misleading rule. Maturation is not synonymous with increasing a confidence score.

## 4. Prototype: active rule maturation through controlled transfer

Consider the provisional scheduling rule A → B, where A denotes high stop density and B successful route consolidation. Historical evidence suggests a hidden capacity condition C and a ride-time prediction condition D. The refined candidate A AND C AND D → B still has unexplained failures.

Transfer intelligence can retrieve comparable route states, identify controllable variables, and propose experiments that distinguish competing explanations. For example, hold student count, vehicle capacity, route geometry, and nominal travel time fixed while varying turnaround delay in a sandbox.

| Trial | Nominal time | Delay | Total time | Independent checker (limit 45 min) |
|---|---:|---:|---:|---|
| T1 | 40 | 0 | 40 | PASS |
| T2 | 40 | 8 | 48 | FAIL |
| T3 | 35 | 8 | 43 | PASS |
| T4 | 35 | 12 | 47 | FAIL |

These are illustrative deterministic fixtures, not field observations. They discriminate a nominal-time-only checker from a total-time checker under the declared model. They do not prove that turnaround delay caused historical failures or that the simulated relationship generalizes to real transport operations.

Rule SOS may register a new candidate incorporating total time; Transfer SOS may register a revised preflight method. Both refer to the same canonical experimental records rather than counting the same observations twice as independent evidence. Historical residuals remain open until separately resolved.

See [GRMI-008](../papers/GRMI-008-Active-Rule-Maturation-through-Controlled-Imitation-and-Transfer.md), [SPEC-005](../specs/SPEC-005-Controlled-Imitation-and-Transfer-Experiment.md), and [EX-005](../examples/EX-005-Controlled-Transfer-for-Active-Rule-Maturation.md).

## 5. Bidirectional and multi-partner maturation

```mermaid
flowchart TD
    R[Rule SOS] -->|Residual and scope| T[Transfer Intelligence]
    T -->|Controlled experiment proposal| G[Authorization and budget gates]
    G --> X[Sandbox execution]
    X --> V[Independent validation]
    V -->|Rule evidence| R
    V -->|Transfer outcome| T
    V --> M[Method Repository]
    V --> E[Evaluation Method SOS]
    M -->|Improved method| T
    E -->|Validated evaluation plugin| G
```

The recipient's residual can itself improve the assisting unit by exposing a missing capability. A failed transfer may reveal a state representation defect, an inadequate experiment selection method, or an overly broad applicability claim. APIM therefore permits reciprocal and multi-center learning, but reciprocity is not a mandatory success condition for every transaction.

## 6. Generalization to the method-learning Brain Units

The DGML-IFL architecture supplies a natural family of partner relationships.

| Assisting unit | Recipient | Active maturation contribution |
|---|---|---|
| Method Repository | Problem Slicing | Expose previously useful decompositions and their boundaries |
| Problem Slicing | Method Proposal | Construct discriminating subproblems and missing-variable questions |
| Method Proposal | Engineering Implementation | Supply bounded alternatives with explicit implementation residuals |
| Engineering Implementation | Method Proposal | Create reproducible failure fixtures and cost measurements |
| Validation and Archiving | Method Repository | Design independent holdout tests and preserve negative results |
| Falsification and Iteration | All units | Localize counterexamples and propose targeted learning tasks |

AQSI can generate learning questions on behalf of partners. On-demand Servo can retrieve relevant state families, methods, and experiment candidates. The recipient's maturation contract determines whether an assistance proposal is useful enough to execute.

## 7. LLM–SI active partner maturation

An LLM can propose missing perspectives, critique ambiguous delta interpretations, and suggest new evaluation methods. SI can provide explicit state identities, provenance, constraints, counterexamples, and reproducible numerical checks.

For example, an LLM notices that a new Calling Graph delta confuses a predicted outcome with an observed outcome. Independent review confirms the distinction. A validated digital classifier or schema constraint may then be registered in Evaluation Method SOS and reused for later deltas.

This is a candidate path from LLM assistance to reusable digital evaluation intelligence. It does not imply that a single LLM judgment is evidence of truth or that the underlying LLM parameters have been updated. Improvement may reside in external memory, retrieval, plugins, or workflow policy. SI can also improve the LLM-assisted workflow by returning explicit counterexamples and validated context.

## 8. Learning-opportunity selection under resource constraints

An assisting unit should not pursue every possible partner residual. A candidate opportunity e may be ranked by an illustrative score:

```text
J(e) = wI * information_value(e)
     + wL * localization_value(e)
     + wU * expected_future_utility(e)
     - wC * resource_cost(e)
     - wR * risk_cost(e)
```

All terms require declared scales and provenance. Estimates may be uncertain; unknown values must not silently become zero. Hard authorization, safety, privacy, and reversibility gates precede ranking. The score is not a probability or a substitute for the recipient's acceptance decision.

The opportunity cost of assisting a partner includes delayed work on the assisting unit's own objectives. A scheduler may choose immediate assistance, asynchronous exploration, passive observation, or deferral. This is a meta-method-learning problem: learn when and how to help a partner learn.

## 9. Minimal learning contract

The following YAML is an illustrative interface, not a frozen cross-SPEC schema.

```yaml
apim_contract:
  id: APIM-001
  assistant_unit: transfer-servo
  recipient_unit: rule-sos
  recipient_version: R2
  residual_refs: [R-TURNAROUND-UNKNOWN]
  learning_objective: discriminate_nominal_and_total_time_checkers
  proposed_operation: controlled_transfer_sandbox
  baseline_ref: nominal-time-checker-v1
  acceptance_test_ref: independent-total-time-checker-v1
  evidence_plane: validation
  max_trials: 4
  risk_scope: simulation_only
  authorization: pending
  stop_conditions: [budget_exhausted, discriminating_result, invalid_fixture]
  provenance_policy: canonical_observation_ids
  evolution_policy: propose_only_until_independent_review
  unresolved_residuals: [historical_attribution, external_validity]
```

A completed contract should additionally record actual resource consumption, outcomes including failures and unknowns, evaluator identity and version, dependency references, recipient decision, and the resulting intelligence version. The recipient may reject an otherwise successful experiment as irrelevant to its learning objective.

## 10. Governance: cyclic learning without circular justification

APIM creates feedback cycles, which can amplify both useful learning and error. The following boundaries are essential:

- Preserve raw observations separately from interpretations and graph projections.
- Treat partner judgments as hypotheses until appropriately validated.
- Do not count relayed copies of evidence as independent observations.
- Separate proposal, authorization, execution, and validation roles; use independent checks appropriate to the risk.
- Keep training, discovery, and holdout evidence distinguishable.
- Permit negative evidence to reduce confidence, narrow scope, suspend, or retire intelligence.
- Apply CDE versioning, dependency invalidation, and rollback when an accepted interpretation changes.
- Prevent assistance from bypassing access control, recipient autonomy, or resource limits.

**Cyclic learning is permitted. Circular justification is not.**

## 11. Maturation is multidimensional

A partner may mature by improving predictive accuracy, expanding validated scope, reducing uncertainty, identifying an exception, lowering execution cost, or learning a more reliable evaluation method. These improvements can conflict. A narrower rule may be more reliable but less useful; a cheaper method may have a smaller operating envelope.

Record a maturation vector rather than forcing every outcome into a single confidence number:

```text
M = (heldout_quality, scope, residual_resolution,
     resource_efficiency, evaluation_reliability, risk)
```

Compare versions under aligned evaluation perspectives and declared baselines. If metrics disagree, preserve the tradeoff as an explicit decision residual. A change in scope requires coverage reporting; a change in test distribution requires a new comparison contract.

## 12. MVP and falsifiable hypotheses

Begin with two units, one residual, one controlled experiment pool, and one independent checker. A distributed multi-agent runtime is not a prerequisite.

Compare four policies under matched initial knowledge and explicit budgets:

1. Passive feedback only.
2. Recipient-requested assistance only.
3. Random proactive assistance.
4. Residual-driven APIM.

Measure time and cost to resolve the target residual, held-out quality, applicability coverage, false promotion rate, assistance overhead, and downstream utility. For passive observation, report elapsed time and acquisition cost separately from controlled experiment count. Repeat across different residual structures, noisy outcomes, and incomplete candidate sets.

| Hypothesis | Falsifying or limiting observation |
|---|---|
| H1: targeted assistance improves localization efficiency | Equal or greater cost without improved localization |
| H2: controlled transfer improves scoped rule maturation | No held-out improvement or unacceptable coverage loss |
| H3: partner learning can be reciprocal | One unit improves while the other accumulates uncompensated cost or error |
| H4: validated evaluation methods reduce repeated LLM calls | Plugin errors or maintenance costs outweigh saved calls |
| H5: governance limits error amplification | Shared false assumptions persist despite the prescribed checks |

These are proposed tests, not reported empirical results. Include cases where passive feedback or no assistance is superior.

## 13. Conformance fixtures for a minimal implementation

| ID | Fixture | Expected behavior |
|---|---|---|
| AP-01 | Missing recipient residual | Request clarification or defer |
| AP-02 | Unauthorized experiment | Block execution |
| AP-03 | Duplicate evidence relay | Preserve canonical identity; no extra independent vote |
| AP-04 | Negative experimental outcome | Retain and relay counterevidence |
| AP-05 | Budget exhausted | Stop or seek new authorization |
| AP-06 | Partner judgment without validation | Keep provisional status |
| AP-07 | Holdout quality decreases | Reject promotion or record tradeoff |
| AP-08 | Upstream interpretation superseded | Invalidate dependent assessments |
| AP-09 | Recipient rejects assistance | Record decision without forced mutation |
| AP-10 | Experiment resolves only a synthetic boundary | Preserve external-validity residual |

## 14. Collective learning and UIERU relay

A reusable APIM asset may contain not just a mature method, but a residual, experiment design, evidence contract, negative result, or validated learning strategy. This broadens the possible contents of an intelligence evolution and relay unit. A receiving system can reproduce the experiment, challenge its assumptions, or adapt it to a new perspective without inheriting an unsupported maturity claim.

Across organizations, the same mechanism requires consent, data minimization, explicit access boundaries, and reproducible provenance. Collective learning is a possible benefit of APIM, not an automatic consequence of increasing the number of connected agents.

## 15. Open residuals and research boundaries

- How should an assisting unit discover a partner's latent learning needs without unrestricted access to its internal state?
- How can information value be estimated when competing hypotheses are incomplete?
- How should assistance costs and benefits be attributed across multiple partners and time horizons?
- How can independent validation be maintained when units share models, datasets, or assumptions?
- When should assistance be asynchronous, and how should stale learning opportunities be invalidated?
- How can APIM avoid narrowing exploration around the assisting unit's own biases?
- Which maturation metrics generalize across symbolic, statistical, and hybrid intelligence units?

APIM is related to active learning, experimental design, machine teaching, cooperative multi-agent learning, and peer feedback. Its proposed distinctive emphasis is the explicit partner-directed learning contract, heterogeneous comparative advantage, residual localization, and governed relay of growing intelligence. A systematic related-work comparison is still needed; no priority or novelty claim is established here.

## 16. Relay map

Within GRMI, continue through [GRMI-011](../papers/GRMI-011-The-Co-Evolution-of-Rules-Transfers-and-Methods.md), [SPEC-008](../specs/SPEC-008-Growing-Intelligence-Lifecycle-and-Relay.md), [EX-008](../examples/EX-008-Integrated-Growing-Rule-and-Method-Learning-Loop.md), and [EXT-005](EXT-005-Learning-the-Methods-of-Evaluation.md).

Suggested cross-program relay targets: IBMT (controlled transfer as partner assistance), DGML-IFL (Brain Unit learning contracts), UIERU (relay of learning opportunities), AQSI (partner-directed question generation), and LLM–SI hybrid intelligence (evaluation co-evolution). These are proposed relay destinations, not claims that the external repositories have been updated.

Planned figure: `../figures/Fig-011-Active-Partner-Intelligence-Maturation.png`.

## 17. Conclusion

The important transition is from a network of intelligence units that exchange capabilities to a network that can deliberately improve the conditions under which its members learn. APIM proposes a bounded, independently validated mechanism for that transition.

> Do not merely use partner intelligence. Help it discover what it needs to learn. Create the conditions for informative evidence, preserve the residuals, and let independent validation govern maturation.

**From using mature intelligence to cultivating growing intelligence — together.**
