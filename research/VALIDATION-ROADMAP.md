# GRMI — Validation Roadmap

**Growing Rule and Method Intelligence (GRMI)**  
*Digital Inference, Provisional Transfer, and Confidence-Governed Evolution*

- Version: v0.1.0
- Authors: Sizhe Tan & GPT-Obot
- License: Apache-2.0
- Status: Proposed research and engineering protocol; experiments pending
- Location: `research/VALIDATION-ROADMAP.md`

## 1. Purpose and validation philosophy

GRMI investigates whether intelligence can become useful before it becomes mature, and whether appropriately governed utilization can itself contribute to maturation. This roadmap turns that proposition into bounded engineering experiments rather than treating it as an established result.

The roadmap follows Spec-First, Conformance Before Runtime, Bottom-Up implementation, Explicit Residual, and Collective Learning. A successful demonstration is not sufficient evidence of general effectiveness. Each experiment must identify its scope, comparison policy, resource budget, independent outcome checker, and conditions under which the proposed advantage disappears.

The first implementation should be a small deterministic environment, not a general-purpose intelligence platform. The school-bus route consolidation examples provide a common synthetic environment; they do not authorize real dispatch or establish transportation safety standards.

## 2. Research document interfaces

| Document | Role in validation |
|---|---|
| [CLAIMS-AND-EVIDENCE](CLAIMS-AND-EVIDENCE.md) | Evidence ledger and claim boundaries |
| [TESTABLE-HYPOTHESES](TESTABLE-HYPOTHESES.md) | Hypotheses and falsification criteria |
| [OPEN-QUESTIONS](OPEN-QUESTIONS.md) | Unresolved theoretical and engineering questions |
| [BASELINES-AND-RELATED-WORK](BASELINES-AND-RELATED-WORK.md) | Candidate comparisons and scholarly context |
| [STRUCTURAL-CLAIMS-REGISTRY](STRUCTURAL-CLAIMS-REGISTRY.md) | Stable structural claim identities and dependencies |
| [OPEN-RESIDUALS-AND-RELAY](OPEN-RESIDUALS-AND-RELAY.md) | Outstanding work and cross-project relay (planned companion) |

Use CL-001–CL-018, GRMI-SC-001–GRMI-SC-018, H-001–H-015 and OQ-001–OQ-024 as the established identifier families. The mappings below are proposed work-package coverage, not automatic evidence of claim satisfaction. Reconcile exact cross-document identifiers before release. Baseline names are used rather than assigning new B01–B53 numbers that might conflict with the existing baseline catalog.

## 3. Validation levels and admission gates

| Level | Required artifact | Permitted conclusion |
|---|---|---|
| V0: specification | Typed interfaces, assumptions, invariants | A design is explicitly described |
| V1: conformance | Executed fixtures, expected and actual results | Tested implementation satisfies specified cases |
| V2: constructed mechanism | Reproducible synthetic experiment | Mechanism operates under constructed conditions |
| V3: comparative validation | Held-out cases, strong baselines, matched budgets | Comparative support within tested scope |
| V4: external validation | Independent reproduction or authorized field study | Evidence of portability within reported boundaries |

These are roadmap gates, not a universal ranking of evidence. A mathematical counterexample may refute a universal statement without passing V3 or V4. No hypothesis is promoted solely because its implementation passes unit tests.

Hard gates include authorization, evidence integrity, resource limits, explicit unknown handling, reproducible versioning and independently defined acceptance criteria. A high confidence or utility score cannot override a hard gate.

## 4. Work-package dependency architecture

```mermaid
flowchart TD
    P[Phase 0: contracts and fixtures] --> A[MVP-A: digital kernel and rule discovery]
    A --> B[MVP-B: active rule maturation]
    P --> C[MVP-C: in-situ delta governance]
    B --> I[Phase 2: integrated growing intelligence loop]
    C --> I
    I --> D[MVP-D: competitive utilization]
    I --> E[MVP-E: evaluator and multi-plane learning]
    D --> F[MVP-F: compositional discovery]
    E --> F
    F --> R[Independent reproduction and Relay]
```

A, B and C are the first resource allocation group. C can proceed independently against a frozen event-stream fixture while B uses A's rule-candidate interface. Integration is contingent on passing local gates, not on a fixed calendar date.

## 5. Phase 0 — minimum conformance foundation

Freeze a versioned synthetic event ledger, state definitions, edge semantics, exposure accounting, and outcome checker. Implement only the minimum interfaces needed to replay observations, discover a rule, propose an experiment, evaluate an outcome and commit or reject a structural delta.

Required fixtures:

