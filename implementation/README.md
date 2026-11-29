# GRMI Implementation

**Growing Rule and Method Intelligence (GRMI)**  
*Digital Inference, Provisional Transfer, and Confidence-Governed Evolution*

Version: v0.1.0 | Authors: Sizhe Tan & GPT-Obot | License: Apache-2.0

**Status: implementation roadmap and specification baseline.** This directory is an entry point for future engineering work. It does not claim that a GRMI runtime, benchmark suite, or integrated learning system has already been implemented.

[Repository overview](../README.md) · [Start here](../START-HERE.md) · [Specifications and examples](../CONTENTS.md) · [Validation roadmap](../research/VALIDATION-ROADMAP.md)

## 1. Engineering objective

From using mature intelligence to cultivating growing intelligence.

The implementation program investigates whether provisional rules, transfers, and methods can be used under explicit constraints while generating independently assessable evidence for their maturation. Its purpose is not to build a universal rule engine in the first release. It is to validate small, composable intelligence loops and preserve their evidence, limitations, and remaining residuals.

The initial engineering principles are:

- Bottom-Up: begin with a concrete problem and a small reproducible fixture.
- Spec-First: establish semantic contracts before selecting runtime technologies.
- Conformance Before Runtime: test invariants before integrating learning or autonomous execution.
- Residual-First: preserve failures and unresolved distinctions as addressable learning objects.
- Independent Validation: a proposal or evaluator must not certify its own correctness merely by repeating its judgment.
- Explicit Leftover: unknown context, untested scope, and unsupported assumptions remain visible.
- Collective Learning: relay reproducible assets and learning opportunities, not unsupported confidence.

## 2. Three priority MVPs

| MVP | Engineering question | Minimum deliverable |
|---|---|---|
| A — Digital inference and rule discovery | Can typed transitions support useful directional discovery without confusing reachability with proof? | Deterministic kernel, evidence graph, flow scores, exposure statistics and counterexamples |
| B — Active rule maturation | Can residual-driven controlled transfer resolve rule uncertainty more efficiently than passive or random acquisition? | Small sandbox, experiment selector, independent checker and versioned rule updates |
| C — In-situ delta governance | Can LLM-assisted semantic review improve graph quality at acceptable cost? | Replayable event stream, deterministic admission checks, optional LLM evaluator and auditable CDE commits |

These MVPs are proposed work packages, not completed milestones. Each can be implemented and evaluated independently before integration.

## 3. MVP-A: Digital inference and rule discovery

**Inputs:** typed state definitions, operation contracts, observations, perspective definitions, and eligible exposure records.

**Outputs:** strict inference results where premises justify them; transfer candidates; directional discovery scores; evidence references; explicit residuals.

Implement the shared State–Operation–State kernel without equating deductive implication with empirical transfer. A family-tree link may express subsumption, membership, similarity, association, or part-of relations. Only logically appropriate relations may support strict inheritance.

Construct a directed graph for a fixed perspective and snapshot. Compute forward and reverse maximum flow independently:

```text
F_plus  = max_flow(G, A, B)
F_minus = max_flow(G, B, A)
D1 = (F_plus - F_minus) / F_plus        if F_plus > 0
D2 = (F_plus - F_minus) / (F_plus + F_minus)
                                        if F_plus + F_minus > 0
```

Undefined scores remain undefined. D1 may be negative without a finite lower bound; D2 lies in [-1, 1]. Neither is a calibrated probability. Reverse flow is not a counterexample to A implies B. Shared provenance can invalidate interpretations of apparently independent paths.

Maintain a separate exposure ledger with positive, negative, unknown and excluded outcomes. Compare directional discovery against direct conditional frequency, simple path statistics, and perspective-conditioned baselines.

**First fixtures:** strict inheritance, exception isolation, zero denominators, asymmetric flow, cycles, duplicate observations, incompatible path provenance, and high directional score with low conditional success frequency.

**Source contracts:** [SPEC-001](../specs/SPEC-001-Digital-Inference-and-Transfer-Kernel.md), [SPEC-002](../specs/SPEC-002-Rule-SOS-and-Evidence-Calling-Graph.md), [SPEC-003](../specs/SPEC-003-Directional-Flow-and-Vote-Scoring.md), [EX-003](../examples/EX-003-Bidirectional-Max-Flow-Rule-Discovery.md), [EX-004](../examples/EX-004-Hidden-Perspectives-and-Rule-Refinement.md).

## 4. MVP-B: Active rule maturation through controlled transfer

Start with the constructed school-bus route consolidation scenario. No actual vehicle dispatch or student data is needed. Use a deterministic sandbox with capacity, ride-time and arrival-window constraints.

A candidate rule may suggest that high stop density supports successful consolidation. Capacity and turnaround delay are possible hidden perspectives, not established causal explanations of historical observations.

The minimum ARM-CIT loop is:

