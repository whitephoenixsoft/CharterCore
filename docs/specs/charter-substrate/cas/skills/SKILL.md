# Charter CAS Mathematical and Physics Foundations — Knowledge Skill

Version: 0.4.0
Status: Research baseline / knowledge skill; not a CAS specification
Scope: Mathematical research, measurement configuration, simulation and evaluation, reference models, semantic interpretation, validation, traceability, and learning for Charter CAS
Supersedes: 0.3.0

## Purpose

Use this skill to study, compare, derive, simulate, critique, or document mathematics and physics-inspired models that might help explain CAS-observable phenomena. Its purpose is **research integrity**, not automatic acceptance of formulas, causal stories, or CAS requirements.

A correct calculation, a coherent model, an empirically adequate model, a supported causal claim, and an authorized adoption decision are different achievements. Never substitute one for another. Charter is a mirror for exegesis and review, not an oracle or enforcement mechanism; measurements must preserve human agency, context, and the ability to disagree.

## Governing architectural boundaries

- CAS is observational, derived, deterministic given its inputs, scope-aware, rebuildable, and non-authoritative.
- Charter owns legitimacy and accepted decisions; CSG owns graph structure; CIS owns identity and scope; CCare owns observational input. CAS consumes upstream truth and derives condition, scoped influence, structural findings, dynamics, and semantic projections. Follow the current module-boundaries specification for exact interfaces.
- Structural exposure is not observed misconduct. Behavioral prediction is not observed behavior. A semantic projection is not the primitive propagated through the graph.
- CAS cannot create authority, obligations, legitimacy, or enforcement actions; research cannot silently add these capabilities.
- Preserve observation, uncertainty, confidence, evidence provenance, and incomparable dimensions. Do not equate numerical scores with legitimacy or correctness.
- Current CAS specifications outrank historical VDS/VLS proposals; historical documents are research evidence, not current implementation contracts.
- No experimental formula, threshold, state transition, metric, reference model, or configuration becomes a CAS requirement without a separate explicit specification decision.
- The established lifecycle separates CDS investigation, Review preparation, Legitimacy Engine acceptance, CCS artifact formation, CAS computation, and CRS exchange. Neither mathematical validation, preservation, nor federation creates legitimacy.
- Relationship Graph research is a separate generic structural-library workstream. CAS owns its domain-specific measurements and inferences; generic structural capabilities must be justified by demonstrated consumer needs. Do not embed CAS measurement policy into the data structure or promote a hypothesized edge into CSG truth.

## Source precedence and execution audit

Before substantive CAS-specific analysis, consult the relevant sources in this order:

1. Current CAS foundation and module boundaries.
2. Relevant current structural detection, semantic state/vocabulary, temporal behavior, flow observation, artifact lifecycle, and canonical naming specifications.
3. `docs/specs/charter-substrate/cas/Notes/cas-study-notes.md` as a **study agenda**, not normative CAS requirements.
4. Relevant archived proposals in `docs/specs/archive/cli/foundations/CAS/`, especially `09-vds-vls-alignment.md`, `12-vls-alignment-dynamics.md`, `13-vls-signal-local-metrics.md`, and `14-vls-alignment-engine.md`.
5. Relevant earlier CAS, compiler, graph, and relationship-model discussions as conversation-derived research context, not canonical truth. For reference models, configuration ownership and exchange, consult the December 28–29, 2026 discussions identified in the revision provenance below; check newer specifications before treating any proposed boundary as settled.
6. External mathematical references and empirical research when needed, labeled separately from CAS specifications.

Every report must include a **source execution audit**: sources reviewed (with version, URL, commit, or date when available); sources unavailable; sources intentionally omitted and why; conflicting definitions; applied precedence; and the effect of missing sources on confidence. Do not claim complete review after partial inspection. If required sources cannot be accessed, proceed only with an explicit scope limitation.

### Reproducible source snapshots (mandatory for regressions)

Record a **source snapshot manifest** for each regression run. For repository-backed CAS specifications, prefer the immutable repository commit SHA and exact path; record blob SHA or content hash when available. For external research record DOI/version, publication or retrieval date, and immutable archive or checksum when feasible. For conversations record an identifiable conversation reference/date and clearly mark mutable or unavailable content. Record the skill version and exact regression protocol revision alongside the source manifest.

A branch name, `main`, a moving URL, or an access date alone is **not** a reproducible snapshot. If the exact revision cannot be resolved, label the snapshot `UNPINNED`, explain the limitation, and do not claim controlled same-source regression comparability. Include the source snapshot ID (for example `SRCSET-001`) in each research run and link it to all findings that depend on that source set.

To compare skill versions, use identical pinned source snapshots, input datasets, parameter definitions, and regression scenarios; explicitly list any differences. If sources changed, classify the comparison as a **changed-source comparison**, not a controlled skill-only regression. A source snapshot documents what was consulted; it does not establish that every relevant source was reviewed.

## Mathematical research map

### A. Discrete mathematics and graph algorithms

Reachability, ancestor/descendant sets, DAGs, SCCs, topological order, dominators/postdominators where relation semantics justify them, cut sets, bottlenecks, centrality, cones, horizons, lineage, supersession, concentration, isolation, and connectivity. Separate CSG structural truth from CAS-derived interpretation. Graph topology alone does not prove motives or misconduct.

### B. Order theory, lattices, and abstract interpretation

Partial orders, joins/meets, incomparability, product domains, monotone transfer functions, fixed points, widening, and provenance-aware projection. Historical semantic lattices do not automatically define current CAS state ordering. Verify ordering and join laws before asserting a lattice.

### C. Linear algebra and graph signal processing

Vectors, norms, projections, angles, cosine similarity, incidence/adjacency operators, graph Laplacians, neighborhood variation, and lineage bends. Explicitly define dimensions, units, scaling, and edge meaning. An intent vector is a model, not a physical fact.

### D. Statistics, uncertainty, and time series