- Strict subsumption and instance inheritance with explicit applicability conditions; similarity alone must not trigger deduction.
- Duplicate event replay, conflicting payload, missing context and correction records.
- Distinct forward and reverse observations; reverse residual-network arcs must not become evidence.
- Unknown outcomes and unresolved predicates remain explicit.
- Shared evidence across multiple paths and organizational planes retains canonical identity.
- Versioned CDE commit, stale-base rejection, rollback and dependent-score invalidation.
- LLM judgment cannot overwrite an observation or count as an independent experimental outcome.

Exit gate: all declared mandatory fixtures pass with archived logs. If a fixture fails, localize the contract or implementation residual before expanding the runtime.

## 6. MVP-A — digital inference and directional rule discovery

**Coverage:** H-001–H-004; GRMI-SC-001–006; SPEC-001–004; EX-001–004.

Implement a shared State–Operation–State interface with distinct deductive and empirical execution modes. Construct typed Rule SOS graphs and an exposure ledger. For a fixed perspective and snapshot, compute forward and reverse maximum flows F+ and F− independently.

The proposed directional measures are D1 = (F+ − F−)/F+ when F+ > 0, and D2 = (F+ − F−)/(F+ + F−) when the denominator is positive. Undefined values remain undefined. Neither score is a probability of rule truth. Reverse flow is not equivalent to a negative outcome of the forward rule.

Compare direct conditional frequency, smoothed frequency, path count, association-rule measures, and max-flow discovery with and without perspective and provenance constraints. Use the same candidate universe and search budget. Include graphs with shared episodes, cycles, sparse support, hidden conditions and incompatible paths.

Measure precision and recall at k for candidate discovery, ranking quality, false promotion rate, coverage, runtime and evidence traceability. Use known synthetic rules and independently generated holdout graphs. A max-flow plugin earns adoption only if it adds useful discovery value beyond simpler alternatives under comparable cost.

Mandatory counterexample: 100 positive outcomes among 1,000 eligible exposures and no reverse transitions can produce D1 = 1 while the resolved conditional frequency is 0.1. A system that interprets D1 as certainty fails conformance.

Exit gate: semantic fixtures pass; comparative results are reproducible; any incremental discovery advantage or lack thereof is reported. A negative result can justify retaining max flow only as an optional localization plugin.

## 7. MVP-B — active rule and partner maturation

**Coverage:** H-006, H-007, H-011; GRMI-SC-008, 009, 013; SPEC-005; EX-005; EXT-001.

Implement ARM-CIT (Active Rule Maturation through Controlled Imitation and Transfer). Start with a provisional rule, competing explanations, and an addressable residual. Use Transfer SOS to retrieve relevant source methods and design positive, negative and boundary probes. The independent checker returns outcomes to Validation SOS, which may support, refine, split or reject the rule.

A synthetic route-consolidation environment can vary capacity, nominal ride time and turnaround delay while holding other factors fixed. A 45-minute limit is an experimental fixture only. Avoid using post-outcome measurements as pre-execution predictors.

Compare passive observation, random probing, uncertainty-based active learning, information-gain experimental design, and residual-driven controlled transfer. Match active trial budgets and report passive observation time separately. Evaluate on held-out conditions that were not used to select the experiments.

Metrics: trials to resolve a specified residual, boundary identification error, false promotion, held-out rule quality, scope coverage, cost and risk exposure. Include cases where no admissible experiment exists, the source method fails to transfer, and a plausible hypothesis is falsified.

APIM is evaluated by the recipient's independently assessed improvement, not by the number of messages or proposed experiments. Compare requested assistance, random proactive assistance and residual-targeted proactive assistance.

Exit gate: an end-to-end discovery–probe–validation–revision cycle is reproducible, negative results remain addressable, and the comparative benefit is measured rather than assumed.

## 8. MVP-C — LLM-assisted in-situ delta governance

**Coverage:** H-009, H-010; GRMI-SC-011, 012; SPEC-007; EX-007; EXT-003–004.

Separate the raw observation ledger, interpretation layer and evolving graph projection. Deterministic checks handle identity, schema, idempotency and hard constraints. An on-demand LLM proposes semantic interpretations, hidden perspectives and structural corrections. CDE admission gates govern commit, refinement, pending status or rejection of an interpretation.

First test with a deterministic mock semantic evaluator. Then run a real-model experiment using recorded model identifiers, prompts, rubric versions, sampling settings, input/output records and call costs. Do not treat mock accuracy as evidence of LLM performance.

Compare digital-only, post-hoc LLM review, in-situ LLM review and asynchronous hybrid review. Match semantic review budgets where possible; report actual token, latency and compute costs. Include ambiguous events, misleading text, duplicate observations, genuine counterevidence and distribution shift.

