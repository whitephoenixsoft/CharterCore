# Charter Architecture — Return Checkpoint

Date: 2026-12-28
Status: Deferred architecture work / continuity record. Not an accepted specification, implementation plan, or new architectural canon.
Trigger: Resume when the user returns to Charter after the current independent-library work. Do not treat this record as an instruction to restart Charter immediately.

## 1. User-authored north star

Charter is a reusable substrate for explicit decision memory, legitimacy, decision exegesis, alignment and review. Its purpose is not to impose compliance or optimize people, but to make decisions, their scope and authority, history, observations and relationships understandable over time. It is a mirror, not an oracle. Preserve ambiguity, independent judgment, local authorship, revision without shame, and non-coercive visibility.

**Structural compassion applies to software systems as well as humans.** Systems carry historical decisions, constraints, responsibilities, institutional memory and dependencies. Treat divergence, degraded supportability, failure, silence, and changing circumstances as information rather than as moral failures or automatic causes for intervention. Make change deliberate and reversible where possible; make irreversible consequences explicit. Respect legacy systems' histories and distinct contexts. The user understands this direction as beneficial to people, the systems they sustain, and human–AI collaboration over the long term.

Charter Core is the legitimacy engine. The larger Charter ecosystem is the supporting substrate composition; a CLI, note-taking interface, guidance layer, governance tool, or host agent must not redefine its ontology. AI is subordinate to traceable artifacts and explicit decisions; it may explain, identify uncertainty and suggest investigation, but must not silently create authority or rewrite meaning.

## 2. Historical correction: VDS and VLS preceded their incorporation into Charter

The user explicitly clarified that VDS and VLS were originally intended as hosts, before their concepts were carried into Charter.