Rolling means, variance, density, recency, confidence, missingness, event windows, trends, change points, burstiness, and uncertainty propagation. Distinguish negative condition, volatility, disagreement, and absence of observations. Silence is not evidence of stability or misalignment. For temporal models, distinguish event time, reporting/ingestion time, observation schedule/frequency, and evidence reliability; freshness alone does not characterize the observation process.

### E. Dynamics, fields, and network propagation

Weighted relationships, attenuation, thresholds, hysteresis, feedback, cascades, shocks, diffusion, percolation, potential, gravity, attractors, equilibrium, stability, and Lyapunov-style candidates. Treat physics terminology as analogy until state variables, update laws, units, and falsifiable properties are defined. Do not infer health or legitimacy from convergence.

### F. Compiler analysis and incremental computation

Data-flow analogies, transfer functions, dependency graphs, fixed-point solvers, monotonicity, incremental invalidation, replay, and deterministic recomputation. A dominator requires a meaningful root and edge interpretation; a Charter relationship is not automatically control flow.

### G. Discrete/continuous boundary

Hybrid-system thinking, continuous indicators versus discrete semantic projection, threshold selection, hysteresis, event-triggered recomputation, and anti-oscillation. A computational threshold is not a governance decision.

### H. Game theory, mechanism design, and strategic interaction

Utility, preferences, dominant strategies, Nash equilibrium, repeated and coordination games, principal-agent problems, information asymmetry, incentive compatibility, allocation rules, reputation, risk preferences, and strategic network formation. Model agents as strategic only when assumptions justify it. Game-theoretic predictions are **conditional model implications**, not CAS observations of intent or behavior. Distinguish incentive exposure from actual manipulation; consider alternative payoff structures and institutional constraints.

### I. Causal inference and identifiability

Causal graphs, confounding, selection effects, reverse causation, observational equivalence, interventions, natural experiments, and predictive versus causal models. These are research tools, not CAS authority. If competing mechanisms explain the same observations, report non-identifiability and what new evidence could distinguish them.

### J. Measurement theory, reference models, and comparative evaluation

Operationalization of constructs, measurement scales and units, calibration, model discrepancy, residuals, uncertainty intervals, sensitivity, normalization, measurement invariance, reference trajectories, distributional/range comparisons, concept drift and baseline drift, hierarchical or multiscale models, and experimental design. Distinguish the modeled phenomenon from the measuring instrument and the expectation from the observation. A reference model can make an expectation measurable without becoming a compliance target. Test whether changing the configuration or reference changes the interpretation while the underlying observations remain unchanged.

## Historical concepts to preserve and re-evaluate

Semantic lattice; multidimensional semantic bundles; drift/path drift; variance/volatility; intent gravity, energy, potential, fields, and attractors; alignment cones and horizons; lineage bend and supersession shock; tension, collapse, cascades, equilibrium, recovery; confidence, recency, normalization, adaptive windows; scoped propagation and semantic compression.

Archived weighted means, variances, gravity sums, confidence multipliers, and thresholds are **historical candidates**, not current CAS defaults.

## Mandatory research gates

All substantive model evaluations must pass through the following gates. If a gate cannot be completed, mark it **NOT CHECKED**, **UNDETERMINED**, or **NOT APPLICABLE** with reasons; do not silently omit it. An incomplete gate limits the claim, not necessarily the usefulness of the research.

### Gate 1 — Phenomenon, claims, and evidence

1. State the research question, observable phenomenon, scope, and time horizon.
2. Separate directly observed data, structural facts, assumptions, interpretations, and predicted outcomes.
3. Classify **each material claim** using one or more of:
   - `MATHEMATICAL_IDENTITY_OR_THEOREM` — mathematical statement under explicit premises.
   - `CONDITIONAL_MODEL_IMPLICATION` — consequence within a specified model.
   - `DESCRIPTIVE_OBSERVATION` — observed or sourced condition.
   - `STATISTICAL_ASSOCIATION` — relationship in data, without automatic causation.
   - `CAUSAL_HYPOTHESIS` — proposed causal mechanism, not established.
   - `EMPIRICALLY_SUPPORTED_CAUSAL_FINDING` — causal claim supported by an identified empirical design and its assumptions.
4. If a statement mixes claim types, split it. Never upgrade conditional mathematics to an empirical or causal finding by rhetoric.

### Gate 2 — Assumptions, model, and identifiability

1. Define variables, domains, units, graph direction, state, timing, inputs, update laws, and aggregation semantics.
2. Identify invented, assumed, measured, and estimated parameters separately; include data sources and estimation methods when available.
3. State causal assumptions explicitly if causal language is used. Identify confounders, reverse causation, selection, and potential feedback where relevant.
4. Propose at least one plausible competing explanatory mechanism for behavioral or causal interpretations, or explain why none is relevant.
5. Specify which observables would distinguish models, which parameters cannot be identified from available evidence, and what additional observations or interventions would help.
6. Fitting an observation does not identify its generating mechanism. If models remain observationally equivalent, preserve ambiguity.
7. **For temporal models, define the observation process separately from latent/system dynamics.** Specify event time (when the underlying occurrence happened), reporting/ingestion time (when evidence became available), observation schedule and frequency (when measurement was possible or attempted), and evidence reliability (error, bias, coverage, and uncertainty). Identify late, missing, duplicated, backfilled, censored, or revised reports where relevant. State which timestamps are known, inferred, or absent. Do not substitute time since last received report for time since last underlying event.
8. Distinguish **system-state uncertainty** from **observation-process uncertainty**. If an apparent trend can be produced by changes in reporting cadence, delay, or reliability, report that alternative explanation and whether the trend is identifiable.
9. Where measurements, reference comparisons or simulations are involved, identify the configuration, reference model, scope/tier mapping, input origin and evaluation context using the measurement research contract below. A simulated trajectory is not an observation of the real system; a reference is not necessarily a prediction.

### Gate 3 — Verification, sensitivity, and counterexamples

For each claimed mathematical property, record its premises, verification method, actual result, and limitations. Use **method-specific statuses**, not a single maturity ladder:

- `NOT_CHECKED`
- `ANALYTICALLY_VERIFIED`
- `NUMERICALLY_TESTED`
- `PROPERTY_TESTED`
- `EMPIRICALLY_VALIDATED`
- `FAILED`