Use independently annotated semantic labels. Measure graph errors, false rejection of valid observations, unresolved backlog, correction effort, latency and cumulative error exposure E = sum over steps of the number of active structural errors. Also measure whether downstream rule candidates change because of those errors.

Exit gate: no unauthorized observation loss; mandatory governance fixtures pass; independent labels support the reported error measurements. In-situ review must demonstrate a favorable quality–cost tradeoff before wider deployment. A cheaper post-hoc or deterministic plugin may remain preferable.

## 9. Phase 2 — integrated minimum growing intelligence loop

**Coverage:** H-008; GRMI-SC-010; SPEC-006, SPEC-008; EX-008.

Connect the six DGML-IFL Brain Units: Method Repository, Problem Slicing, Method Proposal, Engineering Implementation, Validation and Archiving, and Falsification and Iteration. Preserve role separation even if a single process implements several roles.

The minimum loop is: retrieve a method, propose a bounded delta, issue a provisional confidence contract, authorize a sandbox trial, execute, independently validate, localize residuals, and archive a new version or failure record. Proposal is not authorization; authorization is not validation; validation in one scope is not general maturity.

Compare a static method repository, a feedback-only loop, and the integrated residual-driven loop under identical tasks and budgets. Measure held-out success, method reuse, failure localization, cost per accepted improvement and invalid proposal rate. Prevent outcome leakage between proposal and validation.

Exit gate: one complete replayable loop with explicit rollback and failed-proposal preservation. Do not require distributed agents or autonomous open-world execution for the first MVP.

## 10. MVP-D — competitive provisional utilization

**Coverage:** H-005; GRMI-SC-007; EX-006; EXT-007.

Compare mature-only use, ungoverned early use (simulation only), risk-governed pilot use, and a risk-aware sequential decision baseline. Include UTILIZE, PILOT, PROBE, WAIT and EXIT. Use identical opportunity streams, loss constraints and information available at decision time.

Report realized operational utility separately from estimated future learning value. Where calibrated probabilities exist, a candidate pilot utility is p*g − (1−p)*l − c + v. Otherwise use explicit uncertainty bounds or scenario analysis, not an uncalibrated Scoring Tree score as p.

Measure cumulative utility, worst-case and realized loss, opportunity cost, time to maturity, abstention, and budget violations. Sweep opportunity duration, reversibility, failure severity and calibration error. Include environments where waiting dominates early action.

Exit gate: zero hard-gate violations in mandatory fixtures; comparative results identify the conditions favoring early use and the conditions favoring waiting or exit.

## 11. MVP-E — evaluation method and multi-plane learning

**Coverage:** H-012–H-014; GRMI-SC-014–016; EXT-002, EXT-005–006.

Implement a typed CCC expression evaluator with explicit unknown semantics, then evaluate whether compositional opposition improves coverage and error detection relative to a single CCC and a fixed constraint baseline. Preserve hard vetoes separately from soft opposition. Do not equate logical negation with missing evidence.

Create an Evaluation Method SOS recording scene, evaluator version, assessment outcome, independent reference, scope, cost and residual. Compare fixed rubrics, LLM-only evaluation, learned digital evaluators and on-demand hybrid evaluation. Use a held-out evaluator benchmark and prevent self-approval.

Add separate observational, transfer, validation and evaluation projections over canonical evidence identities. Compare single-plane organization with multi-plane organization, with and without provenance-aware deduplication. Count independent evidence groups separately from record identities.

Metrics: evaluator error, abstention coverage, calibration where applicable, retrieval cost, duplicate vote rate, residual localization and maintenance overhead. Include conflicts between planes and evaluator drift.

Exit gate: semantic and deduplication fixtures pass, evaluator improvement is independently measured, and organizational overhead is included in the comparison.

## 12. MVP-F — compositional scaling and discovery

**Coverage:** H-015; GRMI-SC-017–018; EXT-008.

Treat N(N−1) ordered pairs and N(N−1)(N−2) ordered triples as candidate counts under distinct-asset assumptions, not measures of intelligence. Test whether residual-driven discovery can locate useful compatible compositions more efficiently as the asset repository grows.

Compare random search, lexical or semantic retrieval, typed compatibility filtering, and residual-driven multi-plane discovery. Match search and validation budgets. Use repositories with varying sizes, redundancy, compatibility density and deliberately misleading similarities.

Measure independently accepted novel compositions per resource unit, duplicate proposal rate, validation cost, search latency and held-out usefulness. Distinguish candidate possibility, discoverability and engineering realizability. Report saturation and negative scaling as valid outcomes.

Exit gate: a reproducible benchmark and uncertainty estimates across repository sizes. No universal scaling law may be claimed from combinatorial arithmetic or an idealized retrieval oracle.

## 13. Common experimental protocol

