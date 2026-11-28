# GRMI — Structural Claims Registry

**Growing Rule and Method Intelligence**  
*Digital Inference, Provisional Transfer, and Confidence-Governed Evolution*

- Research series: DOI repository 101 (series identifier, not a registered DOI)
- Version: v0.1.0
- Authors: Sizhe Tan & GPT-Obot
- License: Apache-2.0
- Status: Proposed structural registry; empirical validation pending

## 1. Purpose

This registry makes the structural claims of GRMI individually addressable, inspectable, falsifiable, and relayable. It complements `CLAIMS-AND-EVIDENCE.md`, which describes evidential support, and `TESTABLE-HYPOTHESES.md`, which defines experimental questions. The registry describes what structural mechanism is being claimed, its semantic contract, dependencies, and conditions for revision.

A structural claim is not automatically a theorem, a validated algorithm, or a production capability. A specification establishes an intended contract; a constructed example demonstrates a mechanism or counterexample within its assumptions; empirical evidence is required for claims of comparative performance.

## 2. Identity and registry conventions

`GRMI-SC-001` through `GRMI-SC-018` are stable local identifiers. They correspond to `CL-001` through `CL-018` in the evidence ledger. A claim identifier survives compatible clarification. A semantic change that alters the proposition or its scope requires a new revision, with a new identifier if the old and new propositions must coexist independently.

The registry distinguishes three axes:

- **Claim kind:** deductive, mathematical, architectural, or empirical hypothesis.
- **Evidence state:** derived under assumptions, illustrated, specified, untested, supported in scope, contradicted in scope, or inconclusive.
- **Lifecycle:** active, under revision, suspended, superseded, or retired.

These axes must not be collapsed into a single confidence number. An active architectural proposal can remain empirically untested. A contradicted claim remains addressable. All initial records below are active proposals or scoped deductions; no independent replication is asserted.

## 3. Canonical claim contract

```yaml
claim_id: GRMI-SC-009
revision: 1
claim_ref: CL-009
hypothesis_refs: [H-007]
kind: empirical_hypothesis
lifecycle: active
evidence_state: illustrated
proposition: Residual-driven controlled transfer may accelerate scoped rule maturation.
scope:
  environment: authorized controlled experiments
  exclusions: [uncontrolled causal attribution, unrestricted deployment]
assumptions:
  - informative interventions are feasible
  - outcomes are independently assessable
inputs: [rule_candidate, localized_residual, transfer_method, experiment_budget]
outputs: [validation_evidence, evolution_proposal, unresolved_residual]
invariants:
  - preserve original observations
  - preserve counterevidence
  - do not count one observation twice
dependencies: [GRMI-SC-003, GRMI-SC-006, GRMI-SC-008]
validation:
  program: MVP-B
  status: not_tested
  falsifier: No meaningful improvement over matched-budget baselines in the declared scope.
provenance:
  paper: GRMI-008
  specification: SPEC-005
  example: EX-005
relay_targets: [IBMT, DGML-IFL, AQSI]
```

The example is a proposed serialization, not an implemented schema. Production records must use a validated schema, versioned references, and explicit unknown values rather than invented measurements.

## 4. Foundation claims

### GRMI-SC-001 — Shared digital inference and transfer kernel

**Claim:** State–Operation–State representations can provide a shared interface for digital transfer and inference without equating their semantics.

**Contract:** source state, operation or rule, target state, applicability predicate, evidence and validation references. Strict inference and approximate transfer are distinct modes.

**Boundary:** interface reuse does not establish logical equivalence, transfer success, or completeness. **State:** specified proposal. **Dependencies:** none within GRMI. **Validation:** H-001 / MVP-A; compare separate implementations against the shared kernel for semantic preservation and integration cost. Reject a shared interface that loses necessary distinctions. **Anchors:** GRMI-002, SPEC-001, EX-001. **Relay:** IBMT, CEVI.

### GRMI-SC-002 — Strict syllogistic inheritance

**Claim:** If A′ is a subset of A and every member of A satisfies B under the same interpretation, every member of A′ satisfies B.

