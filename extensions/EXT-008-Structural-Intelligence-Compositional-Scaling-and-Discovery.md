# EXT-008 — Structural Intelligence Compositional Scaling and Discovery

**Subtitle:** From a Growing Repository of Intelligence Structures to Intelligence-Assisted Intelligence Discovery  
**Research program:** Growing Rule and Method Intelligence (GRMI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-11-28  
**License:** Apache-2.0  
**Status:** Research hypothesis and proposed engineering extension; not an empirically established scaling law.

## Abstract

As a Structural Intelligence (SI) ecosystem accumulates addressable intelligence structures, methods, evaluation capabilities, and relay interfaces, its existing assets may become instruments for discovering additional intelligence. Growth may therefore involve more than the addition of individual capabilities: it may involve the discovery of useful compositions, new organizational planes, transferable methods, and mechanisms that improve partner intelligence.

This extension proposes the **Structural Intelligence Compositional Scaling Hypothesis (SICSH)**. Under suitable semantic alignment, discovery mechanisms, resource allocation, and independent validation, an expanding repository of reusable intelligence may increase the rate or efficiency of discovering further useful intelligence. The hypothesis distinguishes compositional possibility, intelligent discoverability, and engineering realizability. Combinatorial candidate counts alone do not establish useful intelligence growth. A bottom-up research program is proposed to test whether structured discovery and relay outperform matched-budget alternatives.

## 1. Motivation: From Accumulation to Discovery

The SI research program has progressively explored individual intelligence structures, their integration through SIF, evolutionary relay, and method learning. GRMI adds the maturation of provisional rules, transfers, methods, and evaluators through confidence-governed utilization.

A retrospective interpretation of this progression suggests five overlapping stages:

| Stage | Primary research object | Emerging capability |
|---|---|---|
| Individual structures | Addressable intelligence mechanisms | Solve a particular class of problems |
| Structural integration | SIF and interoperable components | Compose complementary capabilities |
| Evolution and relay | CDE and UIERU | Preserve and improve reusable intelligence |
| Method learning | MET, IBMT, DGML-IFL | Discover, transfer, and validate methods |
| Intelligence-assisted discovery | Existing intelligence as research instruments | Discover and mature additional intelligence |

These are conceptual stages, not a universal developmental sequence. The final stage does not imply that autonomous intelligence discovery has already been implemented.

The central question is whether accumulated intelligence can improve the process by which further intelligence is discovered, rather than merely enlarging a catalog of available methods.

## 2. The Compositional Scaling Hypothesis

Let R_t be a versioned repository of intelligence assets at time t. An asset may be a rule, method, transfer operator, evaluator, search mechanism, or organizational structure.

Let D be a discovery policy, B a resource budget, and V an independently specified validation protocol. Define:

```text
Candidates = D(R_t, Problems, Residuals, B)
Accepted   = V(Candidates, HeldOutTasks, Constraints)
R_(t+1)   = GovernedEvolution(R_t, Accepted, ExplicitResiduals)
```

**SICSH:** For some task distributions and repository maturity ranges, increasing the availability of relevant, interoperable, validated assets can improve the yield or resource efficiency of independently validated new capabilities when discovery is guided by structural relationships and residuals.

This is a conditional, falsifiable hypothesis. It does not assert exponential growth, monotonic improvement, unlimited composability, or an inevitable transition to general intelligence.

A repository can become larger while becoming harder to search, less coherent, or more expensive to maintain. Negative returns are possible.

## 3. Three Distinct Growth Spaces

### 3.1 Compositional possibility

For N distinguishable assets, the number of ordered pairs of distinct assets is N(N-1). If all ordered triples without repetition are permitted, the corresponding count is N(N-1)(N-2).

These are counts of syntactic candidate arrangements under explicit assumptions. They are not counts of distinct algorithms, valid compositions, or useful discoveries. Repeated assets, commutative operators, typed interfaces, and equivalent expressions change the counting problem.

### 3.2 Intelligent discoverability

A discovery mechanism must locate candidates that address a meaningful residual. It may use typed retrieval, a Calling Graph, Mountain-Echo Search, perspective alignment, LLM-assisted proposal, or learned search policies.

The useful question is not how many combinations exist, but how efficiently informative candidates can be located under a finite budget.

### 3.3 Engineering realizability

A discovered composition must satisfy its interface, resource, evidence, and authorization constraints. It must then demonstrate value through independent validation.

A promising conceptual relationship is not necessarily an implementable method. An implemented method is not necessarily a validated improvement.

## 4. Structural Discovery Operators

The repository should support more than pairwise composition.

| Operator | Candidate transformation | Example |
|---|---|---|
| Extension | M -> M + Delta | Add a missing preflight check |
| Composition | (M1, M2) -> M3 | Couple discovery and controlled validation |
| Transfer | (M, source, target) -> M' | Adapt a method to a new task |
| Critique | (Evaluator, M) -> Residual | Detect missing scope or evidence |
| Reorganization | (Objects, Plane) -> NewPlane | Create an alternative evidence index |
| Maturation | (Partner, Residual) -> Experiment | Design a learning opportunity |
| Governance | (Policy, Delta) -> Decision | Admit, defer, revise, or reject a change |

Each operator requires a typed contract. For example, a critique is not automatically a correction, and a transfer proposal is not automatically a valid target method.

## 5. GRMI as an Illustrative Discovery Trace

The conceptual development of GRMI provides a retrospective example of intelligence spillover:

1. IBMT's digital State–Operation–State representation suggested a shared kernel for transfer and syllogistic inference.
2. Comparing Transfer SOS with Rule SOS exposed the difficulty of interpreting observational evidence.
3. Controlled imitation and transfer suggested an active route toward rule maturation (ARM-CIT).
4. That relationship generalized into Active Partner Intelligence Maturation (APIM).
5. Boolean expressions used in rule refinement suggested compositional opposing CCC structures (BC-CCC).
6. LLM-assisted scoring suggested structural critique, in-situ delta governance, and evaluation method learning.
7. Separating observational and validation evidence suggested a multi-plane organizational architecture.

The trace illustrates how a research residual in one structure can become a discovery opportunity in another. It is a record of conceptual human–AI research development, not a controlled experiment demonstrating SICSH or autonomous discovery.

## 6. A Residual-First Discovery Architecture

```mermaid
flowchart TD
    R[Versioned Intelligence Repository] --> S[On-Demand Discovery Servo]
    Q[Problems and Explicit Residuals] --> S
    S --> P[Typed Composition Proposals]
    P --> E[SI and LLM Co-Evaluation]
    E --> G[Confidence Contract and Hard Gates]
    G --> T[Controlled Probing and Implementation]
    T --> V[Independent Validation]
    V --> C[CDE-Governed Evolution]
    C --> R
    V --> Q
    E --> Q
    C --> A[Relay and Deferred Research Assets]
```

The architecture does not require every discovery to traverse every component synchronously. An asynchronous exploration thread may investigate a promising residual while the primary task continues. However, experimental authorization and promotion gates cannot be bypassed.

LLM proposals are useful for open semantic search. SI mechanisms can enforce typed constraints, preserve provenance, and evaluate deterministic properties. Neither is a substitute for independent outcome evidence.

## 7. Addressable Intelligence Assets and Compatibility

A minimal asset record should include:

```yaml
asset_id: evaluation-method-ride-time
version: 0.2.0
kind: evaluation_method
input_types: [route_plan, delay_estimate]
output_types: [assessment, residual]
scope_ref: synthetic-routing-v1
maturity: provisional
validated_evidence_refs: []
residual_refs: [R-DELAY-UNCERTAINTY]
resource_profile_ref: cost-profile-001
provenance_refs: [design-trace-001]
```

Compatibility requires more than matching input and output names. Units, definitions, perspective, temporal validity, authorization, and evidence semantics must also align. An adapter may resolve some mismatches, but the adapter itself is a candidate method requiring validation.

Unknown compatibility must remain explicit. A typed rejection is a useful discovery result when it localizes an interface residual.

## 8. Multi-Plane Discovery and Mountain-Echo Search

A repository may expose multiple organizational planes over the same canonical assets:

- Native identity and version plane.
- Method input/output compatibility plane.
- Residual and failure-pattern plane.
- Evidence and validation plane.
- Cost, risk, and utilization plane.

A query can call toward one or more planes, collect candidate echoes, and reconcile them at the response aggregation boundary. Different planes may implement different indexing algorithms. The value of an asset in one perspective need not equal its value in another.

Canonical identity prevents multiple echoes from being mistaken for independent evidence. Cross-plane agreement is a discovery signal, not proof of correctness.

The proposed architecture connects this extension to Mountain-Echo Search and Multi-Plane Organizational Intelligence without requiring their complete runtime implementations for the first MVP.

## 9. Discovery Priority under Resource Constraints

A candidate discovery action a may be ranked by an illustrative objective:

\[
J(a)=w_u U(a)+w_i I(a)+w_r L(a)+w_s S(a)-w_c C(a)-w_d D(a)-w_h H(a).
\]

Here U is estimated downstream utility, I information value, L residual-localization value, S potential reuse value, C execution cost, D delay cost, and H maintenance burden. All quantities require declared scales and estimation methods. Unknown values are not silently set to zero.

This objective is a prioritization heuristic, not a probability of success. Hard constraints on authorization, risk, and resources are applied separately. The decision alternatives include probing, implementation, deferral, relay, and retirement.

The priority policy can itself be learned through Evaluation Method SOS, provided its evaluation data remain independent of the proposals used to train or tune it.

## 10. Bottom-Up Laboratory: Candidate Space versus Discovery Yield

Consider a synthetic repository of N assets. Exactly N/2 ordered pairs are designated useful by a hidden fixture oracle for even N. A typed retrieval policy proposes those pairs first; an exhaustive candidate generator enumerates all distinct ordered pairs.

| Assets | Ordered pairs | Fixture-defined useful pairs | Expected useful pairs in 4 uniform draws without replacement | Guided yield in 4 draws |
|---:|---:|---:|---:|---:|
| 4 | 12 | 2 | 0.667 | 2 |
| 8 | 56 | 4 | 0.286 | 4 |
| 16 | 240 | 8 | 0.133 | 4 |
| 32 | 992 | 16 | 0.065 | 4 |

The expected random yield is B*K/P, where B is the draw budget, K the number of useful pairs, and P the candidate population.

This fixture deliberately assumes perfect retrieval of useful pairs. It demonstrates how candidate-space growth can dilute unguided search and how a fixed budget can saturate guided yield. It does not demonstrate that real typed retrieval can achieve perfect precision, or that adding assets increases real discovery performance.

A real experiment must hide outcome labels from discovery, introduce false matches and incompatible assets, and charge retrieval, evaluation, and implementation costs to the same budget.

## 11. Reference Calculation

The following standard-library Python example reproduces the combinatorial counts and expected yields. The guided yield is an idealized upper bound under the fixture assumptions.

```python
from fractions import Fraction
from itertools import permutations


def fixture(n, budget=4):
    assert n >= 4 and n % 2 == 0
    pairs = list(permutations(range(n), 2))
    useful = {(i, i + 1) for i in range(0, n, 2)}
    assert useful.issubset(set(pairs))
    population = len(pairs)
    draws = min(budget, population)
    random_expected = Fraction(draws * len(useful), population)
    ideal_guided = min(draws, len(useful))
    return population, len(useful), random_expected, ideal_guided


assert fixture(4) == (12, 2, Fraction(2, 3), 2)
assert fixture(8) == (56, 4, Fraction(2, 7), 4)
assert fixture(16) == (240, 8, Fraction(2, 15), 4)
assert fixture(32) == (992, 16, Fraction(2, 31), 4)
for n in (4, 8, 16, 32):
    print(n, fixture(n))
```

This calculation is not a discovery engine. Its purpose is to separate combinatorial possibility from budget-constrained discovery.

## 12. Measuring Scaling without Counting Mere Outputs

A validation study should report a vector of outcomes rather than a single inflated discovery count:

| Metric | Definition |
|---|---|
| Validated discovery yield | Distinct accepted capabilities per fixed resource budget |
| Candidate precision | Accepted candidates divided by evaluated candidates |
| Transfer breadth | Held-out task families with demonstrated benefit |
| Residual resolution | Previously registered residuals independently resolved |
| Discovery latency | Time to first independently accepted capability |
| Maintenance burden | Cost of preserving interfaces, versions, and evidence |
| False promotion | Candidates accepted despite failing independent requirements |
| Net utility | Realized benefit less discovery, validation, and maintenance costs |

Equivalent implementations and duplicated evidence must not inflate discovery yield. Novelty criteria should be declared before evaluation and should distinguish local repository novelty from novelty in the wider literature.

Repository size, validated capability count, and downstream utility are different independent variables or outcomes. Report them separately.

## 13. Discovery Baselines and Ablations

Compare policies on identical task sets and resource accounting:

| Policy | Description |
|---|---|
| B0 | Single-method retrieval without composition |
| B1 | Uniform random composition |
| B2 | Typed compatibility retrieval |
| B3 | LLM-only proposal with independent validation |
| B4 | Residual-first multi-plane SI–LLM discovery |

Ablate residual indexing, typed contracts, LLM critique, active probing, and evaluation-method learning one at a time. Measure their incremental contributions and interactions.

Use nested repository sizes, multiple task families, repeated seeds, and matched total budgets. Add irrelevant assets and incompatible assets to distinguish beneficial accumulation from simple catalog expansion. Separate development tasks from held-out tasks. Record uncertainty and negative results.

## 14. Testable Hypotheses and Falsifiers

- **H1 — Relevant asset growth:** Under a fixed budget, adding relevant interoperable assets improves validated discovery yield over a declared size range. Falsifier: no improvement or a reproducible decline under the stated conditions.
- **H2 — Residual-guided discovery:** Residual-first retrieval improves yield or latency relative to random and typed-only search. Falsifier: no advantage after retrieval costs are included.
- **H3 — Cross-plane organization:** Multiple evidence and compatibility planes improve localization without inflating evidence counts. Falsifier: additional planes increase cost without measurable benefit or introduce duplicate support.
- **H4 — Partner maturation:** Active learning opportunities improve held-out partner capability relative to passive feedback at matched budgets. Falsifier: gains disappear on independent evaluation.
- **H5 — Evaluation method learning:** Learned evaluators improve future discovery decisions without increasing false promotion. Falsifier: apparent gains result from changing the acceptance rubric or leaking validation labels.

No universal functional form is assumed. Linear, sublinear, saturating, nonmonotonic, and locally superlinear trends are all possible outcomes.

## 15. Proposed Conformance Fixtures

| ID | Required behavior |
|---|---|
| CT-01 | Reject incompatible typed interfaces |
| CT-02 | Preserve canonical identity across planes |
| CT-03 | Do not count equivalent compositions as distinct discoveries |
| CT-04 | Distinguish proposal from validated capability |
| CT-05 | Preserve unresolved compatibility explicitly |
| CT-06 | Enforce total discovery budget |
| CT-07 | Reject unauthorized experiments |
| CT-08 | Preserve provenance and version dependencies |
| CT-09 | Invalidate dependent results after incompatible changes |
| CT-10 | Prevent held-out label leakage |
| CT-11 | Preserve negative discovery results |
| CT-12 | Permit deferral with an addressable residual |
| CT-13 | Report maintenance costs and false promotion |
| CT-14 | Roll back a failed structural evolution |

These fixtures are proposed system-level requirements, not completed runtime tests.

## 16. Research Governance: Preserve More, Implement Selectively

A small research team cannot pursue every discovered relationship. Discovery can outpace engineering capacity. The appropriate response is not to discard every unimplemented insight or to implement every promising idea immediately.

Use three levels of preservation: an addressable residual record for an early idea; an Extension or Relay Piece for a coherent research hypothesis; and an implementation project for a prioritized, testable MVP.

Each deferred record should identify the originating problem, candidate relationship, relevant assets, unresolved assumptions, expected value, and next inexpensive validation step. This allows Collective Learning participants to resume the work without reconstructing its entire history.

CDE governance must also support pruning obsolete assets and retiring unsuccessful compositions. Growth includes selective forgetting at the active-index level, while preserving appropriate historical provenance.

## 17. MVP Roadmap and Open Residuals

**Phase A:** Build a small typed repository and deterministic composition fixtures. Establish identity, versioning, and independent validation.

**Phase B:** Compare random, typed, and residual-guided retrieval under fixed budgets. Measure discovery yield and saturation.

**Phase C:** Add LLM semantic proposals, multi-plane retrieval, and controlled transfer experiments. Evaluate the incremental benefit of each mechanism.

**Phase D:** Learn discovery and evaluation policies from prior outcomes; test transfer to unseen task families and monitor maintenance costs.

Open residuals include the appropriate unit of capability, semantic equivalence of methods, optimal granularity, search-space explosion, evaluator drift, correlated errors, long-horizon learning value, and whether discovery efficiency persists outside curated domains.

Related research areas include program synthesis, automated scientific discovery, compositional generalization, evolutionary computation, active learning, meta-learning, and modular software reuse. A systematic literature comparison is required before making claims of novelty or priority.

## 18. Cross-Repository Relay and Conclusion

| Destination | Proposed relay |
|---|---|
| ISGFTR | Intelligence spillover, fluidity, and compositional discovery |
| SIF | Interoperable intelligence assets and structural composition |
| DGML-IFL / MET | Learning discovery methods and their evaluators |
| MES-SI / Multi-Plane | Residual-directed cross-plane retrieval |
| AQSI | Autonomous discovery questions and experiment selection |
| UIERU | Relay of provisional intelligence and learning opportunities |
| CDE | Versioned composition, pruning, and reversible evolution |
| GRMI | Confidence-governed maturation of discovered capabilities |

Internal reading connections: GRMI-011 and GRMI-012; EXT-001 (APIM), EXT-002 (BC-CCC), EXT-005 (Evaluation Method Learning), EXT-006 (Multi-Plane Evidence), and EXT-007 (Competitive Early Utilization). These are intended repository relationships, not assertions of completed cross-repository integration.

The long-term research opportunity is to make accumulated intelligence an increasingly effective instrument for discovering, testing, and maturing further intelligence. Whether this produces measurable compositional scaling is an empirical question.

> Do not confuse the number of possible compositions with the growth of intelligence. Make intelligence addressable, discover useful relationships, preserve the residuals, validate independently, and allocate resources to the discoveries that deserve maturation.

**From accumulating intelligence structures to using intelligence structures to discover further intelligence.**