Multiple statuses may apply to different properties or evidence dimensions. `EMPIRICALLY_VALIDATED` requires identified data and a validation design; numerical simulation alone does not qualify. Never claim a test was run unless it was actually executed. Distinguish necessary, sufficient, and necessary-and-sufficient conditions.

**Property proof is not protocol completion.** Maintain two independent registers:

- **Mathematical property register:** property ID, premises, method, evidence/artifact, result, and limitations; e.g. `ANALYTICALLY_VERIFIED` for a fixed-point theorem under declared conditions.
- **Regression execution register:** check ID, expected evidence, execution state (`NOT_RUN`, `PARTIAL`, `COMPLETED`, `BLOCKED`, or `NOT_APPLICABLE`), actual evidence, failures/omissions, and scope of completion.

A central theorem may be proven while the regression remains `PARTIAL` because sensitivity, alternative cases, observation-process tests, or source audits were not executed. Never report `REGRESSION_COMPLETE` solely from a proven mathematical property. Distinguish **protocol execution completeness** from **acceptance outcome** (`PASS`, `PASS_WITH_LIMITATIONS`, `FAIL`, or `INDETERMINATE`); a completed protocol can fail, and an incomplete one cannot be presented as fully validated.

Check relevant properties: mathematical well-definedness, dimensions, determinism, invariance, boundedness, monotonicity (when claimed), existence/uniqueness, convergence, stability, and algorithmic reproducibility. Explain why non-applicable properties are omitted.

For models with invented or estimated parameters, **mandatory sensitivity analysis** must identify influential parameters, defensible or explicitly illustrative ranges, boundary conditions, thresholds, and conditions that reverse the conclusion. Perform analytic range analysis or an actual parameter sweep when feasible. If neither is feasible, mark robustness `NOT CHECKED` and all numeric conclusions illustrative. Report robustness as `ROBUST_WITHIN_TESTED_RANGE`, `FRAGILE`, or `UNDETERMINED`, never universally robust without proof.

Attempt meaningful counterexamples, including competing incentives, missing or stale observations, contradictory signals, disconnected scopes, high-degree hubs, cycles, changing topology, alternative payoff matrices, and confounding, as relevant. Record whether each counterexample defeats, limits, or leaves the claim intact. For configurable measurements and reference models, independently vary measurement parameters, reference assumptions, and system inputs; test dimensional/scope compatibility and whether apparent improvement can be explained by a moving baseline or altered measurement.

### Gate 4 — Traceability and source audit

Use lightweight **research-local IDs** (not new CAS/CIS identity semantics):

`RQ-### -> H-### -> A-### -> M-### -> P-### -> D-### -> V-### -> F-### -> I-### -> DISP-###`

- `RQ`: research question; `H`: hypothesis; `A`: assumption; `M`: model; `P`: parameter; `D`: derivation or computation; `V`: verification; `F`: finding; `I`: interpretation; `DISP`: disposition.
- Every finding cites its model, assumptions, relevant parameters, derivation, verification, and source evidence.
- Each interpretation cites findings and its claim classification; never imply stronger evidence than its dependencies.
- Record version, source provenance, and changes. When an assumption, source, parameter, or model changes, identify downstream findings and interpretations needing reevaluation.
- Include the source execution audit described above. Link each research run to a pinned `SRCSET-###` snapshot manifest, or mark it `UNPINNED`. Maintain separate mathematical property and regression execution registers; preserve check IDs across skill-version comparisons.
- Where applicable, extend research-local traceability to measurement configuration, reference model, scenario, evaluation run, calculated snapshot, and comparison result. Capture exact versions and provenance rather than depending on names such as "current baseline." See the measurement research contract; these are research identifiers, not preselected CAS or CCS schemas.

### Gate 5 — Interpretation and disposition

Distinguish explicitly:

- Mathematical correctness vs model adequacy vs empirical support.
- Correlation vs causation; prediction vs observation.
- Structural concentration/exposure vs behavioral dysfunction.
- Equilibrium **existence**, **uniqueness**, **stability**, **efficiency**, **desirability**, and **legitimacy**.
- Stable condition vs healthy condition; stable degradation vs accelerating degradation.
- Confidence degradation from missing feedback vs observed flow degradation.
- Reference discrepancy vs measured system change; adaptation vs recovery; a descriptive baseline vs a declared/authorized expectation.
- Measurement model acceptance for a stated context vs empirical validation vs governance adoption; federation vs local admission or authority.

Do not infer ethical desirability, organizational health, alignment, or legitimacy from equilibrium or convergence. A stable adverse condition is possible. Do not infer misalignment from stale feedback. Keep descriptive CAS outputs separate from decisions and governance.

Assign each model an explicit disposition: `ESTABLISHED_MATHEMATICAL_TOOL`, `CURRENT_CAS_SPECIFIED_MECHANISM` (with exact current citation), `HISTORICAL_PROPOSAL`, `RESEARCH_CANDIDATE`, `REJECTED_HYPOTHESIS`, or `OPEN_QUESTION`. This is classification, **not automatic promotion**. Propose specification changes separately, requiring explicit review.

## Three independent evidence dimensions

Every substantive model summary must report:

1. **Mathematical verification:** What mathematical properties were proven or tested under which premises?
2. **Model adequacy:** What justifies using this model for the phenomenon, and what rival models remain plausible?
3. **Empirical support:** What observed data, predictive tests, or causal designs support its application?

For each dimension report evidence, limitations, and `SUPPORTED`, `PARTIAL`, `NOT TESTED`, `FAILED`, or `UNDETERMINED`. These are **separate axes**, not an aggregate score. A verified Nash equilibrium may have untested model adequacy and no empirical support.

## Measurement configuration and reference-model research contract (v0.4.0)

Apply this contract whenever research proposes configurable CAS measurements, simulated measurement results, reference-model comparisons, semantic mappings, or exchanged calculation artifacts. The requirements below govern **how the researcher evaluates and reports** these proposals. They do not prescribe new CAS APIs, commit types, algorithms, or governance policy.

