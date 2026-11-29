# GRMI — Intelligence Relay

**Growing Rule and Method Intelligence (GRMI)**  
*Digital Inference, Provisional Transfer, and Confidence-Governed Evolution*

**Baseline:** v0.1.0 | **Authors:** Sizhe Tan & GPT-Obot | **License:** Apache-2.0

> From using mature intelligence to cultivating growing intelligence.

## 1. Purpose

This directory is the incremental research and evolution space of GRMI. It preserves new structural discoveries, counterexamples, engineering refinements, independently obtained evidence, and learning opportunities that emerge after the initial research baseline.

A Relay Piece (RP) is an addressable research contribution with an explicit relationship to existing intelligence assets. It may extend, challenge, refine, replace, or connect an existing mechanism. It need not establish a successful new capability to be valuable: a well-localized failure or a reproducible counterexample can be an equally important contribution.

The initial release establishes the relay entry point rather than claiming that subsequent Relay Pieces already exist.

## 2. Navigation

| Resource | Purpose |
|---|---|
| [GRMI README](../README.md) | Research overview and architecture |
| [START-HERE](../START-HERE.md) | Role-specific and bottom-up reading paths |
| [CONTENTS](../CONTENTS.md) | Research asset index |
| [RELAY-INVITATION](../RELAY-INVITATION.md) | Open invitation and contribution opportunities |
| [FUTURE-DIRECTIONS](../FUTURE-DIRECTIONS.md) | Longer-horizon research directions |
| [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md) | Unresolved research problems |
| [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md) | Claim and evidence boundaries |
| [Structural Claims Registry](../research/STRUCTURAL-CLAIMS-REGISTRY.md) | Stable structural claim identities |
| [Validation Roadmap](../research/VALIDATION-ROADMAP.md) | Validation priorities |
| [Implementation](../implementation/README.md) | Bottom-up engineering entry point |
| [CHANGELOG](../CHANGELOG.md) | Versioned research evolution |

## 3. From Asset Relay to Active Maturation Relay

Conventional intelligence relay transfers an existing method, specification, observation, or validated capability. GRMI proposes an additional mode: one intelligence unit may use its comparative advantage to help another unit acquire better evidence or resolve a structural residual.

[Active Partner Intelligence Maturation (APIM)](../extensions/EXT-001-Active-Partner-Intelligence-Maturation.md) makes this distinction explicit. For example, a Transfer SOS may help a Rule SOS mature by proposing controlled imitation or transfer experiments that discriminate among competing rule definitions. The recipient retains authority over its own structural updates. Experimental outcomes, including failures, must remain independently assessable.

A relay may therefore carry:

- An intelligence asset and its applicability contract.
- Evidence, provenance, and validation boundaries.
- A counterexample or an unresolved residual.
- A candidate structural delta or alternative evaluation method.
- A learning opportunity with a proposed experiment, resource budget, and stopping condition.

The last category is particularly important: a learning opportunity is not a validated result, and a proposal to help a partner is not authorization to act on its behalf.

## 4. Relay Modes

The following modes follow the lifecycle vocabulary in [SPEC-008](../specs/SPEC-008-Growing-Intelligence-Lifecycle-and-Relay.md).

| Mode | Intended contribution |
|---|---|
| REUSE | Apply an existing asset within its established scope. |
| PROVISIONAL_UTILIZATION | Propose bounded use of an immature asset under explicit governance. |
| ACTIVE_MATURATION | Design a learning opportunity that could improve a recipient asset. |
| FALSIFICATION | Challenge a claim with a counterexample or discriminating experiment. |
| REFINEMENT | Improve definitions, interfaces, scope, or structural organization. |
| EVALUATION_LEARNING | Improve the methods used to evaluate intelligence assets. |

A cross-repository relay may combine these modes. Each contribution should identify its primary mode and distinguish the original asset from the proposed delta.

## 5. Modular Relay Piece Convention

The preferred organization is a self-contained, incrementally extensible directory:

```text
relay/
├── README.md
└── RP-xxx-Short-Research-Title/       # create when research begins
    ├── README.md
    ├── RP-xxx-Short-Research-Title.md
    ├── extensions/                   # optional
    ├── specs/                        # optional
    ├── examples/                     # optional
    ├── research/                     # optional
    └── figures/                      # optional
```