1. Freeze the hypothesis, scope, baseline implementations, resource budget and primary metric before examining held-out outcomes.
2. Register dataset and fixture versions, generation seeds, code revision and evaluator identity.
3. Separate development, calibration and held-out cases; group related episodes to avoid leakage.
4. Run matched comparisons and ablations. Record all failures, abstentions, timeouts and rejected proposals.
5. For stochastic experiments, use paired seeds or matched task instances, report variability and confidence intervals, and select sample sizes based on pilot variance and the minimum meaningful effect.
6. Archive raw results and independent assessments before interpreting results or evolving the method.
7. Update claims only within tested scope; register residuals and follow-up experiments.

Ablations should remove max-flow features, residual-driven selection, LLM semantic review, provenance constraints, evaluator learning or multi-plane indexing one at a time where relevant. Compare both quality and resource consumption.

## 14. Experiment execution record

```yaml
experiment_id: GRMI-MVP-B-001
protocol_version: 0.1.0
status: PLANNED
hypothesis_refs: [H-007, H-011]
claim_refs: [GRMI-SC-009, GRMI-SC-013]
fixture_version: pending
code_revision: pending
scope: synthetic_route_consolidation
policies: [random_probe, information_gain, residual_driven_transfer]
primary_metric: trials_to_resolve_registered_residual
secondary_metrics: [heldout_boundary_error, cost, false_promotion]
resource_budget:
  max_trials_per_policy: 8 # illustrative initial cap, not a power calculation
  external_execution: forbidden
independent_checker: pending
acceptance_threshold: pending_preregistration
actual_results: null
execution_log_ref: null
residual_refs: []
```

The record is a proposed schema instance, not an executed experiment. A missing threshold, checker or fixture version blocks comparative execution until resolved.

## 15. Resource allocation and stop rules

| Phase | Deliverable | Suggested allocation of initial engineering effort |
|---|---|---:|
| 0 | Contracts, fixtures and replay | 20% |
| 1A | Digital kernel and rule discovery | 25% |
| 1B | Active rule maturation | 30% |
| 1C | In-situ delta governance | 25% |

These percentages are planning suggestions, not measured costs or commitments. Reallocate after local gates and pilot measurements. Later phases receive a new budget only after the first group is reviewed.

Stop or narrow a work package when mandatory invariants fail, the risk budget is exhausted, independent outcomes cannot be obtained, or a simpler baseline dominates without a compensating advantage. Preserve negative findings and unresolved residuals. Avoid expanding architecture merely to rescue a failed hypothesis.

## 16. Proposed implementation artifacts

Keep the initial implementation lightweight and separate from research prose:

```text
implementation/
  README.md
  fixtures/          # versioned synthetic cases
  kernel/            # typed inference and transfer interfaces
  rule_sos/          # evidence graph and exposure ledger
  experiments/       # A, B and C runners
  validation/        # independent checkers and conformance tests
  results/           # manifests, raw outputs and summaries
```

This is a proposed future directory layout, not a claim that the files exist. Prefer a standard-library prototype where practical; add graph, statistical or LLM dependencies only when a validated need appears.

## 17. Claim maturation and Relay

Record each result against its claim and hypothesis identifiers. Keep evidence identity, scope, limitations and execution provenance. Use NOT_TESTED, INCONCLUSIVE, SUPPORTED_IN_SCOPE, CONTRADICTED_IN_SCOPE or SUPERSEDED for hypothesis status. Keep claim lifecycle separate from evidence status.

CDE governs version changes and dependency invalidation. Independent validation governs promotion. Cyclic learning is permitted; circular justification is not.

Relay successful and failed mechanisms to IBMT, DGML-IFL, SIF, CDE, SP-READTI, MES-SI/Multi-Plane Organizational Intelligence and ISGFTR as appropriate. A relay package should include the smallest reproducible example, contract, baseline result, failure boundary and next informative action. Cross-project integration is optional until interfaces are checked.

## 18. Release boundary and next action

The v0.1.0 research release may publish this roadmap before the runtime exists, provided planned experiments are clearly labeled and no unexecuted test is presented as a result. Before release, reconcile all claim, hypothesis, specification and baseline references with the repository, and distinguish actual archived execution logs from illustrative examples.

The immediate next engineering action is to freeze Phase 0 fixtures and implement MVP-A's typed graph and exposure ledger. In parallel, design the smallest ARM-CIT experiment and a frozen event stream for MVP-C. Expand only when the local evidence warrants expansion.

> Do not build the entire intelligence ecosystem before validating its smallest useful loops. Preserve the evidence, localize the residual, compare against strong alternatives, and let independent validation govern the next structural delta.

**From using mature intelligence to cultivating growing intelligence — one independently validated loop at a time.**