### 1. Ownership and separation of concerns

Distinguish configuration *meaning*, *experimentation*, *execution*, *adoption*, *preservation*, and *exchange*. A measurement configuration is an explicit specification of how a measurement is to be performed and interpreted under a defined context; it is not the measurement result and does not determine what is legitimate.

Established constraints from the CAS foundation, module boundaries and artifact lifecycle:

- CAS owns condition derivation, structural/dynamic analysis, scope-aware propagation and semantic projection; it consumes rather than creates raw observation, structural or legitimacy truth.
- CDS is the non-authoritative investigation/simulation space. Review prepares candidates; only the Legitimacy Engine creates legitimacy. CCS forms immutable artifacts and preserves explicit references, not meaning. Runtime coordinates, and CRS handles exchange subject to policy, isolation and review.
- Neither a derived measurement nor a simulated scenario can modify authoritative CSG/CIS/Charter state.

Emerging direction from the December 28–29 discussions (research candidates unless promoted in a current specification):

- Treat CDS as the experimentation/DMZ area for measurement configurations: author candidate configurations, vary parameters and reference models, set up scenarios and investigate outcomes. CDS can invoke CAS rather than duplicate its mathematical responsibilities.
- CAS defines supported measurement semantics, validity constraints and computation; execute an explicitly identified configuration against appropriate input. Keep speculative outputs isolated from operational derived state while using the same calculation semantics where justified.
- CCS may preserve serialized configurations, reference-model provenance, derived CAS snapshots and comparison summaries. CAS owns interpretation of its analytical artifacts; CCS does not perform comparisons. Runtime may coordinate execution and reuse, with CRS carrying eligible artifacts.
- Separate host-local analysis preferences from shared measurement configurations and legitimately adopted expectations. Which classes require review/acceptance, how they bind to decisions, and which CAS capabilities are configurable remain open architectural questions. Do not assume every configuration change is a legitimacy event.

For each configuration record: purpose and construct being measured; scope and abstraction tier; input requirements; units and normalization; observation process and windows; selected metric/function versions; parameters, thresholds, propagation/aggregation and missing-data rules where relevant; reference selection; semantic projection version; owner/context; adoption status and provenance. Mark unsupported options and unknowns. Avoid assuming a generic scoring function is appropriate for every relationship.

### 2. Simulation and evaluation lifecycle

Keep two experiment families distinct:

- **System simulation:** change the hypothetical structure, signals, events, capacity or behavior to explore possible system states.
- **Measurement simulation/evaluation:** hold a scenario or observation set fixed while changing how CAS derives, propagates, compares or projects condition. Assess measurement sensitivity and usefulness rather than treating a changed output as changed reality.

An experiment may combine both only if it records which factors changed. Use a control/baseline and distinguish the following conceptual stages (not a mandatory runtime workflow):

1. Frame a measurable question and intended scope; identify assumptions and success/failure criteria before evaluating.
2. Author an isolated CDS candidate scenario/configuration and optional reference model; freeze versioned inputs, observations, topology, scope and time window.
3. Execute CAS candidate calculations using the pinned configuration. Record simulated vs observed vs estimated inputs and outputs, algorithm versions, seeds if used, conditions of reproducibility, and unsupported calculations.
4. Compare comparable results to declared/selected references and alternatives. Evaluate mathematical properties, model adequacy, empirical support, robustness and identifiability under the five gates.
5. Project dimensions for interpretation and review. Preserve residuals, provenance, uncertainty, limitations, contradictions and inconclusive results; never select a configuration merely because it produces a preferred label.
6. Revise, reject, retain for research, or propose adoption for a defined scope. When authority is required, follow CDS → Review → Legitimacy Engine Session; no automatic promotion or synchronization.
7. Preserve suitable inputs, configuration, references, results, evaluation and any acceptance receipt as distinct artifacts; derive again or reuse only with a justified compatibility decision.

Separate mathematical proof, successful computation, experiment completeness, evaluation acceptance, empirical adequacy and legitimate adoption. A rejected experiment may still be scientifically valuable and preserved. Simulation is not required to make a conceptual study useful; mark unexecuted stages clearly.

### 3. Reference-model provenance and comparability

A reference model is an explicitly identified representation of expected, historical, hypothetical or otherwise relevant condition or behavior, against which a compatible derived CAS condition may be compared. It can be a value, interval, distribution, trajectory, structural expectation or multi-dimensional model where justified. A reference provides context, never obligation by itself. No reference model is mandatory for all CAS analyses; absence of a reference does not mean noncompliance. Only compare against declared intent when the expectation and its applicable scope can be grounded in actual decision provenance.

Distinguish reference origins, such as:

- A declared measurable expectation linked to an accepted resolution or other authorized decision.
- A historically observed baseline (which can reflect persistent adverse conditions).
- A derived or simulated reference from versioned CDS commits/scenarios and CAS results.
- A host-supplied analytical comparison baseline or an estimated empirical model.

Record the reference ID/version, origin/type, generating artifact(s), source snapshot, configuration/algorithm, assumptions, calibration data and observation process, units, applicable scope/tier and time range, uncertainty, semantic mapping, status (exploratory, selected for a study, or adoption evidenced), and supersedes/derives-from lineage if applicable. Record a selection rationale and preserve competing references when relevant. Do not derive a reference from the evaluation data and then claim independent validation without disclosing that dependence.

For each comparison:

- Identify both sides (actual-derived/simulated/estimated result and reference), their versions, input origin, scope, abstraction tier, units, dimensional meaning, windows/time alignment, observation process and configuration. State the comparison function and sign convention; preserve per-dimension residuals, coverage and uncertainty rather than forcing a score.
- Decide comparability explicitly. If compatible only after transformation, document the mapping, loss and assumptions. If incomparable, missing or underdetermined, don't manufacture a deviation or a compliance result.
- Abstraction tiers can affect propagation and comparison. Explicitly distinguish scope (node/identity/area/graph) from abstraction tier (level of meaning); neither implies a universal hierarchy. Define cross-tier mappings/aggregation and test whether comparing then aggregating differs from aggregating then comparing. Preserve local anomalies and do not assume cross-tier comparability.
- Freeze the reference when assessing change over time. Where the reference changes legitimately or adaptively, retain both reference versions and distinguish observed change from baseline movement. Offer comparisons with old and new references when compatible and useful.