**Invariant:** A′ ⊆ A and A ⊆ B imply A′ ⊆ B. A family-tree similarity edge, part-of relation, or contextual association is not sufficient.

**State:** deductively derived under explicit premises. **Dependencies:** SC-001 for representation only, not for logical validity. **Validation:** H-001; typed membership and exception fixtures. A counterexample with genuinely satisfied premises would invalidate the implementation or formalization. **Anchors:** GRMI-002, SPEC-001, EX-001. **Relay:** CEVI, IBMT.

### GRMI-SC-003 — Transfer SOS versus Rule SOS

**Claim:** Directly tested transfer outcomes and observational rule evidence require distinct evidence semantics even when they share storage and indexing interfaces.

**Boundary:** a transfer test can itself be confounded; observational evidence can be strong. The distinction is acquisition protocol and inference scope, not an absolute ranking of reliability.

**State:** architectural proposal. **Dependencies:** SC-001. **Validation:** H-002 / MVP-A; compare typed and undifferentiated evidence stores on provenance, scope errors and false promotion. **Anchors:** GRMI-003, SPEC-002, EX-002. **Relay:** IBMT, SIF.

## 5. Rule discovery and confidence claims

### GRMI-SC-004 — Directional flow-based discovery

**Claim:** Bidirectional maximum flow on a typed evidence graph may provide useful candidate discovery or localization signals beyond direct frequencies.

**Contract:** compute F+ and F− separately on the same versioned graph and capacity policy. D1 = (F+ − F−)/F+ when F+ > 0; D2 = (F+ − F−)/(F+ + F−) when the denominator is positive. Undefined cases remain explicit.

**State:** mathematical score defined; discovery benefit untested. **Dependencies:** SC-003, SC-005. **Validation:** H-003 / MVP-A; compare direct frequency, path count and graph-based alternatives at matched budgets. **Falsifier:** no incremental discovery value or unacceptable false discovery burden. **Anchors:** GRMI-005, SPEC-003, EX-003.

### GRMI-SC-005 — Directional evidence boundaries

**Claim:** Reverse flow is not logical negation, and directional asymmetry is not a calibrated conditional probability.

**Witness:** 100 eligible A cases with B and 900 without B yield a resolved frequency of 0.1. A graph with forward capacity 100 and reverse capacity zero can nevertheless yield D1 = 1. Shared evidence across paths can also inflate flow relative to independent observations.

**State:** constructed counterexample to an unrestricted probability interpretation. **Dependencies:** SC-003. **Validation:** H-003; zero denominator, overlapping paths, cycles, missing outcomes, and reverse-transition fixtures. **Anchors:** GRMI-005, SPEC-002/003, EX-003. **Relay:** SIF, CEVI.

### GRMI-SC-006 — Multi-perspective confidence scoring

**Claim:** A versioned Scoring Tree can expose residuals hidden by a single aggregate rule score and guide structural refinement.

**Contract:** separate directional evidence, direct outcomes, independence, coverage, scope, stability and validation. Preserve missing values and hard gates. Compare refinements on held-out cases and account for complexity and coverage loss.

**State:** illustrated architecture; comparative advantage untested. **Dependencies:** SC-003, SC-005. **Validation:** H-004 / MVP-A. **Falsifier:** refinements consistently overfit or fail to improve held-out decisions relative to simpler alternatives. **Anchors:** GRMI-006, SPEC-004, EX-004. **Relay:** SIF, WE-SIO, CEVI.

## 6. Growing intelligence and active maturation claims

### GRMI-SC-007 — Competitive provisional utilization

**Claim:** Under bounded risk and appropriate authorization, provisional utilization may outperform mature-only waiting in cumulative utility and learning value.

**Invariant:** epistemic confidence, transfer confidence, utilization readiness and maturity are separate. A score cannot override authorization, safety, or resource constraints. Waiting and exit remain legitimate choices.