A small relay may require only a README and a core research note. Add other assets when they serve a concrete research or engineering purpose. Do not create empty directories merely to conform to a template.

RP identifiers are local to this repository. Allocate the next unused identifier when a contribution is accepted for archival; retain that identity if its title or contents evolve. Cross-repository references should identify the repository, RP identifier, and version or commit where available.

Each RP README should state its motivation, parent assets, proposed delta, current evidence status, reading order, and remaining residuals. A substantial RP may additionally maintain its own claims, testable hypotheses, open residuals, and MVP validation roadmap.

## 6. Candidate Relay Directions

The following are research openings, not allocated RP identifiers or implementation commitments.

| Candidate direction | Smallest useful contribution | Entry asset |
|---|---|---|
| Digital inference and transfer semantics | A typed inheritance fixture that separates deduction from analogy | [SPEC-001](../specs/SPEC-001-Digital-Inference-and-Transfer-Kernel.md) |
| Rule SOS and directional discovery | A graph counterexample or comparison against direct conditional frequency | [EX-003](../examples/EX-003-Bidirectional-Max-Flow-Rule-Discovery.md) |
| Rule definition evolution | A hidden-perspective fixture with held-out scope and error measurements | [EX-004](../examples/EX-004-Hidden-Perspectives-and-Rule-Refinement.md) |
| Active rule maturation | A controlled transfer experiment that discriminates between rule hypotheses | [GRMI-008](../papers/GRMI-008-Active-Rule-Maturation-through-Controlled-Imitation-and-Transfer.md) |
| Provisional method learning | A bounded comparison of early utilization, waiting, and ungoverned use | [EX-006](../examples/EX-006-Provisional-Method-Learning-under-Competition.md) |
| In-situ delta governance | A reproducible comparison of deterministic, post-hoc LLM, and in-situ LLM evaluation | [EX-007](../examples/EX-007-LLM-Assisted-Calling-Graph-Delta-Governance.md) |
| Active partner maturation | A learning-opportunity contract with an independently assessed recipient outcome | [EXT-001](../extensions/EXT-001-Active-Partner-Intelligence-Maturation.md) |
| Boolean-compositional CCC | A typed AND/OR/NOT fixture preserving unknown states | [EXT-002](../extensions/EXT-002-Boolean-Compositional-Two-Ways-CCC.md) |
| Evaluation method learning | A held-out comparison of two versioned evaluation methods | [EXT-005](../extensions/EXT-005-Learning-the-Methods-of-Evaluation.md) |
| Multi-plane evidence | An evidence identity and deduplication fixture | [EXT-006](../extensions/EXT-006-Multi-Plane-Evidence-and-Validation-Intelligence.md) |
| Compositional discovery | A budget-matched comparison of random and residual-guided composition search | [EXT-008](../extensions/EXT-008-Structural-Intelligence-Compositional-Scaling-and-Discovery.md) |

## 7. Cross-Repository Relay Map

| Related research program | Candidate relay from GRMI |
|---|---|
| IBMT | Controlled imitation and transfer as active rule maturation |
| DGML-IFL / MET | Provisional method proposals, partner maturation, and evaluation method learning |
| SIF / WE-SIO | Boolean-compositional Two-Ways CCC and structural evaluation |
| UIERU | Learning-opportunity relay and APIM contracts |
| CDE | Versioned, reversible in-situ structural delta governance |
| BLB-SHI | LLM–SI co-evaluation and structural critique |
| MES / Multi-Plane Organizational Intelligence | Cross-plane evidence, validation, and residual localization |
| SP-READTI / AQSI | Confidence-governed early utilization, active waiting, and experiment question generation |
| CEVI / SELS-P | Typed equivalence, applicability, and compositional predicate semantics |
| ISGFTR | Intelligence spillover and compositional discovery hypotheses |

These are proposed intellectual connections, not assertions that the recipient repositories have already incorporated the extensions. Preserve source identity and avoid duplicating evidence when the same result is referenced from several repositories.

## 8. Minimal Relay Contract