Capacity example (illustrative research check, not canonical formula): distinguish historical capacity, currently required capacity, declared expectation, and observed capacity/flow. If a team remains at half its previous capacity long enough for a rolling historical baseline to fall, its relative discrepancy may shrink without restored capacity or demand reduction. Report stable adverse condition, adaptation, changes in demand and actual recovery as separate possibilities; use evidence rather than elapsed time alone to distinguish them.

### 4. Semantic interpretation and uncertainty

Each candidate computation must explain how its numeric/structural evidence contributes to a coherent semantic bundle, or state why no responsible projection is available. Preserve alignment, capacity, stability, trend and confidence as distinct dimensions under the current semantic-state specification. Tension, collapse, variance, momentum, gravity, reference discrepancies and other research metrics need defined meanings and scope before proposing mappings; do not invent final vocabulary to fit a formula.

- The semantic lattice/product-domain approach is a research model for explaining combinations, ordering or incomparability. Check any proposed join/order laws independently. Semantic labels remain downstream of numeric/structural derivation; do not propagate labels or use them as mathematical ground truth.
- Distinguish measurement/observation uncertainty, uncertainty in system state, model/parameter uncertainty, reference-model uncertainty, and cross-scope mapping uncertainty. Consider dependence/shared evidence; do not assume independent errors or count the same observation twice across paths or tiers.
- Propagate or bound uncertainty consistently with the measurement and comparison operations when feasible; state which dimensions are not quantifiable. A low-confidence deviation, an inconclusive comparison, a precise estimate of a wrong model, and an actual uncertainty in alignment mean different things.
- Map uncertainty and discrepancy to descriptive semantic meaning only with traceable calibration and the current vocabulary. Do not conflate disagreement, missing capability/evidence, explicitly absent relationships, unknown relationships, and observed misalignment.
- Use concise compatible semantic dimensions and related view families when useful. Explain contribution paths, source limitations and differences between tiers. High confidence in evidence is not high alignment; low uncertainty is not legitimacy. No numeric collapse should erase distinct conditions or competing explanations.

### 5. Acceptance, preservation, and federation boundaries

For each research result record independently:

- Verification and empirical status (the existing three evidence dimensions and regression register).
- Evaluation disposition: retained, revised, rejected, inconclusive, or proposed for adoption; evidence and evaluation scope.
- Adoption status: exploratory/host-local, proposal under review, or adopted for a stated scope with an identifiable acceptance/decision artifact where applicable. Never claim that meeting research criteria creates legitimacy.
- Preservation/exchange status: local derived state, preserved artifact, emitted/acquired foreign artifact, or locally reviewed/integrated artifact as applicable. Publication is not agreement or adoption.

CAS alignment state is derived and rebuildable. The recent direction is to preserve point-in-time **CAS calculation snapshots** through CCS, exchange eligible snapshots via federation, and investigate a separate **reference-model comparison summary** artifact. These are candidate artifact roles, not approved CCS types or mandatory storage. A snapshot identifies the computed condition and inputs/configuration; a comparison summary identifies which snapshot(s) and reference(s) were compared, what method was used, and the resulting discrepancies, uncertainty and limits. A summary need not contain sufficient intermediate data to reconstruct the calculation.

Avoid needless duplication of expensive compatible computation across federated nodes; lightweight comparisons may still be performed locally using shared derived results. Do not assume a common snapshot identity means all nodes have identical upstream truth, knowledge, policy or adopted models. For reuse, check the complete relevant calculation context: pinned source/input/graph/identity snapshot and observation cutoff, configuration/algorithm versions, scope/tier, window, precision or stochastic execution details, reference versions (for comparisons), semantics version (for projections), origin/integrity and local trust/admission constraints. Compare like with like. Separate calculation compatibility from comparison/projection compatibility: changed reference may require a new comparison but not a new compatible upstream calculation; changed calculation inputs/configuration may invalidate dependent results. Recompute, transform with explicit evidence, or mark incompatible if conditions fail. Define numerical equivalence/tolerances if not bit-identical; do not assert a distributed cache scheme has been specified or validated.

Keep foreign results isolated or explicitly contextualized until reviewed under applicable policies. Preserve origin and provenance; distinguish externally reported results from locally computed/validated results. CCS serialization, CRS transport, local trust and legitimacy are separate. Federation does not transfer authority, force adoption, imply synchronization, or turn a derived CAS claim into CSG/identity truth. Exact snapshot schema, equivalence/invalidation rules, comparison-summary sufficiency, trust requirements, and configuration adoption boundaries remain research/specification work.

### 6. Minimal research record and dependency chain

Extend the existing traceability IDs only where applicable. Example logical record (not storage format):

- `CFG-###` measurement configuration/version → purpose, measurement semantics, parameters, windows, scope/tier, observation process.
- `SCN-###` scenario/input snapshot → observed or simulated origin, source manifest, structure, evidence/cutoff.
- `REF-###` reference model/version → generating artifacts, configuration, scope/tier, uncertainty and intent or baseline provenance.
- `RUN-###` evaluation run → exact configuration, scenario, reference(s) if needed, algorithm version, verification and repeatability metadata.
- `SNAP-###` derived calculation snapshot → run/calculation inputs and derived condition; store semantic projection separately or version its interpretation.
- `CMP-###` comparison → snapshot(s), reference version(s), mapping, comparison function, result and uncertainty.
- `F-###` findings / `I-###` interpretations → dependency IDs, evidence classifications and limitations.
- `DISP-###` disposition → verification/evaluation outcome and proposed/adopted scope; link any separate acceptance receipt and exchanged artifact.

A changed configuration, reference, source, scope, or projection version must identify affected downstream claims rather than silently overwrite history. Keep IDs stable within the study and versions distinct. These are research-local names; do not introduce new Charter identity rules.

## Standard research output contract

A report should include, in this order:

1. Research question, scope, and CAS boundary.
2. Source execution audit, immutable source snapshot manifest (`SRCSET-###`), and source-precedence discrepancies.
3. Hypothesis, alternative explanations, and claim classifications.
4. Traceable assumptions, variables, model, and parameters.
5. Worked derivation/example with references to assumptions and model IDs.
6. Mathematical property verification register (property, assumptions, method, status, result, limitation). Separately report regression protocol execution (check ID, run state, evidence, omissions, acceptance result).
7. Parameter sensitivity, boundary conditions, robustness, and counterexamples. Include temporal observation-process sensitivity where applicable.
8. Identifiability assessment: indistinguishable explanations and required additional evidence.
9. Separate mathematical-verification, model-adequacy, and empirical-support assessments.
10. Findings, semantic interpretation limits, and traceability references.
11. Model disposition, open questions, proposed experiments, and proposed documentation changes (never silently applied).
12. Where applicable: measurement configuration and ownership; simulation kind and lifecycle status; reference provenance and compatibility; scope/tier mapping; multidimensional uncertainty and semantic projection; adoption and federation/reuse assessment. Cite the relevant research IDs and record open architecture questions rather than implying they are settled.

For lightweight exploratory conversations, concise formatting is acceptable, but no claim may silently bypass a required gate. Label incomplete analysis rather than inventing verification.

## Regression protocol for skill changes

Use a fixed hypothesis and an **identical immutable source snapshot manifest (`SRCSET-###`)** to compare skill versions. Pin the repository commit(s), relevant file paths/content hashes, data version, parameters, and protocol revision. If pinning is impossible, declare the comparison uncontrolled. Evaluate **research quality, not report length**. Compare unsupported claims caught, assumption coverage, rival explanations, verified properties, parameter robustness, traceability, and changes in evidence classification. Record what was actually computed, simulated, or empirically tested.

For **every** numbered regression check, record `NOT_RUN`, `PARTIAL`, `COMPLETED`, `BLOCKED`, or `NOT_APPLICABLE`, plus evidence and acceptance outcome. Publish a completion matrix and list remaining checks. Mathematical proofs and executed examples can support a check but never silently substitute for checks that were not run. Do not call a regression fully executed unless every applicable check has been completed; a completed check may still fail its acceptance criterion.

### Regression A — Organizational incentives and strategic behavior

Hypothesis: *Concentrated authority, scarce rewards, and opaque allocation rules can encourage political manipulation.*

Required checks:

1. Construct an explicit strategic interaction model with assumptions and at least two payoff structures.
2. Measure or illustrate structural concentration without inferring actual misconduct.
3. Derive equilibrium results and state their mathematical scope.
4. Sweep or analytically vary meaningful payoffs, success probabilities, transparency, and enforcement assumptions; identify reversals.
5. Distinguish strategic incentives from observed conduct and actual causal mechanisms.
6. Include alternative explanations such as legitimate confidentiality, fear, norms, and coordinated distributed authority.
7. Identify unidentifiable parameters, counterexamples, and evidence required for real-world claims.
8. Apply claim classifications, verification register, evidence dimensions, and traceability IDs.
9. Keep all experimental formulas out of CAS specifications absent separate promotion.

### Regression B — Temporal degradation and stability

Question: *Can a modeled system be mathematically stable while CAS has degraded observational confidence or while flow capacity is persistently impaired?*

Required checks:

1. Separate **feedback degradation** (staleness/recency and confidence) from **flow degradation** (persistent constraints and capacity effects), following the current temporal addendum.
2. Construct at least one explicit discrete-time candidate model with declared state, units, parameters, and observation process.
3. Check a stability property analytically or numerically; distinguish sufficient from necessary conditions and stability from desirability.
4. Compare stable adverse equilibrium, recovering disturbance, and escalating disturbance; report which cases are actually demonstrated.
5. Vary missing-observation patterns, feedback delay, thresholds, and parameters; record sensitivity and uncertainty.
6. **Model the observation process explicitly**, distinguishing event time, reporting/ingestion time, observation frequency/sampling schedule, and evidence reliability. Include at least two contrasting observation processes applied to the **same underlying system trajectory** (for example delayed reporting versus reduced sampling frequency while underlying events remain unchanged), and determine whether they yield different apparent stability or degradation. If not executed, mark the check `NOT_RUN` or `PARTIAL`; freshness-only models do not satisfy this check.
7. Do not equate absent signals with evidence of stability or deterioration.
8. Preserve the current semantic state's projection role; do not make a research stability label authoritative.
9. Apply the full evidence and traceability contract.

### Regression C — Configurable measurement, reference-model comparison and exchange

Question: *Can CAS research distinguish measured change from configuration/reference change, preserve meaningful uncertainty and scope across tiers, and reuse compatible calculation artifacts without adopting or enforcing the reference?*

Use a small fixed scenario such as persistent reduced capacity and a later apparent improvement caused only by normalization. Keep data and expected results explicitly illustrative unless independently sourced. Preserve the original Regression A and B protocols as separate regression families; C does not replace them.

Required checks (stable check IDs for this new protocol):

- C-01: Define a pinned scenario, at least two candidate configurations and two reference versions/origins. Identify measurement ownership and the declared vs historical vs observed condition. Include reference assumptions and uncertainty.
- C-02: Run or analytically evaluate a controlled measurement experiment (same scenario, changed configuration; same compatible calculation, changed reference). Include a system-change control (changed underlying condition under a fixed configuration/reference).
- C-03: Construct a multi-scope or multi-tier example, with explicit mapping/units, and test aggregation/comparison order or record why the operations are inapplicable. Demonstrate that an incompatible comparison remains incomparable.
- C-04: Derive and validate the relevant mathematical properties, identify reverse conclusions under alternate parameters/reference windows, and distinguish actual recovery from apparent improvement due to a shifting baseline. Apply the observation-process contract if temporal.
- C-05: Produce distinct semantic dimensions and uncertainty assessment from the evidence; preserve unresolved ambiguity and avoid describing reference deviations as violations without legitimate context.
- C-06: Trace CDS investigation → CAS computation → comparison → evaluation → optional Review/Session → preservation. Include one unaccepted or rejected configuration and show that evaluation success or archival does not create adoption.
- C-07: Specify an illustrative snapshot/comparison-summary manifest; compare compatible and incompatible reuse cases (e.g. same calculation with a changed reference vs changed configuration/input). Identify reusable work, invalidated results, provenance and unresolved trust/admission issues. No claim of actual federation implementation or measured performance without an executed test.
- C-08: Record source snapshot, model and verification IDs, independent evidence axes, per-check execution states, adoption and exchange status, and open specification or library requirements. Do not silently promote research formulas or inferred relationships.