**State:** empirical hypothesis illustrated by constructed scenarios. **Dependencies:** SC-006. **Validation:** H-005 / MVP-D; compare mature-only, governed early use and ungoverned use. Measure realized utility, losses, time and learning costs. **Falsifier:** no net advantage or violated risk bounds. **Anchors:** GRMI-004/012, SPEC-004/008, EX-006, EXT-007. **Relay:** SP-READTI.

### GRMI-SC-008 — Growing provisional transfer

**Claim:** A provisional method transfer can be represented as a source method plus a constrained target-specific delta, with residuals retained for learning.

**Contract:** source and target versions, scope mapping, proposed delta, validation status, cost and failure record. A successful source operation is not proof of target applicability.

**State:** architectural proposal. **Dependencies:** SC-001, SC-003, SC-007. **Validation:** H-006 / MVP-B; compare direct reuse, independent target search and residual-guided transfer. **Falsifier:** transfer costs or errors outweigh benefits in the declared target distribution. **Anchors:** GRMI-007, SPEC-005, EX-005. **Relay:** IBMT, MET.

### GRMI-SC-009 — Active rule maturation through controlled transfer

**Claim:** Residual-driven controlled imitation and transfer may convert selected observational uncertainties into more informative validation questions.

**Contract:** predeclare competing hypotheses, experiment scope, intervention, independent outcome checker, budget and stopping conditions. Record positive, negative and boundary outcomes.

**Boundary:** not every rule admits intervention; simulation evidence is scoped to the simulator. **State:** illustrated empirical hypothesis. **Dependencies:** SC-003, SC-006, SC-008. **Validation:** H-007 / MVP-B; compare passive observation, random probing and strong active-learning alternatives. **Falsifier:** no improvement in residual resolution or held-out rule quality per resource unit. **Anchors:** GRMI-008, SPEC-005, EX-005. **Relay:** IBMT, AQSI, DGML-IFL.

### GRMI-SC-010 — Growing method learning

**Claim:** Method proposals can be relayed before maturity if downstream responsibilities and validation obligations are explicit.

**Contract:** Method Repository, Problem Slicing, Method Proposal, Engineering Implementation, Validation and Archiving, and Falsification and Iteration exchange versioned objects. Proposal is not authorization or validation.

**State:** architectural hypothesis. **Dependencies:** SC-007, SC-008, SC-009. **Validation:** H-008 / MVP-D; measure time to validated method, rework, unresolved obligations and cost. **Anchors:** GRMI-009/011, SPEC-006/008, EX-006/008. **Relay:** DGML-IFL, MET, UIERU.

## 7. Evaluation and structural governance claims

### GRMI-SC-011 — LLM-assisted structural evaluation

**Claim:** On-demand LLM judgment may supplement digital scoring through semantic critique, missing-perspective discovery and evaluator proposals.

**Invariant:** LLM judgments are not independent empirical observations or calibrated probabilities by default. Disagreement is an evaluation residual, not an instruction to average incompatible scores.

**State:** architectural hypothesis. **Dependencies:** SC-006. **Validation:** H-009 / MVP-C; compare digital-only, fixed rubric LLM and hybrid evaluation on blinded cases. **Falsifier:** no quality gain after accounting for cost, bias and hallucinated conditions. **Anchors:** GRMI-010, SPEC-007, EXT-003. **Relay:** BLB-SHI, SIF.

### GRMI-SC-012 — LLM-assisted in-situ delta governance

**Claim:** Evaluating selected incoming deltas before structural admission may reduce cumulative graph error exposure and downstream repair cost.

**Contract:** preserve raw observations, separate interpretations from structural projections, apply deterministic gates, version commits and invalidate dependent results when required. Uncertain interpretations remain pending and addressable.

**State:** illustrated empirical hypothesis. **Dependencies:** SC-003, SC-011. **Validation:** H-010 / MVP-C; compare digital-only, post-hoc and in-situ review with matched model and resource budgets. **Falsifier:** excessive latency, false rejection of valid evidence, or no net quality/cost improvement. **Anchors:** GRMI-010, SPEC-007, EX-007, EXT-004. **Relay:** CDE, WE-SIO.