The following illustrative YAML is a proposed contribution record, not an executable schema or an accepted RP.

```yaml
relay_id: null
status: PROPOSED
mode: ACTIVE_MATURATION
source:
  repository: Growing-Rule-and-Method-Intelligence
  version: v0.1.0
  asset: papers/GRMI-008-Active-Rule-Maturation-through-Controlled-Imitation-and-Transfer.md
recipient:
  asset: candidate-rule-sos
  version: null
residual: applicability-boundary-unknown
proposed_delta: controlled-transfer-boundary-probe
learning_objective: discriminate-between-competing-rule-definitions
scope: synthetic-routing-sandbox
budget:
  max_trials: 4
  real_world_execution: false
authorization: PENDING
validation:
  independent_checker: required
  outcome: NOT_TESTED
  evidence_refs: []
stop_conditions:
  - trial-budget-exhausted
  - safety-or-scope-violation
  - sufficient-discriminating-evidence
remaining_residuals:
  - external-validity
  - historical-causal-attribution
```

The contract should be adapted to the contribution. Missing information remains explicitly unknown. No evidence or confidence value should be invented to complete a record.

## 9. Relay Lifecycle and Admission

```mermaid
flowchart TD
    A[Existing asset or open residual] --> B[Relay proposal]
    B --> C[Scope, provenance and risk review]
    C --> D{Authorized and feasible?}
    D -->|No| E[Preserve proposal or residual]
    D -->|Yes| F[Bounded implementation or experiment]
    F --> G[Independent validation]
    G --> H{Outcome}
    H -->|Supported in scope| I[Candidate refinement or promotion]
    H -->|Contradicted or inconclusive| J[Counterexample or residual]
    I --> K[Versioned archival and relay]
    J --> K
    K --> A
```

Archival admission and maturity promotion are separate decisions. A speculative contribution can be archived with an explicit hypothesis label. Promotion of an intelligence asset requires the relevant validation and governance gates. A new RP does not automatically change the release version or invalidate the original baseline.

## 10. Research Integrity

Maintain the distinction between a constructed example, an executed conformance test, a controlled experiment, an observational result, and independent replication. Record negative outcomes and unknowns. Link to canonical evidence rather than counting the same observation again when it crosses a plane or repository.

Directional flow is a discovery score, not a probability of rule truth. Reverse flow is not automatically counterevidence. LLM judgments are interpretations or proposals, not observations. Provisional eligibility does not confer execution authorization. Boolean negation must not silently convert unknown evidence into falsehood.

Cyclic learning is permitted; circular justification is not. A recipient may reject a proposed delta. Preserve prior versions, dependencies, and the reason for each structural change. Where a relay challenges a claim, link the relevant registry entry and report the scope of the challenge rather than silently rewriting history.

## 11. Resource Governance and Engineering Priorities

Prioritize the smallest independently assessable contribution. The initial engineering focus remains MVP-A (digital inference and rule discovery), MVP-B (active rule maturation), and MVP-C (LLM-assisted in-situ delta governance). Later integration, competitive utilization, evaluation method learning, and compositional discovery should follow the evidence and available resources.

Discovery, preservation, and implementation have different costs. A promising spillover may be preserved as a short research note or an open residual without committing to immediate implementation. The proposed ordering is a resource allocation recommendation, not a fixed schedule.

## 12. Current Relay Index

| Relay Piece | Status | Notes |
|---|---|---|
| None allocated in the initial baseline | OPEN | Candidate directions are listed in Section 6. |

Update this index when a Relay Piece is actually added. Include its stable identifier, title, relative path, primary mode, evidence status, and relationship to the GRMI baseline. Record release-level changes in the root CHANGELOG when appropriate.

## 13. Invitation

Researchers and engineers are invited to contribute one small useful experiment, counterexample, specification refinement, evaluation method, or learning opportunity. See the [Relay Invitation](../RELAY-INVITATION.md) for broader participation guidance.

Preserve the evidence. Localize the residual. Help partner intelligence mature. Relay the next meaningful learning opportunity.

**From using mature intelligence to cultivating growing intelligence — through Collective Learning, active partnership, and independently validated structural evolution.**