The independent [Value-Directed Systems repository](https://github.com/whitephoenixsoft/value-directed-systems/tree/main) describes VDS and VLS as software archetypes that need not depend on Charter. [Charter as a Reference Decision Ledger](https://github.com/whitephoenixsoft/value-directed-systems/blob/main/vds/09-chartercore-as-reference-impl.md) explicitly positions Charter as a reference implementation of their decision-ledger requirements, not the goal or universal dependency.

- VDS (Value-Directed System): contextual, advisory caregiving; observes behavior relative to explicit decisions and declared value; preserves ownership; does not optimize, execute, enforce or infer intent.
- VLS (Value Lineage System): preserves identity, scope, purpose, versioned evolution, coexistence, deprecation and sunset; structural rather than behavioral.
- Decision ledger: explicit commitments, legitimacy, scope, authority, history.
- Deployment/instability posture is cross-layer context, not another authority layer.
- Federation shares visibility while preserving autonomy and provenance. It does not transfer authority or require uniform behavior.
- The original archetypes remain conceptually implementation-independent. Charter-based VDS/VLS hosts are concrete compositions of the shared substrate libraries. The newer contemplated VLS coordination of VDS hosts must not merge the hosts' distinct semantic responsibilities.

Historical software anatomy and ethical origins: [Structural Compassion by Design](https://github.com/whitephoenixsoft/value-directed-systems/blob/main/vls/09-vds-vls-structural-compassion-by-design.md), [Against Structural Tyranny](https://github.com/whitephoenixsoft/value-directed-systems/blob/main/vds/02-against-tyranny-with-care.md), [VDS Core Invariants](https://github.com/whitephoenixsoft/value-directed-systems/blob/main/vds/04-vds-core-invariants.md), [VLS Core Invariants](https://github.com/whitephoenixsoft/value-directed-systems/blob/main/vls/02-vls-core-invariants.md), [VDS/VLS Layer Model](https://github.com/whitephoenixsoft/value-directed-systems/blob/main/vls/01-vds-vls-layer-model.md), [VDS versus traditional observability](https://github.com/whitephoenixsoft/value-directed-systems/blob/main/vds/13-vds-vs-traditional-observability.md).

Interpretation boundary: the concept of compassion for software is a design posture toward system integrity and its stakeholders, not a claim that software is sentient. Preserve the dignity and agency of human decision owners. Treat silence as valid and ambiguous; some historical wording suggests silence signals alignment, but current Charter explicitly rejects assuming alignment or agreement from absent evidence.

## 3. Architecture continuity

Historical VDS observation/care responsibilities were extracted into CCare and CSP; VLS structural graph and identity responsibilities into CSG and CIS; alignment computation into CAS; cross-domain reads into CQL; guidance into CGL. The Legitimacy Engine remains sole creator of legitimacy; Runtime orchestrates; CDS is non-legitimate investigation/simulation; Reconciliation Review bridges proposals into sessions; CRR preserves structural recontextualization and provenance; CCS is an immutable artifact protocol; Commit Store manages local durable availability; CRS is non-interpreting transport; CQL accesses rather than assigns meaning.

Independent computational foundations continue the same direction:

- Statekit: reusable runtime state-machine topology/validation. Avoid importing Charter semantics.
- VPE: verified, versioned process schema/law compilation, simulation and execution; a candidate mechanism for Runtime workflows, not a replacement for decision legitimacy.
- CQL: domain-neutral capability-driven query SDK; canonical JSON IL, DSL lowering, validation, bounded read-only dispatch and explicit outcomes. Domain ownership stays with hosts.
- Relationship graph research: generic relationship representation; host-defined functions and analysis. Keep CSG's declared DAG and CAS's possible general analytical graph distinct. Missing-relationship evidence can be investigated, never inserted as canonical truth implicitly.
- CAS mathematics: research before promoting formulas; uncertainty, observation process and evidence; multidimensional semantic condition and scope. Historical mathematics is candidate evidence, not approved defaults.
- Optional reference models provide baseline/pace context for introspection when a decision has a declared measurable expectation; do not turn them into enforcement or execution tracking.
- Incremental compilation reconstructs/validates declared structure; incremental computation can maintain derived condition. Both support provenance, efficiency, and determinism.

## 4. Deferred reconciliation register

Disposition for all entries: OPEN / DEFERRED. Priorities below are review suggestions, not commitments.

| ID | Issue | Evidence / next review |
|---|---|---|
| HAR-01 | Incomplete architectural ledger | Registry omits CSP/CGL; placeholder links, decisions and questions. Reconcile with substrate integration overview and actual module contracts. |
| HAR-02 | Stale implementation sequencing | Tracker and implementation plan do not reflect the recent Statekit → Legitimacy Engine → VPE → CQL SDK → Runtime/CLI → CCS/persistence strategy or standalone CQL. Revisit sequencing and dependencies when implementation resumes. |
| HAR-03 | Historical CAS mathematical and API contracts | Archive contains formula candidates (weights, confidence, drift, variance), Rust-domain structures, rebuild/incremental APIs and view catalog. Evaluate against research skill and current semantic/dynamics boundaries; do not adopt historical thresholds merely because formerly marked foundational. |
| HAR-04 | CIS/VLS ownership and identity evolution | VLS foundation describes mechanical versioning and lifecycle; reconcile with CIS ownership, scope redefinition/lineage breaks, host policy and VLS coordination of VDS. |
| HAR-05 | Naming/meaning migration | Reconcile CLL, CAE, VDS Directed/Driven, CAS semantic projection versus CCare input, historical version numbers V5/V6 and overloaded commit terminology. Distinguish human-facing check-ins/health from system signals. |
| HAR-06 | Cross-substrate exchange | Ledger says all cross-substrate exchange uses commits; distinguish durable exchange from CQL queries, ephemeral CSP feeds, and local composition. Do not weaken CCS/CRS trust boundaries. |
| HAR-07 | CGL integration | Promote only deliberately: update foundation, module boundaries and canonical naming for phase/tone contracts, markers, model adapter, guidance traces, standalone versus Charter-integrated use, and bounded read-only guidance. Reconcile historical guidance prohibition on recommended action with present opt-in suggestions. |
| HAR-08 | Decision-to-measurement bridge | Explicit observable, metric/feed binding, threshold/expectation semantics, CDS observation and optional baseline/reference model. Distinguish intent, telemetry, signal, condition, and proposed action; no implicit mapping or authority. |
| HAR-09 | CSG/relationship graph/CAS boundary | Evaluate graph representation and possible cycles/edge functions without conflating analytical hypotheses or inferred dependencies with admitted structural truth. |
| HAR-10 | Historical concepts and philosophical safeguards | Crosswalk decision health, supportability, silence, intentional pause, deployment windows, progress without required success, federation autonomy, structural compassion, deprecation without blame, experiments, irreversibility, VSM, and views. Keep original VDS/VLS archetype independence and provenance. |
| HAR-11 | Historical artifact disposition | For each important archived concept, classify preserved, renamed, extracted, superseded, research-only, unresolved, or explicitly retired. Do not rewrite archive or silently promote proposals. |
| HAR-12 | Commit model and persistence | Retain the distinctions between resolution (legitimacy unit), commit (durable envelope), local operational state, CCE export, storage, authority and review. Reconcile older storage/indexing and archival assumptions with runtime-first, host-pluggable persistence and lifecycle. |

## 5. Evidence and return procedure

- [CharterCore docs](https://github.com/whitephoenixsoft/CharterCore/tree/main/docs)
- [Archive](https://github.com/whitephoenixsoft/CharterCore/tree/main/docs/specs/archive)
- [Rearchitecture notes](https://github.com/whitephoenixsoft/CharterCore/blob/main/docs/specs/archive/rearch-notes.md)
- [Historical unified architecture](https://github.com/whitephoenixsoft/CharterCore/blob/main/docs/specs/archive/design/decisions/charter-layer-structure.md)
- [Architectural ledger](https://github.com/whitephoenixsoft/CharterCore/blob/main/docs/specs/charter-architectural-ledger.md)
- [Implementation tracking](https://github.com/whitephoenixsoft/CharterCore/blob/main/docs/specs/charter-implementation-tracking.md)
- [Substrate gap map](https://github.com/whitephoenixsoft/CharterCore/blob/main/docs/specs/charter-product/vds%2Bvls/substrate-gap-map.md)
- [Module boundaries](https://github.com/whitephoenixsoft/CharterCore/blob/main/docs/specs/charter-substrate/module-boundaries.md)
- [CAS research skill](https://github.com/whitephoenixsoft/CharterCore/blob/main/docs/specs/charter-substrate/cas/skills/SKILL.md)
- [Charter philosophy](https://github.com/whitephoenixsoft/CharterCore/blob/main/docs/specs/charter-product/cli-runtime/CHARTER_PHILOSOPHY.md)
- [Original independent VDS/VLS concepts](https://github.com/whitephoenixsoft/value-directed-systems)

Snapshot evidence: CharterCore main tree response 6dc503d8e572a00f983887f8a8532b6ee37c0c68; 283 docs files, 135 retrieved including 76 archive files (selective architecture review, not exhaustive line-by-line audit). VDS/VLS main tree response fcb456c74c3cacb5a73697eb4831aeb030d0a1bf; all 29 documentation files retrieved, relevant sections reviewed. Re-check current branches and dates at resumption.

When returning, first review and confirm this checkpoint with the user, then check current repository evidence and reconcile the historical sources. Preserve accepted decisions, distinguish historical proposals from current normative specifications, and explicitly identify uncertainty. No repository modifications were made during the review.

The user's main purpose is the compass: build mechanisms that enable understanding, dignity, agency, and care over time — not mechanisms that quietly turn alignment into control.