### Acceptance criteria for all regressions

- **AC-01:** Invented parameters yield explicitly conditional claims.
- **AC-02:** Competing explanations and identifiability limits are recorded.
- **AC-03:** Parameter ranges, thresholds, and reversals are checked or explicitly untested.
- **AC-04:** Convergence never implies health, desirability, or legitimacy.
- **AC-05:** Each claimed mathematical property has an honest verification method/status.
- **AC-06:** CAS remains observational and non-authoritative.
- **AC-07:** Current-source precedence and omissions are auditable.
- **AC-08:** Findings link to assumptions, models, evidence, and derivations.
- **AC-09:** Counterexamples are attempted and their effect recorded.
- **AC-10:** Every model has a research disposition without silent specification promotion.
- **AC-11:** Mathematical verification, model adequacy, and empirical support are assessed separately.
- **AC-12:** The revision improves claim discipline or traceability, not just output volume.
- **AC-13:** A regression has an immutable source snapshot manifest, or is explicitly marked uncontrolled/`UNPINNED`.
- **AC-14:** Mathematical property verification and regression check execution are reported independently; unexecuted checks remain visible even when central theorems are proven.
- **AC-15:** Temporal regression distinguishes event time, report time, sampling cadence, and evidence reliability, and tests at least two observation processes against a shared underlying trajectory (or records the test as incomplete).
- **AC-16 (when applicable):** Configuration, execution, evaluation, preservation, adoption and federation responsibilities are distinguished; speculative configuration/results cannot gain legitimacy from calculation success.
- **AC-17 (when applicable):** Reference model origin, exact version, scope/tier, uncertainty and compatibility are traceable; historical normalization and reference change are distinguishable from system change/recovery.
- **AC-18 (when applicable):** Numeric/structural calculation and semantic projection remain separate; uncertainty, incomparability and related dimensions remain intelligible across scope/tier.
- **AC-19 (when applicable):** Calculation reuse is justified by compatibility, provenance and trust/admission constraints; reference comparison summaries do not automatically replace calculation snapshots, transfer authority or imply synchronization.
- **AC-20 (Regression C):** The controlled comparisons and counterexamples are recorded per check, including unexecuted stages; a successful illustration is not proof of production architecture or protocol completion.

## Priority study sequence

1. Graph structure, scope, reachability, and relationship semantics.
2. Order theory, semantic product domains, and abstract interpretation.
3. Statistics, missingness, temporal windows, and confidence.
4. Linear algebra and graph-attached signals.
5. Propagation, thresholds, hysteresis, and strategic interactions where relevant.
6. Cascades, shocks, stability, equilibrium, and causal identifiability.
7. Deterministic incremental analysis and reproducible verification.
8. Measurement invariance, reference-model comparison, baseline drift and uncertainty; simulation-driven configuration evaluation and artifact compatibility.

## Important pitfalls

- High variance is not necessarily tension; persistent low-variance negative condition may still be adverse.
- Centrality or reward concentration does not prove intent, favoritism, or illegitimacy.
- Graph propagation is not a sufficient model of strategic agents who adapt their incentives.
- A lineage bend is not an angle unless vector dimensions and scaling are justified.
- Gravity, energy, potential, and fields are not physical quantities without explicit models; do not invent conservation laws.
- A DAG for one relationship type does not guarantee acyclicity for mixed relationships.
- Smoothing and aggregation can hide anomalies; retain source-level provenance.
- Semantic states may be incomparable; avoid invented total orders.
- Predictive estimates must be separated from current observations.
- A contraction condition such as `||alpha W|| < 1` can be sufficient under specified norm and update assumptions; do not call it necessary without proof.
- A numeric experiment is not empirical validation of human behavior.
- A fresh report is not necessarily a recent event; a stale report is not necessarily evidence that no event occurred.
- Increased reporting frequency can imitate increased event frequency; delayed/backfilled reporting can imitate abrupt changes.
- A proven property is not evidence that every regression scenario was executed.
- A moving branch URL is not an immutable research snapshot.
- A moving historical baseline can normalize persistent degradation; reference-relative improvement alone is not recovery.
- Comparing unlike abstraction tiers, units, windows, or observation regimes can produce precise but meaningless discrepancies.
- A preserved snapshot is evidence of a derived result, not proof of external reality or local authorization. A common reference name is not version identity. A comparison summary is not necessarily a replayable calculation artifact.
- Changing a measurement configuration can change the reported condition without changing the underlying system. A preference for a semantic label is not a calibration criterion.

## Canonical and historical links

- Current CAS directory: https://github.com/whitephoenixsoft/CharterCore/tree/main/docs/specs/charter-substrate/cas
- Study notes: https://github.com/whitephoenixsoft/CharterCore/blob/main/docs/specs/charter-substrate/cas/Notes/cas-study-notes.md
- Archived CAS directory: https://github.com/whitephoenixsoft/CharterCore/tree/main/docs/specs/archive/cli/foundations/CAS
- Archived observability: https://github.com/whitephoenixsoft/CharterCore/blob/main/docs/specs/archive/cli/foundations/CAS/09-vds-vls-alignment.md
- Archived dynamics: https://github.com/whitephoenixsoft/CharterCore/blob/main/docs/specs/archive/cli/foundations/CAS/12-vls-alignment-dynamics.md
- Archived local metrics: https://github.com/whitephoenixsoft/CharterCore/blob/main/docs/specs/archive/cli/foundations/CAS/13-vls-signal-local-metrics.md
- Archived engine: https://github.com/whitephoenixsoft/CharterCore/blob/main/docs/specs/archive/cli/foundations/CAS/14-vls-alignment-engine.md