```mermaid
flowchart TD
    A[Provisional rule and residual] --> B[Select controlled transfer experiment]
    B --> C{Authorization and risk gates}
    C -->|Pass| D[Sandbox execution]
    C -->|Fail| R[Preserve residual or revise proposal]
    D --> E[Independent outcome checker]
    E --> F[Canonical evidence record]
    F --> G[Rule and transfer SOS updates]
    G --> H[Versioned refinement or falsification]
    H --> A
```

Compare passive evidence acquisition, random authorized experiments, and residual-driven experiments. Use matched budgets for active policies and report elapsed time separately for passive acquisition. Measure boundary error, residual resolution, false promotion, coverage, experiment cost and held-out performance.

APIM is an optional extension: a transfer unit proposes a learning opportunity specifically for a rule unit's unresolved residual. The recipient retains authority to reject the proposal. An experiment indexed in both SOS systems remains one canonical observation, not two independent votes.

**Source contracts:** [SPEC-004](../specs/SPEC-004-Growing-Rule-Confidence-Contract.md), [SPEC-005](../specs/SPEC-005-Controlled-Imitation-and-Transfer-Experiment.md), [EX-005](../examples/EX-005-Controlled-Transfer-for-Active-Rule-Maturation.md), [EXT-001](../extensions/EXT-001-Active-Partner-Intelligence-Maturation.md).

## 5. MVP-C: LLM-assisted in-situ delta governance

Preserve three separate layers: raw observations, interpretations, and evolving graph snapshots. Raw observations retain provenance and correction history, subject to applicable privacy and retention requirements. An LLM may challenge an interpretation but must not silently discard inconvenient observations.

The admission pipeline should check deterministic constraints first, then request semantic review on demand for ambiguous identity, edge semantics, hidden perspectives, granularity, provenance or conflicting evidence. The LLM returns a structured judgment, uncertainty and proposed residuals. CDE governs acceptance, refinement, splitting, deferral or rejection of the proposed structural delta.

Compare three policies on the same replayable stream:

1. Deterministic SI checks only.
2. SI checks plus retrospective LLM review.
3. SI checks plus on-demand in-situ LLM review.

Measure final graph errors, cumulative error exposure, false rejection, correction cost, model calls, latency and downstream discovery quality. Use mocked evaluators for deterministic conformance first; actual model evaluation is a separate experimental stage. Record model identifiers, prompts, response versions and sampling settings where available. Multiple model judgments are not automatically independent evidence.

**Source contracts:** [SPEC-007](../specs/SPEC-007-LLM-Assisted-Delta-Evaluation.md), [EX-007](../examples/EX-007-LLM-Assisted-Calling-Graph-Delta-Governance.md), [EXT-003](../extensions/EXT-003-LLM-Assisted-Scoring-and-Structural-Evaluation.md), [EXT-004](../extensions/EXT-004-LLM-Assisted-In-Situ-Delta-Governance.md).

## 6. Proposed implementation structure

The following directories are proposed, not asserted to exist in v0.1.0. Create them only when their first useful implementation or fixture is ready.

```text
implementation/
  README.md
  fixtures/              # Synthetic, versioned input and expected outcomes
  kernel/                # Typed states, operations, inference and transfer
  rule_sos/              # Observations, perspectives, graph and discovery
  experiments/           # Controlled transfer and experiment selection
  validation/            # Independent checkers and conformance tests
  results/               # Reproducible run manifests and measured outcomes
```

A small Python reference implementation using standard-library data structures is a suggested starting point, not a mandated technology stack. Graph libraries, persistent storage, LLM adapters and distributed execution can be introduced after local contracts are stable. No installation or run command is advertised until executable assets exist.

## 7. Minimum interface boundaries

The following are conceptual interfaces; normative schemas belong in the specifications.

```text
infer(premises, rule, scope) -> InferenceResult
propose_transfer(source, target, operation) -> TransferProposal
append_observation(event) -> ObservationRef
discover_direction(snapshot, source, target) -> DiscoveryResult
propose_experiment(residual, budget) -> ExperimentProposal
authorize(proposal, policy) -> AuthorizationDecision
execute_sandbox(authorized_proposal) -> OutcomeRef
validate(outcome, independent_contract) -> ValidationResult
review_delta(delta, snapshot) -> EvaluationJudgment
commit_delta(delta, base_version, decision) -> CommitResult
```

Every interface must distinguish an unavailable result from a negative result. Mutating operations should be idempotent where appropriate, reject stale base versions, and preserve traceability. Authorization is separate from confidence scoring. A failed or suspended proposal must not silently become executable.

## 8. Confidence and lifecycle governance

Keep epistemic confidence, transfer confidence, utilization readiness and maturity status separate. A Scoring Tree may combine aligned scores under a documented policy, but hard constraints cannot be overridden by an attractive aggregate score.