### GRMI-SC-013 — Active partner intelligence maturation

**Claim:** One intelligence unit may use its comparative advantage to create informative learning opportunities for another unit, beyond returning task results.

**Contract:** recipient residual, learning objective, authorized action, independent outcome, recipient-controlled evolution and explicit remaining residual. Cyclic learning is allowed; circular justification is not.

**State:** architectural hypothesis. **Dependencies:** SC-009, SC-010. **Validation:** H-011 / MVP-B; compare passive feedback, requested assistance and proactive residual-driven assistance. **Falsifier:** no recipient improvement after controlling for resources, or harmful interference. **Anchors:** EXT-001, SPEC-008, EX-008. **Relay:** UIERU, DGML-IFL, IBMT.

### GRMI-SC-014 — Boolean-compositional Two-Ways CCC

**Claim:** The opposing side of Two-Ways CCC can be represented by a typed Boolean expression over multiple CCC predicates; composition of both sides is a further hypothesis.

**Contract:** explicit predicate semantics, perspective alignment, dependency tracking and unknown handling. Opposition need not mean logical complement. Hard constraints cannot be bypassed by soft aggregation. Strong Kleene logic is a candidate MVP semantics, not a universal requirement.

**State:** specified extension. **Dependencies:** SC-006. **Validation:** H-012 / MVP-E; truth-table fixtures and comparison with single-opponent structures on held-out cases. **Anchors:** EXT-002, EX-004. **Relay:** SIF, WE-SIO, SELS-P, CDE.

### GRMI-SC-015 — Evaluation method learning

**Claim:** Evaluation operations, structures and selection policies can themselves become versioned method-learning objects.

**Contract:** evaluation scene, evaluator version, rubric, outcome, independent reference, coverage, cost and residual. Avoid evaluator self-certification and train/test leakage.

**State:** architectural hypothesis. **Dependencies:** SC-010, SC-011, SC-012. **Validation:** H-013 / MVP-E; compare fixed and learned evaluators using held-out outcomes, selective error and coverage. **Anchors:** EXT-003/005, SPEC-007. **Relay:** MET, DGML-IFL, BLB-SHI.

## 8. Multi-plane and discovery claims

### GRMI-SC-016 — Multi-plane evidence and validation

**Claim:** Separate organizational planes can support different evidence semantics and cross-plane learning while preserving canonical observation identity.

**Invariant:** indexing one observation in multiple planes does not create independent votes. Deduplication alone does not establish statistical independence. Cross-plane mappings retain scope and provenance.

**State:** specified architecture. **Dependencies:** SC-003, SC-009, SC-015. **Validation:** H-014 / MVP-E; compare single-store and multi-plane designs with equivalent evidence and budgets. **Anchors:** EXT-006, SPEC-002/008. **Relay:** MES-SI, Multi-Plane Organizational Intelligence.

### GRMI-SC-017 — Combinatorial candidate space growth

**Claim:** N distinct assets admit N(N−1) ordered pairs of distinct assets and N(N−1)(N−2) ordered triples when repetition is excluded.

**State:** mathematical derivation under counting assumptions. **Dependencies:** none. **Boundary:** these counts are not counts of valid, novel, useful or realizable intelligence compositions. **Validation:** arithmetic and enumeration fixtures; H-015 concerns the separate empirical discovery claim. **Anchors:** EXT-008.

### GRMI-SC-018 — Intelligence-assisted intelligence discovery

**Claim:** Addressable intelligence assets, residual-driven search and method-learning operators may improve discovery of useful compositions under finite budgets.

**Contract:** distinguish compositional possibility, discoverability and engineering realizability. Register unsuccessful proposals, costs and validation results. Do not equate combinatorial growth with an intelligence scaling law.

**State:** empirical hypothesis. **Dependencies:** SC-010, SC-013, SC-015, SC-016, SC-017. **Validation:** H-015 / MVP-F; compare random composition, semantic retrieval and residual-driven discovery on independently assessed tasks. **Falsifier:** no improvement in validated discoveries per resource unit, or growth dominated by duplicates and integration debt. **Anchors:** EXT-008, GRMI-011/012. **Relay:** ISGFTR, MES-SI, AQSI.