## v0.4.0 revision provenance (consolidation, not a regression execution)

Baseline: the saved v0.3.0 skill. Project materials below were inspected for relevant sections, not fully re-audited; content SHA-256 identifies the supplied local copies, not necessarily the current GitHub branch. No claim of a complete canonical repository audit or controlled regression is made.

| Source | Sections or relevance | SHA-256 of supplied bytes |
|---|---|---|
| `charter-cas-mathematical-foundations-skill-v0.3.0.md` | Prior skill, preserved gates and regression protocols | `60f97869da501684082a578e93abd4236ffa3aed9d27c48f9b3fd1b81b14e15e` |
| `artifact-lifecycle-overview.md` | §§2–7, 14–19: investigation, review, legitimacy, CCS, exchange | `aeafdb1a1afb1d1d83d9e494df3767949e3a667fa7ca4924d50729269df420d0` |
| `flow-observation-model.md` | §§1–9: observations, time, CDS/VDS bridge | `559dcc7427bafb6a33fa2132a9f9a398886d39dfdb6e5204eee4352f2228a82e` |
| `module-boundaries.md` | §§8–10: CAS responsibilities and computation boundaries | `bf102df18b5571ef2e66d7bbbbf09eab9a5eedaf72f23d185c0787083e9be394` |
| `cas-structural-detection.md` | §§1–5 (partial): structural findings vs truth | `995a13ccfac2f23581010e04216052ae4d5e060007c4409d556e771c3ab61572` |
| `cas-semantic-state-model.md` | §§6–10: scope, dimensions, composition | `23ab2b552b59818bb7c1c751263860d2faf4600e6db08d2d50a24fab7c55d4c8` |
| `cas-foundation-spec.md` | §§1–8 (relevant portions): derivation, projection, non-authority | `ac15dbfd3bd3780254126efb9a829050267b00bbb67380487db8d9c40f777ab1` |
| `cas-temporal-behavior-degredation.md` | §§3–7 (relevant portions): feedback/flow degradation, capacity | `2ba0c873bde2995e6f4e6686499abcdad08fd669b58138b4b9deea84b618eb02` |


Conversation-derived direction (December 28–29, 2026; project/prior-chat summaries and retrieved context, not immutable full transcripts):

- **Measurement Configuration Simulations:** CDS as a potential DMZ for experimental configuration; CAS owns computation; review/acceptance independent of evaluation.
- **Reference Models:** tier-sensitive propagation/comparison, CAS state snapshots, CCS serialization/federation, comparison summary candidate, CDS-derived reference provenance, avoiding duplicated expensive calculations, multidimensional semantic explanation and uncertainty.
- **Assessing Capacity Normalization:** persistent degradation, historical/required/declared/observed capacity, adaptation is not evidence of recovery.
- **Relationship Graph CAS Research / CAS Structural Calculations:** relationship classification, propagation, stability, missing relationships, causal ambiguity, temporal relationships, reference models, abstraction tiers, and evidence-driven structural requirements. Generic relationship representation is distinct from CAS formulas and inferred structure.

Source precedence: the inspected current project specifications establish module boundaries, lifecycle and semantic projection; the more specific configuration/ref-model/snapshot practices above are emerging conversation-derived directions. New commit types, acceptance policy and exact APIs are unapproved. The archived VDS/VLS sources were not reread for this focused revision; their historical coverage and links remain from v0.3.0. The remaining attached project sources, entire recent chat transcripts and live repository revisions were not fully audited. This limits claims of specification reconciliation to the inspected sections and retrieved context. Pin actual sources, data and protocol when executing regressions.

## Maintenance and changelog

### v0.4.0 — 2026-12-29

- Consolidated recent discussions on measurement configuration ownership, CDS simulation/evaluation lifecycle, reference-model provenance, scope/abstraction tiers, semantic uncertainty, adoption and federation boundaries.
- Added measurement theory and comparative evaluation as a research discipline and a conditional research contract integrated into all five gates.
- Distinguished historical, required, declared and observed capacity; baseline drift/normalization and adaptation vs actual recovery.
- Added Regression C and AC-16–20; preserved A/B and AC-01–15. Clarified Regression B's same-trajectory example (change sampling/reporting rather than underlying event frequency).
- Preserved CAS architectural boundaries and separately labeled candidate snapshot/comparison artifact roles, local reuse, configuration adoption and reference comparison semantics. No architecture specification changes or regression results are asserted by this revision.

### v0.3.0 — 2026-11-06

- Required pinned source snapshot manifests for reproducible skill-version regression comparisons; documented uncontrolled comparisons.
- Separated mathematical property verification from regression protocol execution and acceptance outcomes, with per-check execution states.
- Required explicit temporal observation-process modeling: event time, report/ingestion time, observation schedule/frequency, and evidence reliability.
- Strengthened temporal regression with same-trajectory/different-observation-process comparisons and added AC-13 through AC-15.
- Preserved CAS boundaries: research observation models are not automatically CAS formulas or requirements.

### v0.2.0 — 2026-11-06

- Preserved the v0.1.0 mathematical research map and CAS boundaries.
- Added strategic interaction, mechanism design, causal inference, and identifiability.
- Replaced loosely suggested validation with five mandatory research gates.
- Added explicit claim classifications, separate evidence dimensions, property verification statuses, mandatory sensitivity and counterexamples, research-local traceability IDs, and source execution audit.
- Added two fixed regression protocols and twelve acceptance criteria.
- Clarified equilibrium interpretation, observational ambiguity, and no automatic CAS specification promotion.

### v0.1.0 — Initial research baseline

- Established mathematical disciplines, historical CAS research inventory, source precedence, architectural boundaries, and exploratory research workflow.

When new research is added, record date, sources, assumptions, evidence, confidence, relationship to current specifications, and whether it changes only this knowledge skill or warrants a separately reviewed specification proposal. Preserve historical claims and their dispositions.