Use the lifecycle vocabulary DISCOVERED, PROVISIONAL, VALIDATING, MATURE, SUSPENDED, SUPERSEDED and RETIRED. Maturity is scoped and revisable. Provisional utilization requires an explicit authorization decision, bounded loss, monitoring, stopping criteria and reversibility where applicable.

Preserve the distinction between evidence-based scores, LLM judgments and independently validated assessments. Do not interpret a numerical score as a probability without calibration evidence.

See [SPEC-004](../specs/SPEC-004-Growing-Rule-Confidence-Contract.md) and [SPEC-008](../specs/SPEC-008-Growing-Intelligence-Lifecycle-and-Relay.md).

## 9. Integration after local validation

Only after the local loops demonstrate acceptable conformance should the program integrate provisional method proposals and the six DGML-IFL Brain Units: Method Repository, Problem Slicing, Method Proposal, Engineering Implementation, Validation and Archiving, and Falsification and Iteration.

A method proposal is not an authorization, validation result or maturity declaration. The proposal unit should be allowed to express uncertainty and hand off a bounded experiment rather than prematurely solve the downstream unit's task.

Later work may introduce Evaluation Method SOS, Boolean-Compositional Two-Ways CCC, multi-plane evidence organization and compositional discovery. These extensions should remain optional until their interfaces and incremental value are demonstrated.

See [SPEC-006](../specs/SPEC-006-Provisional-Method-Proposal-and-Validation.md) and [EX-008](../examples/EX-008-Integrated-Growing-Rule-and-Method-Learning-Loop.md).

## 10. Conformance before runtime

Minimum proposed acceptance checks:

| ID | Invariant |
|---|---|
| IMP-01 | Similarity alone cannot authorize strict syllogistic inheritance. |
| IMP-02 | Undefined flow scores are not replaced with zero or one. |
| IMP-03 | Reverse transitions are not counted as logical counterexamples. |
| IMP-04 | Duplicate evidence references do not inflate unique evidence counts. |
| IMP-05 | Unknown outcomes remain distinct from negative outcomes. |
| IMP-06 | An unauthorized experiment cannot execute. |
| IMP-07 | Hard safety constraints cannot be overridden by aggregate confidence. |
| IMP-08 | LLM judgments cannot silently overwrite raw observations. |
| IMP-09 | Stale structural deltas require reevaluation before commit. |
| IMP-10 | A rejected or failed experiment retains its residual and provenance. |
| IMP-11 | Promotion requires independent evidence within declared scope. |
| IMP-12 | Rollback preserves audit history and invalidates affected derived scores. |

These are proposed checks, not reported passing tests. The detailed SPEC fixtures remain authoritative.

## 11. Experiment records and reproducibility

Each future run should preserve a machine-readable manifest. For example:

```yaml
run_id: grmi-mvp-b-001
status: PLANNED
specification_version: v0.1.0
scenario: synthetic-route-consolidation
policy: residual-driven
fixture_digest: null
code_revision: null
random_seed: 42
experiment_budget: 4
independent_checker_ref: null
metrics: null
outcome_refs: []
remaining_residuals: []
```

The example is a proposed manifest, not an executed run. Report negative and inconclusive results alongside successful results. Separate constructed mechanism demonstrations from comparative experiments and external validation. Record exclusions, missing observations, resource costs and deviations from the experimental protocol.

## 12. Engineering gates and resource governance

| Gate | Required evidence before advancement |
|---|---|
| G0 — Specification | Semantic contracts and expected outcomes reviewed |
| G1 — Conformance | Relevant deterministic fixtures executed and recorded |
| G2 — Local mechanism | Reproducible small-loop behavior with explicit limitations |
| G3 — Comparative evaluation | Fair baselines, measured costs and held-out evaluation |
| G4 — Integration | Interface compatibility, provenance integrity and failure recovery |
| G5 — External validation | Independent assessment in a declared external scope |

These engineering gates complement, rather than replace, the research validation levels in the validation roadmap. No gate is presumed passed. If a mechanism fails, localize the residual before expanding the implementation. Preserve useful negative findings as research assets.

## 13. Contribution and relay

A useful first contribution may be one counterexample, one deterministic fixture, one independent checker, one baseline implementation, or one reproducible experiment. Large integrated systems are not required.

Document the target claim or hypothesis, input fixture, expected outcome, actual outcome, code revision, evidence provenance and remaining residuals. Use synthetic or appropriately authorized data. Never commit credentials or identifiable student records.

Consult [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md), [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md), [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md), and [Relay Invitation](../RELAY-INVITATION.md).

## 14. Closing principle

Validate the smallest useful intelligence loop. Preserve the evidence and the residual. Help partner intelligence mature. Integrate only what has earned its engineering confidence.

**From using mature intelligence to cultivating growing intelligence — one independently validated structural delta at a time.**