## 9. Dependency semantics

Dependencies above use the shorthand SC-nnn for GRMI-SC-nnn. They indicate conceptual or engineering prerequisites, not evidential proof. The initial dependency graph is acyclic. Runtime feedback between claims and intelligence units may be cyclic, but a claim must never obtain evidential support solely from a dependent claim that assumes it.

```mermaid
flowchart TD
  A[SC-001 Shared kernel] --> B[SC-003 Evidence semantics]
  B --> C[SC-005 Flow boundaries]
  C --> D[SC-004 Flow discovery]
  C --> E[SC-006 Confidence scoring]
  E --> F[SC-007 Provisional use]
  F --> G[SC-008 Transfer]
  G --> H[SC-009 Active maturation]
  H --> I[SC-010 Method learning]
  E --> J[SC-011 LLM evaluation]
  J --> K[SC-012 Delta governance]
  I --> L[SC-015 Evaluator learning]
  K --> L
  H --> M[SC-013 Partner maturation]
  L --> N[SC-016 Multi-plane evidence]
  M --> O[SC-018 Discovery]
  N --> O
  P[SC-017 Candidate counts] --> O
```

This diagram is a simplified view; the individual records define the full initial dependency set.

## 10. Claim evolution and admission protocol

1. Register a proposition with scope, assumptions and a stable identifier.
2. Link existing evidence without upgrading its type or counting it twice.
3. Identify the smallest unresolved structural residual.
4. Propose a CDE delta to the claim, specification or evaluation method.
5. Validate against predeclared baselines and independent outcomes.
6. Promote evidential status only within the tested scope; otherwise retain, refine, split, suspend or retire the claim.
7. Notify dependent records and preserve previous revisions for audit.

A changed claim must not silently inherit the validation status of its predecessor. A rollback restores a previous version, not a guarantee that the previous version is correct under current conditions.

## 11. Registry conformance fixtures

The following are proposed tests, not executed system tests.

| ID | Fixture | Expected behavior |
|---|---|---|
| SCR-01 | Duplicate claim identifier | Reject conflicting registration |
| SCR-02 | Missing scope | Reject promotion |
| SCR-03 | Constructed example only | Do not mark empirically supported |
| SCR-04 | Same evidence in two planes | Preserve one canonical identity |
| SCR-05 | LLM judgment without observation | Keep judgment separate |
| SCR-06 | Undefined directional score | Preserve undefined state |
| SCR-07 | New counterevidence | Reopen or revise affected claim |
| SCR-08 | Changed claim semantics | Require revision and reassessment |
| SCR-09 | Circular evidential justification | Reject support chain |
| SCR-10 | Retired claim | Retain addressable history |
| SCR-11 | Hard gate failure | Prevent utilization authorization |
| SCR-12 | Cross-repository relay | Preserve source revision and scope |

## 12. Research integration and release checklist

Companion documents: [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), [Testable Hypotheses](TESTABLE-HYPOTHESES.md), [Open Questions](OPEN-QUESTIONS.md), [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md), [Validation Roadmap](VALIDATION-ROADMAP.md), and [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md).

Before release, reconcile all claim and hypothesis identifiers with the actual repository files, verify anchors and dependency references, attach execution records where available, and explicitly mark missing evidence. The registry does not assert that companion files, external repositories or runtime implementations have been independently inspected. The initial identifiers and schema are proposed governance decisions.

Prioritize MVP-A (rule discovery), MVP-B (active maturation), and MVP-C (in-situ delta governance). Preserve other claims as addressable research assets without requiring immediate implementation.

## 13. Closing principle

> Make structural claims addressable. Preserve their semantics, dependencies, evidence, and residuals. Allow claims to evolve, but never allow their validation status to evolve faster than their evidence.

From accumulating intelligence structures to cultivating evidence-governed growing intelligence.
