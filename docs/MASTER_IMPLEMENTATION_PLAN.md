# MASTER IMPLEMENTATION PLAN
## Sovereign Musician OS / Cockpit Brain — "BackBone"

**Status:** Planning (plan mode)
**Source of truth:** `/home/user/BackBone/sovereign_musician_os_constitution V2.md` (2,190 lines)
**Scope:** Full constitutional implementation plan, not an MVP.
**Target OS (dev + operation):** Windows-first, portable.
**Storage:** D: drive / external drive-first. Zero C: drive sprawl.
**Licensing posture:** 100% open source, zero paid SaaS, zero proprietary lock-in.

---

## CONTEXT

This plan translates the *Sovereign Musician OS / Cockpit Brain Constitution V2* into an implementation-grade master plan for one disciplined build campaign. The repository at `/home/user/BackBone` currently contains only the constitution and a stub `README.md`; this is a greenfield architectural decision. The constitution (§I–§XLV, 50+ doctrines, 34+ object families, 16 backbone engines, 13 workflow families, 16+ UI projections) demands **one sovereign world engine**, not a bundle of apps. The architectural choices below are designed so that the final product shape exists on day one — staged activation, never staged architecture.

The constitution is the law. Where a choice is made, the governing doctrine is quoted inline so fidelity can be audited against §-numbers.

---

# SECTION 1 — EXECUTIVE INTERPRETATION

## 1.1 What this system fundamentally is

Doctrine anchor — §XLV Final North Star:
> "This software is a sovereign musical world engine designed to cultivate a more alive, capable, trusted, expressive, and artistically coherent musician by modeling not only the rig, sound, and performance system, but the full ecology of musical situations, relationships, attention, identity, growth, rehearsal, recording, embodiment, networked exchange, practical musician life, and shared meaning across an evolving artistic life."

Operationalized: BackBone is a **single persistent world process** — the Cockpit Twin — which every human-facing surface, every engine, every workflow, every AI companion, and every archival artifact reads from, writes to, or projects. It is an *instrument brain* in the literal sense: the musician's rig, body, room, sound, songs, rehearsals, takes, shows, experiments, memories, vocabularies, bands, and intelligence companions all live inside a single durable object graph with first-class relationships, truth-source metadata, and confidence.

## 1.2 What this system is not

From §XLIII Anti-Patterns: it must not collapse into "a tabbed super-app with disconnected modules," "a glorified trigger utility," "a DAW clone," "notation-software mimicry," "plugin-host chaos without sovereign identity," "AI theater without trustworthiness," or "a networked dependency that undermines local sovereignty."

BackBone is not:
- a DAW (it is the instrument's brain; DAWs are optional peers).
- a drum utility or trigger mapper (those are tiny slices of a full world model).
- a notation tool (structure is modeled musically, not graphically).
- an AI chat wrapper (AI is authoring/explanation/diagnosis, never live authority).
- a cloud service (cloud is optional and strictly subordinate).
- a multi-app suite (workflow families are projections, not apps).

## 1.3 Architectural invariants that must hold forever

1. **One Cockpit Twin, many projections.** There is exactly one canonical world; every pixel is a view on it (§II.2, §IV.1, §XXXVIII.1).
2. **Deterministic core / non-sovereign AI.** Live signal → sound → cue → scene paths are deterministic, inspectable, and AI-free (§XLII.3, §XXXV.1).
3. **Relationships are first-class entities** with their own IDs, history, confidence, and editability (§II.7, §VI.1).
4. **Every property carries truth metadata** (value, unit, source, confidence, scope, timestamp, validation, notes) (§IV.2).
5. **Trust/capability promotion ladder** gates every capability through Stage 0–5 before it may affect live behavior (§XXIX.4, §XXXV.6).
6. **Local-first, offline-capable, open-source-only, no paid deps** (§XLI.1, §II.47, §II.35).
7. **Portable project worlds** export/import with lossless fidelity including history (§XLI.2, §II.57).
8. **Graceful degradation** on absent sensors, disconnects, partial info, drive unplug (§XI.4, §XVIII.3).
9. **Scale invariance** from minimal e-kit to god-rig — the ontology never fractures (§II.5, §XL).
10. **Musician-in-situation is the root frame**, not "rig in isolation" (§II.38, §III.6).
11. **Reversible complexity** — every advanced layer collapses into usable musical language (§II.9).
12. **Character preservation** — the system must not optimize away soul (§II.22).

## 1.4 What architectural mistakes would betray the constitution

- A tabbed super-app where rehearse/record/practice each own their own schemas.
- Any engine holding its own canonical state (violating Cockpit Twin singularity).
- Any "live mode" that reads from AI output on the critical path.
- Any property stored as a raw value without truth metadata.
- Any capability that assumes a sensor must be present.
- Any hardcoded path to `C:\` or `%APPDATA%`.
- Any dependency on a paid API, SaaS, or proprietary SDK for core function.
- Any UI that cannot display confidence/rationale for an AI-produced claim.
- Any destructive edit that is not trivially reversible from a snapshot.
- Any workflow that cannot run offline.
- Any schema that conflates *identity*, *behavior*, and *role* (§VII).

## 1.5 What the final product must feel like

A single living cockpit the musician *inhabits*. Opening the app reveals one world in their chosen projection. Selecting any object descends into a nested focus reality that keeps cockpit, neighborhood, relational, signal, scene, historical, body, and collaboration context visible (§IV.4). Every property the user sees can be interrogated for its truth source and confidence. Every AI suggestion comes with rationale and reversibility. The system is calm under pressure, honest about uncertainty, musically literate, and responsive to the body. It scales from a laptop + a single pad to a sensor-rich embodied god-rig without any conceptual seam.

---

# SECTION 2 — CONSTITUTIONAL INVARIANTS

Each invariant is stated as a *hard* contract: name, source doctrine, why, what it forbids, what it requires in implementation, and how it will be tested. These drive Section 16 Ship Criteria.

## I-1 Sovereign Brain Invariant
- **Source:** §II.1 Sovereign Brain Doctrine — "no external system shall define the conceptual center, ownership model, or operating identity of the instrument."
- **Why:** The OS is the master authority; external tools/plugins/samples/cloud are subordinate.
- **Forbids:** any plugin host, DAW bridge, or cloud service defining the canonical identity of an object.
- **Requires:** every external entity is wrapped as a *Connectivity Link* or *Component reference* that points back to an internal sovereign ID.
- **Test:** delete all network access and every external plugin; the world still opens, plays, rehearses, records, and renders with full identity intact.

## I-2 Cockpit Twin Singularity Invariant
- **Source:** §II.2, §IV.1, §IV.6 — "Everything lives in one persistent world model."
- **Forbids:** any engine holding its own private authoritative state; any feature with its own separate database.
- **Requires:** exactly one Cockpit Twin store per Project World; every engine commits through a single transactional write layer.
- **Test:** integration test — mutate via Engine A, read via Engine B, observe the same value without any cross-engine sync code.

## I-3 Musician-First Invariant
- **Source:** §II.3, §II.25, §II.36, §II.38.
- **Forbids:** features justified solely by technical impressiveness.
- **Requires:** every feature carries a `musical_payoff_profile` (see §Section 6 schemas) referencing Complexity/Payoff Doctrine (§II.31).
- **Test:** feature registry CI check — any feature without a `musical_payoff_profile` fails build.

## I-4 Sound Ownership Invariant
- **Source:** §II.4, §XIII.1, §XIII.3.
- **Forbids:** sound identity being only metadata on a sample file.
- **Requires:** every instrument carries nine identity layers (physical, sensor, expressive, musical, sound, visual, recording, practice, game) as first-class fields.
- **Test:** load a sound from an external library; the system auto-creates a Sound Identity object and refuses to emit audio through an un-owned path.

## I-5 Workflow Unification Invariant
- **Source:** §II.6, §XXXIX.
- **Forbids:** workflow families implemented as separate apps with their own data models.
- **Requires:** all 13 workflow families (Build, Shape, Create, Learn, Practice, Rehearse, Record, Perform, Review, Teach, Play, Evolve, Exchange) are *projections* whose state lives in the Cockpit Twin.
- **Test:** capture a musical fragment in Practice; immediately retrieve it inside Create, Rehearse, and Record projections without import/export.

## I-6 Relationship-First Invariant
- **Source:** §II.7, §VI.1–VI.3.
- **Forbids:** relationships stored only as foreign keys.
- **Requires:** every relationship is a first-class entity with ID, type, participants, directionality, intensity, health, confidence, history, scene/song specificity, notes, recommendations.
- **Test:** query "why does ride cymbal crosstalk with floor tom in scene X" and get a single Relationship object with full history.

## I-7 Confidence/Honesty Invariant
- **Source:** §II.8, §XXXV.4.
- **Forbids:** displaying any inferred value as if measured.
- **Requires:** every renderable property is wrapped in a `TruthMeta` envelope; UI renders ambiguity when confidence < threshold.
- **Test:** unit test every projection with a mocked low-confidence value; assert visual confidence chrome appears.

## I-8 Reversible Complexity Invariant
- **Source:** §II.9.
- **Forbids:** UI states from which advanced settings cannot be collapsed back to a safe summary.
- **Requires:** every projection supports `collapse_to_summary()`; every advanced panel has a safe-summary twin.
- **Test:** automated UI walkthrough — every leaf view has a collapse action.

## I-9 Longitudinal Growth Invariant
- **Source:** §II.10, §XXXI.2, §XXXVI.
- **Forbids:** any ephemeral session state that disappears on close.
- **Requires:** every session produces an immutable session artifact in the memory palace; Career Timeline queries across all sessions.
- **Test:** six-month replay query: "show my groove stability evolution by rehearsal context" returns a traversable series.

## I-10 Musical Authorship Invariant
- **Source:** §II.11, §XXIII.
- **Forbids:** edits that erase authorship, rationale, or version lineage.
- **Requires:** every mutation is captured in an append-only event log with author + rationale + reversibility pointer.
- **Test:** rollback any edit from 30 days ago.

## I-11 Groove/Feel Intelligence Invariant
- **Source:** §II.12, §XIV.3.
- **Forbids:** reducing feel to BPM drift alone.
- **Requires:** the Musical Logic Engine reasons in musician language (pocket, push, drag, breath, swagger, float, weight, authority, stiffness, looseness).
- **Test:** a rehearsal analysis returns phrases in this vocabulary with rationale.

## I-12 Rehearsal/Recording/Performance Support Invariant
- **Source:** §II.14, §II.15, §XVI, §XVII, §XVIII.
- **Forbids:** rehearsal, recording, and performance sharing only a tempo clock.
- **Requires:** all three are engines with shared state, shared cue language, shared scene recall, and cross-linked memory.
- **Test:** rehearse a transition → run a recording take → play the show; each step re-uses the same Scene, Section, and Cue objects without copy.

## I-13 Body/Hearing Sustainability Invariant
- **Source:** §II.18, §XXI, §XXII.
- **Forbids:** analytics that ignore fatigue, strain, asymmetry, or hearing burden.
- **Requires:** fatigue/strain/ergonomic/hearing fields always present, even when zeroed by missing sensors.
- **Test:** degrade gracefully — with zero motion sensors, a conservative inferred fatigue estimate from playtime alone is still emitted with confidence metadata.

## I-14 Reduction Invariant
- **Source:** §II.20.
- **Forbids:** additive-only workflow.
- **Requires:** every authoring engine exposes a "simplify" operation that preserves musical intent; AI reduction agents propose removal as often as addition.
- **Test:** reduction score metric — per project, track count of removed-and-approved items vs added items.

## I-15 Intervention Wisdom Invariant
- **Source:** §II.23, §XXVII.3.
- **Forbids:** AI nagging during live or rehearsal-fragile states.
- **Requires:** the Safety/Trust Layer ships with an Attention/Intervention policy that suppresses AI outputs based on musical situation.
- **Test:** in Show Mode, no AI output appears unless explicitly invoked by the user or warranted by a Very-High-Trust alert.

## I-16 Local-First Sovereignty Invariant
- **Source:** §II.47, §XLI.1.
- **Forbids:** any feature requiring network to boot, authenticate, or operate.
- **Requires:** `network_required=false` on every core workflow; community features are clearly gated and optional.
- **Test:** boot + full daily-loop pass with network disabled.

## I-17 Minimal-to-God-Rig Scalability Invariant
- **Source:** §II.5, §XL.
- **Forbids:** features that assume specific hardware present.
- **Requires:** hardware capability discovery; every engine exposes a `capability_profile` that turns off UI affordances whose hardware is absent without breaking data.
- **Test:** the same Project World opens at Level 0 and Level 4 with no conversion.

## I-18 Deterministic Core Invariant
- **Source:** §XLII.3.
- **Forbids:** AI/ML code paths on the live hot loop (input → interpret → sound → cue → scene → output).
- **Requires:** a single hot-path binary (Rust) isolated from all intelligence orchestration; AI reads a read-only snapshot via channels.
- **Test:** disable the Intelligence Engine entirely; live path unaffected.

## I-19 Constitutional Integrity Invariant
- **Source:** §XLII.4.
- **Forbids:** any major feature merged without doctrine checklist.
- **Requires:** PR template with 58-doctrine checklist; CI job `doctrine-check` runs a static analyzer against doctrine tags in code.
- **Test:** merging a PR that fails doctrine-check is blocked.

## I-20 Portability Invariant
- **Source:** §II.57, §XLI.2.
- **Forbids:** absolute paths, machine-specific GUIDs, unversioned assets.
- **Requires:** every Project World is a self-contained directory that survives a drive letter change and a machine migration; content addressable storage for samples.
- **Test:** zip a project, unzip on another machine, open — byte-identical rendering.

---

# SECTION 3 — SYSTEM SHAPE / TOP-LEVEL ARCHITECTURE

The constitution names the Cockpit Twin as the canonical world (§IV.1) and forbids "a tabbed super-app with disconnected modules" (§XLIII). The top-level architecture is therefore a **single persistent world process** with layered topologies described below.

## 3.1 Canonical Runtime Topology

Three runtime rings rooted in one shared world:

```
                  ┌──────────────────────────────────────────┐
                  │        UI SHELL (Tauri + SolidJS)        │   ← projection layer
                  │  Projections / Overlays / Show Mode UI   │
                  └───────────────────┬──────────────────────┘
                                      │ IPC (typed commands / queries / events)
                  ┌───────────────────┴──────────────────────┐
                  │        RING B — Orchestration             │
                  │  (Rust, async, single-process, tokio)     │
                  │                                           │
                  │  Cockpit Twin Store (authoritative)       │
                  │  Engine Mesh (non-authoritative helpers)  │
                  │  Event Bus (durable, typed)               │
                  │  Safety/Trust Layer  |  Memory Palace      │
                  │  Projection API  |  Snapshot/Branching     │
                  └───────┬──────────────────────────┬─────────┘
             hot-path     │                          │ deferred / off-critical-path
                   ┌──────┴──────┐             ┌─────┴──────┐
                   │ RING A —    │             │ RING C —   │
                   │ DETERMIN-   │             │ INTELLI-   │
                   │ ISTIC CORE  │             │ GENCE /    │
                   │ (Rust, RT)  │             │ ANALYSIS   │
                   │             │             │ (Python/   │
                   │ Input→      │             │  Rust ML)  │
                   │ Interpret→  │             │            │
                   │ Sound→Cue→  │             │ LLM orch.  │
                   │ Scene→Out   │             │ Analytics  │
                   └─────────────┘             └────────────┘
```

- **Ring A — Deterministic Core.** A Rust real-time process (single binary `backbone-core`) owning the hot loop: input → interpretation → sound → cue → scene → output. Lock-free ring buffers. No allocation on hot path. Mandated by §XLII.3: "Core signal, state, sound, and safety paths must remain deterministic and inspectable." Ring A never reads from Ring C.
- **Ring B — Orchestration.** The long-running application process. Hosts the Cockpit Twin Store, the Engine Mesh, the Event Bus, the Safety/Trust Layer, the Memory Palace, the Snapshot/Branching service, and the Projection API. Written in Rust using tokio. Ring B owns all persistence.
- **Ring C — Intelligence/Analysis.** Intelligence companions, analytics batch jobs, rehearsal coach, recording coach, practice planner, etc. May use Python microservices (for ML tooling), local LLM runners, embeddings, and offline analyses. Ring C reads Ring B's snapshot via a read-only API and posts back `Insight` / `Suggestion` / `Experiment` objects through an authenticated, rate-limited command channel that is *always subordinate* to the Safety/Trust Layer. Mandated by §XXXV.1: "AI is not a gimmick and not the primary real-time authority."

### 3.1.1 Runtime authorities

| Layer | Authority |
|---|---|
| Cockpit Twin Store (Ring B) | Sole persistence authority |
| Ring A hot loop | Sole live-signal/live-sound authority |
| Safety/Trust Layer | Sole arbiter of capability promotion & trust thresholds |
| Engine Mesh | Non-authoritative domain helpers; may propose, never mutate directly |
| Ring C Intelligence | Non-authoritative; produces `Insight` + `AgentJob` envelopes only |
| UI Shell | Non-authoritative view; all edits go through Projection API → Command Bus |

### 3.1.2 What is immediate / eventual / deterministic

- **Deterministic, sub-millisecond (Ring A):** input ingestion, interpretation, sound emission, scene activation, cue firing, safety fallback, panic stop.
- **Immediate (Ring B, sub-100ms):** world mutations, projection queries, UI feedback, snapshotting, event bus fan-out.
- **Near-live (Ring B, sub-second):** rehearsal notes, take annotations, relationship updates.
- **Eventual (Ring C, offline/batch):** analytics artifacts, insights, arrangement proposals, take comparisons, practice plans, experiment evaluation.

## 3.2 Canonical Data Topology

```
Project World (file-backed directory)
├── world.db               — SQLite (authoritative relational twin)
├── events/                — append-only event log (CBOR, chunked)
├── snapshots/             — ZSTD-compressed world snapshots + branches
├── samples/               — content-addressed sample store (blake3)
├── takes/                 — recorded audio/MIDI/event takes
├── indexes/               — tantivy full-text + FAISS / usearch vectors
├── models/                — local model artifacts (gguf, ggml, onnx)
├── exports/               — portable pack outputs
└── manifest.json          — portability manifest (schema version, capability)
```

One Project World = one self-contained, portable, durable reality. The Cockpit Twin Store is the union of `world.db` + `events/` + `snapshots/`. The store is an *event-sourced* database: `world.db` is a materialized projection built deterministically from `events/`; `snapshots/` allows fast branching.

Governing doctrines: §IV.3 World Persistence, §XXIX.2 World Branching, §XLI.2 Portability, §II.57 World Publishing and Inheritance.

## 3.3 Canonical Storage Topology

All storage is **D-drive first**. See Section 9 for exact filesystem layout. Two tiers:
- **Hot tier:** the active Project World on the working drive (D: or another external). Memory-mapped SQLite, page cache tuned for low latency.
- **Cold tier:** archive mirrors on a second drive or NAS, with content-addressed dedup.

## 3.4 Canonical UI Projection Topology

From §XXXVIII.1: "The UI is one world with many intelligent projections." Projections are not pages — they are *lenses*. Every projection reads the same Twin via the Projection API and emits `UiIntent` commands back. Object Focus Mode (§IV.4, §XXXVIII.4) is a recursive operation on any projection: selecting an object wraps the current view in a nested focus reality while preserving its ambient context.

The 16 canonical projection families (§XXXVIII.2) are implemented as composable components, not separate apps. See §Section 8.

## 3.5 Canonical Intelligence Topology

Ring C is organized as a small set of **Machine Companions** (§II.56, §XXXV.7): Groove, Rehearsal, Recording, Sound Curator, Listening, Sustainability, World Builder, Rig-Lab Conversion. Each is a bounded agent with a declared scope, an allowed-input envelope, a required-output schema, and a trust tier. A single Intelligence Orchestrator in Ring B routes `AgentJob` requests to companions, enforces caching/coalescing, and attaches `Rationale` envelopes to every output.

Governing doctrines: §XXXV.1, §XXXV.4 Confidence and Rationale, §XXXV.6 Trust Thresholds.

## 3.6 Canonical Hardware I/O Topology

A single **Unified Input Engine** sits at Ring A's edge, normalizing MIDI / OSC / HID / serial / eDRUMin / IMU / ToF / wearable / camera / audio-derived streams (§XI.1–XI.2) into a canonical `RawSignal` stream. Each hardware device is modeled as a `ConnectivityLink` + one or more `Sensor` objects with semantic identity (§XI.3). When a family is missing, the engine emits `absent` markers and the world remains coherent (§XI.4 Graceful Absence).

Output side: audio buses (ASIO / WASAPI via cpal/CPAL), MIDI out, OSC out, DMX/Art-Net (optional), network (websocket/OSC to other stations), file (render/print takes). All outputs are gated by the Safety/Trust Layer in Show Mode.

## 3.7 Canonical Safety/Trust Topology

The Safety/Trust Layer is a **cross-cutting service** in Ring B with hooks in Ring A. It owns:
- the capability promotion ladder (Stage 0–5, §XXIX.4);
- the trust threshold matrix (§XXXV.6);
- fallback scene state + neutral state + panic stop (§XVIII.3);
- the suggestion suppression policy (§II.23, §XXVII.3);
- the snapshot rollback service;
- the sensor quarantine service.

No mutation to Ring A configuration may bypass it. No AI command may touch live state without its approval.

---

# SECTION 4 — ENGINE MAP

Each of the 16 engines defined by §XLII.2 is a Rust module in the `backbone-engines` workspace (Ring B, except Ring A for deterministic slices), exposing a typed command/query/event contract. Engines are **non-authoritative helpers** except where explicitly noted — the Cockpit Twin Store is the sole persistence authority.

Legend:
- **Criticality:** LIVE (Ring A), NEAR-LIVE (Ring B hot), BATCH (Ring B cold), OFFLINE (Ring C).

## 4.1 Cockpit Twin Engine  — criticality: NEAR-LIVE (persistence authority)
- **Purpose:** owns the world. Materializes the Twin from events, serves snapshots, routes all mutations.
- **Owned responsibilities:** entity store, relationship store, event log, snapshot/branch service, truth-metadata enforcement, referential integrity.
- **Non-responsibilities:** signal processing, audio, UI.
- **Inputs:** mutation commands from all engines and the UI.
- **Outputs:** typed events on the Event Bus; projection snapshots.
- **State owned:** the entire world graph.
- **State read but not owned:** none.
- **Public contract:** see §Section 7.1.
- **Failure modes:** disk unmount, write failure, schema migration stall.
- **Degradation:** read-only mode on write failure; auto-rollback on corruption.

## 4.2 Unified Input Engine  — criticality: LIVE
- **Purpose:** ingest, normalize, and semantically label every external input stream (§XI).
- **Owned:** device discovery, protocol adapters (MIDI, OSC, HID, serial, WASAPI, camera, IMU), semantic binding to `Sensor` entities, capability discovery.
- **Non-responsibilities:** interpretation, musical meaning, sound.
- **Inputs:** OS device handles, hot-plug events, configuration from Cockpit Twin.
- **Outputs:** `RawSignal` frames (with source + timestamp + truth meta) on a lock-free ring buffer to the Signal Engine.
- **Failure modes:** disconnect (→ quarantine), protocol corruption, latency spikes.
- **Degradation:** absent families emit a zeroed "unknown" signal so downstream logic never crashes (§XI.4).

## 4.3 Signal / Interpretation Engine  — criticality: LIVE
- **Purpose:** transform raw signals into conditioned/derived/interpreted events and behaviors (§XII).
- **Owned:** threshold/smoothing/hysteresis/normalization/curves, sensor fusion, behavior recognition (strike, choke, hover, gesture, etc.), intent hypotheses with confidence.
- **Reads:** current scene/section context for scene-aware interpretation.
- **Outputs:** `Behavior` + `InterpretedEvent` streams to the Sound World and Scene Engine, with `TruthMeta`.
- **Non-responsibilities:** sound generation, scene mutation.
- **Failure modes:** ambiguous signals, contradictory fusion. → emit `AmbiguityFlag` (§XII.2).

## 4.4 Sound World Engine  — criticality: LIVE
- **Purpose:** own sound identity and produce audio (§XIII).
- **Owned:** sample hosting, kit construction, articulation/velocity/RR, choke logic, envelopes, filters, FX, macro modulation, sound transforms, live-safe routing.
- **Non-responsibilities:** scene logic, musical reasoning.
- **Inputs:** behavior stream from Signal Engine, scene state from Scene Engine, parameter changes from Cockpit Twin.
- **Outputs:** audio buses; sound state events.
- **Failure modes:** sample load failure → automatic fallback to neutral sound; disk disconnect → cached in-memory operation.

## 4.5 Musical Logic Engine  — criticality: NEAR-LIVE (reasoning), BATCH (reflection)
- **Purpose:** think musically (§XIV). Maintain groove/feel/arrangement reasoning.
- **Owned:** groove/feel language state (pocket, push, drag, breath, swagger), phrase-arc trackers, dynamic contour, section-role inference, transition quality scores.
- **Non-responsibilities:** audio, raw signal.
- **Inputs:** behaviors, scene/section, song structure.
- **Outputs:** `MusicalState` snapshots (read-only to Ring A), `Insight` objects to the Memory Palace.
- **Degradation:** with partial info, produces lower-confidence `MusicalState` (§II.8).

## 4.6 Scene / Transform / Show Engine  — criticality: LIVE
- **Purpose:** own scene activation, transform layering, and Show Mode (§V.14–V.15, §XVIII).
- **Owned:** active scene ID, transform stack, show mode state, fallback scenes, neutral state, panic stop.
- **Non-responsibilities:** sound generation.
- **Inputs:** cue events, user commands, Safety/Trust Layer approvals.
- **Outputs:** scene changes, transform apply/remove events.
- **Failure modes:** corrupted scene → fallback to last-known-good + alert; ambiguous cue → neutral state.

## 4.7 Recording Engine  — criticality: NEAR-LIVE + BATCH
- **Purpose:** capture, label, compare, and reason about takes (§XVI).
- **Owned:** take capture (audio + MIDI + behavior + scene + sensor streams), punch workflow, take annotation, comparison.
- **Non-responsibilities:** sound generation; live scene control.
- **Inputs:** streams from Sound World, Signal Engine, Scene Engine; rehearsal context.
- **Outputs:** `Take` entities in the Twin; `TakeComparison` analytics artifacts; recording-coach prompts to Intelligence layer.
- **Failure modes:** disk full → degrade to metadata-only capture + user alert.

## 4.8 Rehearsal Director Engine  — criticality: NEAR-LIVE
- **Purpose:** actively direct group rehearsal (§XVII).
- **Owned:** setlist sequencing state, section jump/restart, loop state, cue distribution, repeated-successful-reps tracking, show-readiness tracking, shared band memory hooks.
- **Inputs:** setlist, current song/section, cue events, Musical Logic analysis, band shared memory.
- **Outputs:** rehearsal notes, weak-spot flags, rehearsal-coach prompts.

## 4.9 Practice / Coaching Engine  — criticality: NEAR-LIVE + BATCH
- **Purpose:** drive drills, adaptive practice plans, skill training (§XIX).
- **Owned:** drill library, practice plan state, progress trackers, role-training mode state.
- **Inputs:** current weaknesses, growth history, repertoire needs, hardware richness, motivation/fatigue state.
- **Outputs:** drill sequences, progress artifacts, coach prompts.

## 4.10 Game Engine  — criticality: NEAR-LIVE
- **Purpose:** lane-based play, challenges, cockpit-aware targets (§XX).
- **Owned:** game session state, score/progression, challenge/constraint engine.
- **Inputs:** behaviors, song + section, chosen constraints.
- **Outputs:** game artifacts, score history.

## 4.11 Analytics / Reflection Engine  — criticality: BATCH
- **Purpose:** produce analytics artifacts and reflection (§XXXVII).
- **Owned:** heatmaps, groove summaries, take comparisons, confidence charts, fatigue traces, cue success reports, complexity/payoff reports.
- **Non-responsibilities:** live path; authoring.
- **Inputs:** event log, takes, rehearsal history, sensor streams.
- **Outputs:** `AnalyticsArtifact` entities.

## 4.12 Intelligence / Authoring Engine  — criticality: OFFLINE/BATCH (never live authority)
- **Purpose:** the fabric through which LLMs/ML assist authoring, diagnosis, coaching, arrangement, and reflection (§XXXV).
- **Owned:** Agent Orchestrator, companion registry, prompt assembly, cache, rationale attachment, trust gating.
- **Non-responsibilities:** any live runtime authority.
- **Inputs:** `AgentJob` envelopes, Twin snapshots (read-only), prior insights.
- **Outputs:** `Insight`, `Suggestion`, `Rationale`, `Explanation`, `AgentJobResult` — all gated by the Safety/Trust Layer.

## 4.13 Memory / Project World Engine  — criticality: NEAR-LIVE
- **Purpose:** own the memory palace and project worlds (§XXXVI, §XXVIII).
- **Owned:** memory artifact indexing, retrieval (text + vector + musical + spatial + emotional + temporal facets), project world lifecycle (create/branch/publish/inherit).
- **Inputs:** events, takes, fragments, experiments, insights.
- **Outputs:** memory retrieval results, project world exports.

## 4.14 Connectivity / Exchange Engine  — criticality: NEAR-LIVE (exchange), OFFLINE (sync)
- **Purpose:** own the connectivity graph and knowledge exchange (§XI.5, §XXXII).
- **Owned:** `ConnectivityLink` state, pack import/export, live link handshake, sharing strata enforcement (§II.51), P2P/federated sync where enabled.
- **Non-responsibilities:** live audio, live scene.

## 4.15 UX Projection Layer  — criticality: NEAR-LIVE
- **Purpose:** render the 16 canonical projection families and overlays (§XXXVIII).
- **Owned:** projection state, overlay composition, Object Focus Mode stack, multi-scale zoom, show-mode visual chrome, confidence chrome, truth representation.
- **Non-responsibilities:** authority; all edits route back via commands.
- **Location:** UI Shell (Tauri + SolidJS) communicating to Ring B via typed IPC.

## 4.16 Safety / Trust Layer  — criticality: LIVE (cross-cutting)
- **Purpose:** the arbiter of capability promotion, trust thresholds, fallback, quarantine, and rollback (§XXIX.4, §XXXV.6, §XVIII.3).
- **Owned:** capability ladder state, trust matrix, fallback scenes, panic stop, quarantine list, snapshot rollback, suggestion suppression policy, irreversibility protections.
- **Non-responsibilities:** none deferrable. Always present.
- **Hooks:** every engine's command path passes through a `SafetyCheck` barrier. Ring A has an inline fast-path check.

---

# SECTION 5 — CORE ONTOLOGY AND DATA MODEL

## 5.1 Ontology layering

The Cockpit Twin's data model is layered to separate concerns:

| Layer | Responsibility | Example |
|---|---|---|
| Identity | Who/what something IS — name, UUID, lineage, variant-of, tags | Instrument "Main Snare" |
| Behavior | What it DOES — signal interpretation, sound emission, scene role | "Strike zone 1 → snare hit articulation A" |
| Role | What it IS BEING in a situation — song role, section role, rehearsal function | "Backbeat anchor in verse" |
| Relationship | How entities relate — crosstalk, dependency, blend, rivalry | "Snare bleeds into overhead mic in loud scenes" |
| State | Current condition — scene-active values, health, fatigue, confidence | "Currently in Scene 'Verse 1', confidence 0.92" |
| History | Past trajectory — event log, snapshots, growth arcs | "Snare tuning history across 47 sessions" |

Governing doctrine — §VII Identity/Behavior/Role separation: "Every entity must cleanly separate its identity (what it IS), its behavior (what it DOES), and its role (what it IS BEING in a given situation)."

## 5.2 The 34 entity families

From §V.1, every entity in the world is one of these families. All share `EntityIdentity` and are stored in the Cockpit Twin Store.

| # | Family | §Ref | Ring | Summary |
|---|---|---|---|---|
| 1 | Station | §V.2 | B | The instrument as a whole — the cockpit |
| 2 | Performer | §V.3 | B | The musician (body, hearing, fatigue, growth) |
| 3 | Environment | §V.4 | B | Room, stage, studio — acoustic + spatial |
| 4 | Instrument | §V.5 | B | A playable voice (drum, cymbal, pad, key) |
| 5 | Component | §V.6 | B | Physical/virtual sub-part (head, shell, stand, cable) |
| 6 | Sensor | §V.7 | A/B | Piezo, FSR, IMU, camera, mic — input transducer |
| 7 | Placement | §V.8 | B | Where a sensor sits on an instrument/body |
| 8 | Signal | §V.9 | A | Raw or conditioned data stream |
| 9 | Behavior | §V.10 | A | Recognized musical action (strike, choke, ghost) |
| 10 | Mapping | §V.11 | A/B | Signal/behavior → sound/scene/parameter binding |
| 11 | Sound | §V.12 | A | Sample set + articulation + FX chain |
| 12 | Kit | §V.13 | B | Collection of sounds assigned to instruments |
| 13 | Scene | §V.14 | A/B | Snapshot of all parameters for a musical moment |
| 14 | Transform Layer | §V.15 | A/B | Stackable delta on top of a scene |
| 15 | Cue | §V.15b | A | Trigger that activates a scene/transform |
| 16 | Song | §V.16 | B | Tempo, meter, structure, feel, cue system |
| 17 | Section | §V.17 | B | Part of a song (verse, chorus, bridge, fill) |
| 18 | Setlist | §V.18 | B | Ordered song sequence for rehearsal/show |
| 19 | Arrangement | §V.19 | B | Drum-part arrangement with voicings |
| 20 | Rehearsal Session | §V.20 | B | A bounded rehearsal with notes + takes |
| 21 | Take | §V.21 | B | A captured performance segment |
| 22 | Practice Plan | §V.22 | B | Adaptive drill/training schedule |
| 23 | Drill | §V.23 | B | Single practice exercise with targets |
| 24 | Game Session | §V.24 | B | Gamified play session with scoring |
| 25 | Experiment | §V.25 | B | A/B test or exploratory branch |
| 26 | Musical Fragment | §V.26 | B | Reusable musical idea (lick, groove, fill) |
| 27 | Vocabulary Entry | §V.27 | B | Named element in musician's personal vocabulary |
| 28 | Connectivity Link | §V.28 | B | Connection to external system (DAW, plugin, OSC peer) |
| 29 | Collaboration Link | §V.29 | B | Shared session with another musician/station |
| 30 | Analytics Artifact | §V.30 | B | Produced report/chart/heatmap |
| 31 | Memory Artifact | §V.31 | B | Indexed memory in the memory palace |
| 32 | Insight | §V.32 | C→B | AI-produced observation with rationale |
| 33 | Relationship | §VI | B | First-class link between any two entities |
| 34 | Project World | §XXVIII | B | Self-contained portable world |

## 5.3 Truth metadata — the TruthMeta envelope

From §IV.2: "Every property the system can render, display, explain, or act upon carries truth metadata." This is the single most pervasive design constraint.

Every renderable field is wrapped in `TruthMeta<T>` which carries:
- `value: T` — the datum itself.
- `unit?: string` — physical or musical unit.
- `source: TruthSource` — how the value was obtained (MEASURED, INFERRED, USER_DECLARED, AI_SUGGESTED, DEFAULT, IMPORTED, INHERITED).
- `confidence: Confidence` — 0.0–1.0 float + label (VERY_HIGH / HIGH / MEDIUM / LOW / UNKNOWN).
- `scope: Scope` — where this value is authoritative.
- `persistence: Persistence` — DURABLE, SESSION, EPHEMERAL, LIVE_ONLY.
- `measured_at?: Instant` — when the value was captured.
- `valid_until?: Instant` — expiry for ephemeral values.
- `validation: ValidationStatus` — VALID, WARNING, ERROR, UNCHECKED.
- `notes?: string` — human-readable annotation.

The UI renders confidence visually: high-confidence values are solid; low-confidence values show uncertainty chrome (dashed borders, muted colors, "?" markers). AI-sourced values always show a rationale link.

## 5.4 Confidence model

Confidence is not just a float. It is a structured type:

```
Confidence = {
  value: f64,          // 0.0–1.0
  label: "VERY_HIGH" | "HIGH" | "MEDIUM" | "LOW" | "UNKNOWN",
  source_chain: TruthSource[],   // provenance trail
  last_validated: Instant,
  decay_policy?: DecayPolicy,    // confidence decays over time if not re-validated
}
```

Label thresholds: VERY_HIGH ≥ 0.95, HIGH ≥ 0.80, MEDIUM ≥ 0.50, LOW ≥ 0.20, UNKNOWN < 0.20.

Decay policies allow confidence to degrade if a value hasn't been re-measured or re-confirmed within a time window. This prevents stale inferred values from silently becoming trusted.

## 5.5 Scope hierarchy

Values are scoped to a level in the scope hierarchy. A value at a narrower scope overrides a broader one:

```
GLOBAL ▷ PROJECT ▷ WORLD ▷ STATION ▷ SCENE ▷ SONG ▷ SECTION ▷ SITUATION ▷ SESSION ▷ LIVE_ONLY
```

Example: a snare tuning might be `STATION`-scoped (applies everywhere) but a specific reverb send might be `SCENE`-scoped (only in "Verse 1"). A temporary experiment might be `SESSION`-scoped.

## 5.6 Temporal model and versioning

The Cockpit Twin is event-sourced:
- Every mutation is an `Event` appended to an immutable log.
- `world.db` is a materialized view rebuilt from events.
- Snapshots allow fast startup without full replay.
- Branching creates divergent timelines for experiments (§XXIX.2).

Events carry: `event_id`, `timestamp`, `author` (user/engine/ai), `entity_ref`, `mutation_kind`, `before_hash`, `after_hash`, `rationale`, `reversibility_pointer`.

This gives full undo/redo, audit trail, longitudinal queries ("show how my snare tuning evolved over 6 months"), and safe experimentation.

## 5.7 Portability contract

Every Project World is a self-contained directory (§XLI.2). Rules:
- No absolute paths. All references are relative to world root.
- Samples are content-addressed (blake3 hash). Deduplication across worlds is automatic.
- `manifest.json` declares schema version, capability level, and content inventory.
- A world can be zipped, moved to another machine, unzipped, and opened with byte-identical behavior.
- Drive letter changes, OS migrations, and path renames are transparent.

---


# SECTION 6 — EXACT SCHEMAS

All schemas use TypeScript-like notation. Each maps 1:1 to a Rust struct via `serde`. Types are grouped into six families (6A–6F). Cross-references use `Ref<"EntityFamily">` typed foreign keys.

## 6A. Foundation metadata schemas

**Basis:** §IV.2 Truth Metadata, §IV.3 World Persistence, §XXIX.4 Capability Promotion, §XXXV.6 Trust Thresholds, §XLI.2 Portability, §XI.4 Graceful Absence, §II.8 Confidence/Honesty.

All schemas below use TypeScript-like notation. Each maps 1:1 to a Rust struct via `serde`.

```ts
// --- Foundational scalar types -----------------------------------------------

type Uuid = string;                        // UUIDv7 (time-sortable)
type Blake3 = string;                      // 32-byte hex digest
type Instant = number;                     // Unix epoch ms (i64 in Rust)
type Duration = number;                    // milliseconds (u64)
type Ref<T extends string> = Uuid;         // typed foreign key
type Id<T extends string> = Uuid;          // typed primary key
type EntityRef = { family: EntityFamily; id: Uuid };

type EntityFamily =
  | "Station" | "Performer" | "Environment" | "Instrument" | "Component"
  | "Sensor" | "Placement" | "Signal" | "Behavior" | "Mapping"
  | "Sound" | "Kit" | "Scene" | "TransformLayer" | "Cue"
  | "Song" | "Section" | "Setlist" | "Arrangement"
  | "RehearsalSession" | "Take" | "PracticePlan" | "Drill"
  | "GameSession" | "Experiment" | "MusicalFragment" | "VocabularyEntry"
  | "ConnectivityLink" | "CollaborationLink"
  | "AnalyticsArtifact" | "MemoryArtifact" | "Insight"
  | "Relationship" | "ProjectWorld";

// --- Truth metadata envelope (§IV.2) -----------------------------------------

type TruthSource =
  | "MEASURED" | "INFERRED" | "USER_DECLARED" | "AI_SUGGESTED"
  | "DEFAULT" | "IMPORTED" | "INHERITED" | "COMPUTED" | "SENSOR_FUSED";

type Scope =
  | "GLOBAL" | "PROJECT" | "WORLD" | "STATION" | "SCENE"
  | "SONG" | "SECTION" | "SITUATION" | "SESSION" | "LIVE_ONLY";

type Persistence = "DURABLE" | "SESSION" | "EPHEMERAL" | "LIVE_ONLY";

type ValidationStatus = "VALID" | "WARNING" | "ERROR" | "UNCHECKED";

type DecayPolicy = {
  half_life_ms: Duration;
  floor: number;               // confidence never decays below this
  last_refreshed: Instant;
};

type TruthMeta<T> = {
  value: T;
  unit?: string;
  source: TruthSource;
  confidence: Confidence;
  scope: Scope;
  persistence: Persistence;
  measured_at?: Instant;
  valid_until?: Instant;
  validation: ValidationStatus;
  notes?: string;
};

// --- Confidence (§II.8) ------------------------------------------------------

type ConfidenceLabel = "VERY_HIGH" | "HIGH" | "MEDIUM" | "LOW" | "UNKNOWN";

type Confidence = {
  value: number;                // 0.0–1.0
  label: ConfidenceLabel;       // VERY_HIGH ≥ 0.95, HIGH ≥ 0.80, MEDIUM ≥ 0.50, LOW ≥ 0.20
  source_chain: TruthSource[];
  last_validated: Instant;
  decay_policy?: DecayPolicy;
};

// --- Health metadata ---------------------------------------------------------

type HealthMeta = {
  status: "HEALTHY" | "DEGRADED" | "ERROR" | "UNKNOWN" | "QUARANTINED";
  issues: HealthIssue[];
  last_checked: Instant;
};

type HealthIssue = {
  code: string;
  severity: "INFO" | "WARNING" | "ERROR" | "CRITICAL";
  message: string;
  detected_at: Instant;
  auto_recoverable: boolean;
};

// --- Capability promotion (§XXIX.4) ------------------------------------------

type PromotionStage =
  | "STAGE_0_DRAFT"
  | "STAGE_1_VALIDATED"
  | "STAGE_2_REHEARSAL_SAFE"
  | "STAGE_3_RECORDING_SAFE"
  | "STAGE_4_SHOW_SAFE"
  | "STAGE_5_LOCKED";

type PromotionRecord = {
  from_stage: PromotionStage;
  to_stage: PromotionStage;
  promoted_at: Instant;
  promoted_by: "USER" | "ENGINE" | "SAFETY_LAYER";
  rationale: string;
  rollback_snapshot?: Ref<"Snapshot">;
};

// --- Trust thresholds (§XXXV.6) -----------------------------------------------

type TrustTier = "LOW" | "MEDIUM" | "HIGH" | "VERY_HIGH";

type TrustThreshold = {
  action_category: string;
  required_tier: TrustTier;
  required_confidence: number;
  requires_user_confirmation: boolean;
  allowed_in_show_mode: boolean;
};

// --- Hardware / capability profile (§XL, §XI.4) ------------------------------

type HardwareFamily =
  | "MIDI" | "OSC" | "HID" | "SERIAL" | "AUDIO_IN" | "AUDIO_OUT"
  | "IMU" | "TOF" | "FSR" | "PIEZO" | "CAMERA" | "WEARABLE"
  | "EDRUMIN" | "DMX" | "NETWORK";

type HardwareProfile = {
  present_families: HardwareFamily[];
  absent_families: HardwareFamily[];
  capability_level: 0 | 1 | 2 | 3 | 4;        // §XL minimal → god-rig
  last_discovered: Instant;
};

type CapabilityProfile = {
  hardware: HardwareProfile;
  features_enabled: string[];
  features_degraded: { feature: string; reason: string; fallback: string }[];
  features_unavailable: { feature: string; required_hardware: HardwareFamily[] }[];
};

// --- Portability manifest (§XLI.2) -------------------------------------------

type PortabilityManifest = {
  schema_version: string;       // semver
  backbone_version: string;
  created_at: Instant;
  last_modified: Instant;
  capability_level: number;
  content_inventory: {
    entity_count: number;
    event_count: number;
    sample_count: number;
    sample_bytes: number;
    take_count: number;
    take_bytes: number;
    snapshot_count: number;
  };
  integrity_hash: Blake3;       // hash of world.db + events
};

// --- Snapshot manifest -------------------------------------------------------

type SnapshotManifest = {
  id: Id<"Snapshot">;
  created_at: Instant;
  parent_snapshot?: Ref<"Snapshot">;
  branch_name?: string;
  event_cursor: number;         // event log position this snapshot represents
  world_hash: Blake3;
  compressed_size_bytes: number;
  label?: string;
};

// --- Time window -------------------------------------------------------------

type TimeWindow = {
  start: Instant;
  end: Instant;
  duration_ms: Duration;
};

// --- Entity identity (shared by all 34 families) -----------------------------

type EntityIdentity = {
  id: Uuid;
  family: EntityFamily;
  name: TruthMeta<string>;
  display_name?: string;
  tags: TruthMeta<string[]>;
  created_at: Instant;
  updated_at: Instant;
  created_by: "USER" | "ENGINE" | "INTELLIGENCE" | "IMPORT";
  version: number;              // optimistic concurrency
  variant_of?: Uuid;            // lineage pointer
  notes: TruthMeta<string>;
  promotion_stage: PromotionStage;
};
```

---

## 6B. Core world/entity schemas

**Basis:** §V.2 Station, §V.3 Performer, §V.4 Environment, §V.5 Instrument, §V.6 Component, §V.7 Sensor, §V.8 Placement, §III.6 Musician-in-Situation, §XIII Sound Identity Layers, §XXI Body, §XXII Hearing, §XI.4 Graceful Absence.

```ts
// --- Station (§V.2) — the instrument as a whole cockpit ----------------------

type Station = {
  identity: EntityIdentity & { id: Id<"Station"> };
  performer_ref: Ref<"Performer">;
  environment_ref?: Ref<"Environment">;
  instruments: Ref<"Instrument">[];
  connectivity_links: Ref<"ConnectivityLink">[];
  hardware_profile: TruthMeta<HardwareProfile>;
  capability_profile: CapabilityProfile;
  active_kit_ref?: Ref<"Kit">;
  active_scene_ref?: Ref<"Scene">;
  active_song_ref?: Ref<"Song">;
  active_section_ref?: Ref<"Section">;
  mode: StationMode;
  default_fallback_scene_ref: Ref<"Scene">;
  neutral_scene_ref: Ref<"Scene">;
  show_mode_config?: ShowModeConfig;
  health: HealthMeta;
};

type StationMode =
  | "BUILD" | "SHAPE" | "CREATE" | "LEARN" | "PRACTICE"
  | "REHEARSE" | "RECORD" | "PERFORM" | "REVIEW" | "TEACH"
  | "PLAY" | "EVOLVE" | "EXCHANGE";

type ShowModeConfig = {
  locked: boolean;
  fallback_scene_ref: Ref<"Scene">;
  panic_stop_enabled: boolean;
  allowed_live_edits: string[];
  pre_show_checklist: { item: string; checked: boolean; checked_at?: Instant }[];
};

// --- Performer (§V.3, §XXI, §XXII) ------------------------------------------

type Performer = {
  identity: EntityIdentity & { id: Id<"Performer"> };
  handedness: TruthMeta<"LEFT" | "RIGHT" | "AMBIDEXTROUS">;
  body_model: BodyModel;
  hearing_profile: HearingProfile;
  fatigue_state: TruthMeta<FatigueState>;
  growth_arc: GrowthArc;
  musical_identity: TruthMeta<{
    genres: string[];
    influences: string[];
    primary_instrument_family: string;
    years_playing: number;
    self_description?: string;
  }>;
  health: HealthMeta;
};

type BodyModel = {
  limb_reach: TruthMeta<{ left_arm_cm: number; right_arm_cm: number; left_leg_cm: number; right_leg_cm: number }>;
  seating_height_cm?: TruthMeta<number>;
  ergonomic_constraints: TruthMeta<string[]>;
  motion_sensor_refs: Ref<"Sensor">[];
  asymmetry_notes: TruthMeta<string>;
};

type HearingProfile = {
  baseline_audiogram?: TruthMeta<{ freq_hz: number; threshold_db: number }[]>;
  tinnitus_risk: TruthMeta<"LOW" | "MEDIUM" | "HIGH" | "UNKNOWN">;
  cumulative_exposure_minutes: TruthMeta<number>;
  session_exposure_minutes: TruthMeta<number>;
  recommended_max_session_minutes: TruthMeta<number>;
  iem_used: TruthMeta<boolean>;
  last_hearing_check?: Instant;
};

type FatigueState = {
  overall: number;            // 0.0 (fresh) – 1.0 (exhausted)
  left_hand: number;
  right_hand: number;
  left_foot: number;
  right_foot: number;
  cognitive: number;
  session_duration_minutes: number;
  recovery_recommendation?: string;
};

type GrowthArc = {
  skill_snapshots: Ref<"AnalyticsArtifact">[];
  current_focus_areas: TruthMeta<string[]>;
  career_timeline_ref?: Ref<"MemoryArtifact">;
  practice_streak_days: number;
  last_session_at?: Instant;
};

// --- Environment (§V.4) -----------------------------------------------------

type Environment = {
  identity: EntityIdentity & { id: Id<"Environment"> };
  kind: "ROOM" | "STAGE" | "STUDIO" | "OUTDOOR" | "VIRTUAL" | "UNKNOWN";
  acoustic_profile?: TruthMeta<{
    rt60_ms?: number;
    room_modes?: { freq_hz: number; gain_db: number }[];
    noise_floor_dbfs?: number;
    notes?: string;
  }>;
  dimensions?: TruthMeta<{ width_cm: number; depth_cm: number; height_cm: number }>;
  monitoring: TruthMeta<{
    type: "HEADPHONES" | "IEM" | "WEDGE" | "PA" | "NEARFIELD" | "NONE";
    model?: string;
    notes?: string;
  }>;
  temperature_c?: TruthMeta<number>;
  humidity_pct?: TruthMeta<number>;
  health: HealthMeta;
};

// --- Instrument (§V.5, §XIII Sound Identity Layers) --------------------------

type Instrument = {
  identity: EntityIdentity & { id: Id<"Instrument"> };
  instrument_family: TruthMeta<InstrumentFamily>;
  station_ref: Ref<"Station">;
  components: Ref<"Component">[];
  sensors: Ref<"Sensor">[];
  placements: Ref<"Placement">[];
  sound_identity: SoundIdentityLayers;
  active_sound_ref?: Ref<"Sound">;
  zone_count: TruthMeta<number>;
  zones: InstrumentZone[];
  ergonomic_position?: TruthMeta<{
    distance_cm: number; angle_deg: number; height_cm: number;
    relative_to: "PERFORMER_CENTER" | "SNARE_CENTER";
  }>;
  maintenance_log: { date: Instant; action: string; notes?: string }[];
  health: HealthMeta;
};

type InstrumentFamily =
  | "SNARE" | "KICK" | "TOM" | "FLOOR_TOM"
  | "HI_HAT" | "RIDE" | "CRASH" | "CHINA" | "SPLASH" | "STACK" | "EFFECTS_CYMBAL"
  | "PAD" | "TRIGGER" | "PERCUSSION" | "ELECTRONIC"
  | "KEYBOARD" | "CONTROLLER" | "OTHER";

type InstrumentZone = {
  zone_id: string;
  label: TruthMeta<string>;
  sensor_refs: Ref<"Sensor">[];
  default_behavior: Ref<"Behavior">;
  default_sound_ref?: Ref<"Sound">;
};

type SoundIdentityLayers = {
  physical: TruthMeta<{ material: string; size: string; tuning?: string; notes?: string }>;
  sensor: TruthMeta<{ sensor_type: string; sensitivity: number; response_curve?: string }>;
  expressive: TruthMeta<{ dynamic_range_db: number; velocity_curve: string; articulations: string[] }>;
  musical: TruthMeta<{ role_in_kit: string; genre_affinity: string[]; character_words: string[] }>;
  sound: TruthMeta<{ sample_set_ref?: Ref<"Sound">; synthesis_type?: string; layering?: string }>;
  visual: TruthMeta<{ color?: string; icon?: string; thumbnail_path?: string }>;
  recording: TruthMeta<{ preferred_mic_position?: string; bleed_characteristics?: string; isolation_notes?: string }>;
  practice: TruthMeta<{ difficulty_rating?: number; technique_focus?: string[] }>;
  game: TruthMeta<{ lane_assignment?: number; scoring_weight?: number }>;
};

// --- Component (§V.6) -------------------------------------------------------

type Component = {
  identity: EntityIdentity & { id: Id<"Component"> };
  instrument_ref: Ref<"Instrument">;
  kind: "HEAD" | "SHELL" | "HOOP" | "LUG" | "STAND" | "CLAMP" | "CABLE"
      | "TRIGGER_UNIT" | "MODULE" | "INTERFACE" | "STICK" | "BEATER" | "PEDAL" | "OTHER";
  manufacturer?: TruthMeta<string>;
  model?: TruthMeta<string>;
  serial_number?: TruthMeta<string>;
  installation_date?: Instant;
  notes: TruthMeta<string>;
  health: HealthMeta;
};

// --- Sensor (§V.7, §XI) -----------------------------------------------------

type Sensor = {
  identity: EntityIdentity & { id: Id<"Sensor"> };
  sensor_family: HardwareFamily;
  protocol: "MIDI" | "OSC" | "HID" | "SERIAL" | "ANALOG" | "I2C" | "SPI" | "USB" | "BLUETOOTH" | "WIFI" | "INTERNAL";
  instrument_ref?: Ref<"Instrument">;
  placement_ref?: Ref<"Placement">;
  connectivity_link_ref?: Ref<"ConnectivityLink">;
  channel_config: TruthMeta<{
    channel: number;
    note_or_cc?: number;
    min_raw: number;
    max_raw: number;
    bit_depth?: number;
  }>;
  calibration: TruthMeta<{
    threshold: number;
    sensitivity: number;
    curve: "LINEAR" | "LOGARITHMIC" | "EXPONENTIAL" | "CUSTOM";
    custom_curve_points?: [number, number][];
    retrigger_cancel_ms?: number;
    crosstalk_cancel_ms?: number;
  }>;
  status: TruthMeta<"ONLINE" | "OFFLINE" | "QUARANTINED" | "ABSENT" | "CALIBRATING">;
  last_signal_at?: Instant;
  absent_since?: Instant;
  health: HealthMeta;
};

// --- Placement (§V.8) -------------------------------------------------------

type Placement = {
  identity: EntityIdentity & { id: Id<"Placement"> };
  sensor_ref: Ref<"Sensor">;
  instrument_ref?: Ref<"Instrument">;
  performer_ref?: Ref<"Performer">;
  zone_id?: string;
  position: TruthMeta<{
    x_cm: number; y_cm: number; z_cm: number;
    relative_to?: Ref<"Instrument" | "Component" | "Performer" | "Environment">;
  }>;
  orientation?: TruthMeta<{ pitch_deg: number; roll_deg: number; yaw_deg: number }>;
  mounting: TruthMeta<"SURFACE" | "INTERNAL" | "CLAMP" | "ADHESIVE" | "STAND" | "BODY_WORN" | "FREE">;
  confidence: Confidence;
  health: HealthMeta;
};
```

---

## 6C. Signal / behavior / mapping schemas

**Basis:** §V.9 Signal, §V.10 Behavior, §V.11 Mapping, §XII Signal/Interpretation Engine, §XI Unified Input, §XII.2 Ambiguity, §V.14 Scene, §V.15 Transform Layer, §XVIII.2 Show Mode.

```ts
// --- Signal (§V.9, §XII) ----------------------------------------------------

type SignalLayer = "RAW" | "CONDITIONED" | "DERIVED" | "FUSED" | "INTERPRETED";

type Signal = {
  identity: EntityIdentity & { id: Id<"Signal"> };
  layer: SignalLayer;
  sensor_ref?: Ref<"Sensor">;                  // RAW/CONDITIONED layers
  parent_signals?: Ref<"Signal">[];            // DERIVED/FUSED layers
  data_type: "CONTINUOUS" | "DISCRETE" | "EVENT" | "BOOLEAN";
  value_range: TruthMeta<{ min: number; max: number; unit: string }>;
  sample_rate_hz?: TruthMeta<number>;
  conditioning_pipeline?: ConditionPipelineStage[];
  fusion_rule?: FusionRule;
  status: TruthMeta<"ACTIVE" | "INACTIVE" | "ABSENT" | "QUARANTINED">;
  last_value?: TruthMeta<number>;
  last_event_at?: Instant;
  health: HealthMeta;
};

type ConditionPipelineStage =
  | { kind: "THRESHOLD"; value: TruthMeta<number> }
  | { kind: "SMOOTHING"; window_ms: number; method: "MOVING_AVG" | "EMA" | "MEDIAN" }
  | { kind: "HYSTERESIS"; on_threshold: number; off_threshold: number }
  | { kind: "NORMALIZE"; min_in: number; max_in: number; min_out: number; max_out: number }
  | { kind: "CURVE"; curve_type: "LINEAR" | "LOGARITHMIC" | "EXPONENTIAL" | "CUSTOM"; points?: [number, number][] }
  | { kind: "DEBOUNCE"; interval_ms: number }
  | { kind: "GATE"; open_threshold: number; close_threshold: number; hold_ms: number }
  | { kind: "INVERT" }
  | { kind: "SCALE"; factor: number; offset: number };

type FusionRule = {
  method: "WEIGHTED_AVG" | "MAX" | "MIN" | "VOTE" | "PRIORITY" | "CUSTOM";
  weights?: { signal_ref: Ref<"Signal">; weight: number }[];
  conflict_policy: "HIGHEST_CONFIDENCE" | "NEWEST" | "AVERAGE" | "RAISE_AMBIGUITY";
};

// --- Behavior (§V.10, §XII) -------------------------------------------------

type BehaviorKind =
  | "STRIKE" | "GHOST_NOTE" | "FLAM" | "DRAG" | "ROLL" | "BUZZ"
  | "RIM_SHOT" | "RIM_CLICK" | "CROSS_STICK"
  | "CHOKE" | "MUTE" | "DAMPEN"
  | "OPEN" | "CLOSE" | "HALF_OPEN" | "SPLASH" | "FOOT_CLOSE" | "FOOT_SPLASH"
  | "BOW" | "EDGE" | "BELL" | "SHANK"
  | "HOVER" | "APPROACH" | "RETREAT"
  | "GESTURE" | "SUSTAINED_PRESSURE" | "SWEEP"
  | "PEDAL_DOWN" | "PEDAL_UP" | "PEDAL_CONTINUOUS"
  | "CUSTOM";

type Behavior = {
  identity: EntityIdentity & { id: Id<"Behavior"> };
  kind: BehaviorKind;
  instrument_ref: Ref<"Instrument">;
  zone_id?: string;
  trigger_signals: Ref<"Signal">[];
  recognition_rules: BehaviorRecognitionRule[];
  velocity: TruthMeta<number>;                 // 0.0–1.0 normalized
  position?: TruthMeta<{ x: number; y: number }>;  // strike position on surface
  pressure?: TruthMeta<number>;
  duration_ms?: TruthMeta<number>;
  musical_intent?: TruthMeta<MusicalIntent>;
  ambiguity_flag?: AmbiguityFlag;              // §XII.2
  timestamp: Instant;
  health: HealthMeta;
};

type BehaviorRecognitionRule = {
  signal_ref: Ref<"Signal">;
  condition: "ABOVE" | "BELOW" | "BETWEEN" | "RISING_EDGE" | "FALLING_EDGE" | "PATTERN";
  parameters: Record<string, number>;
  confidence_contribution: number;
};

type MusicalIntent =
  | "ACCENT" | "GHOST" | "FILL_NOTE" | "GROOVE_NOTE" | "TRANSITION"
  | "EMBELLISHMENT" | "LEAD" | "SUPPORT" | "EFFECT"
  | "TIMEKEEPING" | "BACKBEAT" | "PICKUP" | "LANDING";

type AmbiguityFlag = {
  competing_behaviors: { kind: BehaviorKind; confidence: Confidence }[];
  resolution_strategy: "HIGHEST_CONFIDENCE" | "CONTEXT_AWARE" | "USER_TRAINED" | "DEFERRED";
  resolved: boolean;
  resolved_at?: Instant;
};

// --- Mapping (§V.11) --------------------------------------------------------

type Mapping = {
  identity: EntityIdentity & { id: Id<"Mapping"> };
  source: MappingSource;
  target: MappingTarget;
  guards: MappingGuard[];
  transform?: MappingTransform;
  priority: number;                            // higher wins on conflict
  scope: Scope;
  scene_specific?: Ref<"Scene">;
  song_specific?: Ref<"Song">;
  section_specific?: Ref<"Section">;
  active: boolean;
  promotion_stage: PromotionStage;
  health: HealthMeta;
};

type MappingSource =
  | { kind: "SIGNAL"; ref: Ref<"Signal"> }
  | { kind: "BEHAVIOR"; ref: Ref<"Behavior"> }
  | { kind: "BEHAVIOR_KIND"; behavior_kind: BehaviorKind; instrument_ref: Ref<"Instrument"> }
  | { kind: "MIDI_RAW"; channel: number; note_or_cc: number }
  | { kind: "OSC"; address: string }
  | { kind: "COMPOSITE"; sources: MappingSource[]; combinator: "AND" | "OR" | "SEQUENCE" };

type MappingTarget =
  | { kind: "SOUND"; ref: Ref<"Sound">; articulation?: string }
  | { kind: "PARAMETER"; entity_ref: EntityRef; field_path: string }
  | { kind: "SCENE_ACTIVATE"; ref: Ref<"Scene"> }
  | { kind: "TRANSFORM_TOGGLE"; ref: Ref<"TransformLayer"> }
  | { kind: "CUE_FIRE"; cue_id: string }
  | { kind: "ENGINE_COMMAND"; engine: string; command: string; payload?: Record<string, unknown> }
  | { kind: "MIDI_OUT"; channel: number; note_or_cc: number }
  | { kind: "OSC_OUT"; address: string; args?: unknown[] };

type MappingGuard =
  | { kind: "VELOCITY_RANGE"; min: number; max: number }
  | { kind: "SCENE_ACTIVE"; ref: Ref<"Scene"> }
  | { kind: "SECTION_ACTIVE"; ref: Ref<"Section"> }
  | { kind: "MODE"; mode: string }
  | { kind: "SHOW_MODE_ONLY" }
  | { kind: "NOT_SHOW_MODE" }
  | { kind: "SENSOR_ONLINE"; ref: Ref<"Sensor"> }
  | { kind: "CUSTOM_EXPRESSION"; expr: string };

type MappingTransform = {
  curve?: "LINEAR" | "LOGARITHMIC" | "EXPONENTIAL" | "CUSTOM";
  custom_points?: [number, number][];
  scale?: number;
  offset?: number;
  invert?: boolean;
  clamp?: { min: number; max: number };
};

// --- Mapping graph -----------------------------------------------------------

type MappingGraph = {
  id: Id<"MappingGraph">;
  station_ref: Ref<"Station">;
  mappings: Ref<"Mapping">[];
  conflict_resolution: "PRIORITY" | "LAYER" | "FIRST_MATCH";
  validation: ValidationStatus;
};

// --- Signal graph (§XII) ----------------------------------------------------

type SignalGraph = {
  id: Id<"SignalGraph">;
  project_world_ref: Ref<"ProjectWorld">;
  nodes: Ref<"Signal">[];
  edges: { from: Ref<"Signal">; to: Ref<"Signal">; kind: "PIPELINE" | "FUSION" | "DERIVE" }[];
  cached_topology_hash: Blake3;
  validation: ValidationStatus;
};

// --- Scene activation (§V.14, §XVIII.2) -------------------------------------

type SceneActivation = {
  id: Id<"SceneActivation">;
  scene_ref: Ref<"Scene">;
  activated_at: Instant;
  activated_by:
    | { kind: "USER"; user: string }
    | { kind: "CUE";  cue_id: string }
    | { kind: "MAPPING"; ref: Ref<"Mapping"> }
    | { kind: "SETLIST"; ref: Ref<"Setlist"> }
    | { kind: "FALLBACK" };
  transform_stack_at_activation: Ref<"TransformLayer">[];
  mode: "REHEARSAL" | "RECORDING" | "SHOW" | "PRACTICE" | "GAME" | "BUILD";
  show_mode_locked_edits: boolean;      // §XVIII.2
  live_safe_checked: boolean;           // Safety/Trust Layer verdict
  confidence: Confidence;
  previous_activation?: Ref<"SceneActivation">;  // for rollback chain
  health: HealthMeta;
};
```

---

## 6D. Musical / workflow schemas

**Basis:** §V.16 Song, §V.17 Section, §V.18 Setlist, §V.26 Musical Fragment, §V.27 Vocabulary Entry, §XV Song/Section/Arrangement/Structure, §XVI Recording, §XVII Rehearsal Director, §XIV Musical Logic, §XXIII Creative Authorship, §XXV Improvisation and Listening, §II.12 Groove and Feel, §II.13 Arrangement, §II.16 Taste Memory.

```ts
// --- Song (§V.16, §XV) ------------------------------------------------------

type TempoMap = {
  base_bpm: TruthMeta<number>;
  changes: { at_beat: number; bpm: number; curve: "INSTANT" | "LINEAR" | "EASE_IN" | "EASE_OUT" }[];
  click_config: {
    enabled: boolean;
    sound_ref?: Ref<"Sound">;
    subdivision: 1 | 2 | 3 | 4 | 6 | 8;
    accent_pattern?: number[];
  };
};

type Meter = { numerator: number; denominator: number; at_beat?: number };

type FeelLanguage = 
  | "POCKET" | "PUSH" | "DRAG" | "BEHIND" | "ON_TOP" | "AHEAD"
  | "BREATH" | "SWAGGER" | "FLOAT" | "WEIGHT" | "AUTHORITY"
  | "STIFFNESS" | "LOOSENESS" | "BOUNCE" | "DRIVE" | "LAY_BACK"
  | "URGENCY" | "PATIENCE" | "TENSION" | "RELEASE";

type ArrangementVariantKind =
  | "FULL" | "STRIPPED" | "HALF_TIME" | "DOUBLE_TIME" | "BREAKDOWN"
  | "BUILD" | "SOLO_FEATURE" | "ACOUSTIC" | "ELECTRONIC" | "HYBRID"
  | "REHEARSAL_SIMPLIFIED" | "TEACHING" | "CUSTOM";

type Song = {
  identity: EntityIdentity & { id: Id<"Song"> };
  variant_of?: Ref<"Song">;
  variant_kind?: ArrangementVariantKind;
  tempo_map: TempoMap;
  meters: TruthMeta<Meter[]>;
  key?: TruthMeta<string>;
  structure: {
    section_order: Ref<"Section">[];
    repeats: { section_ref: Ref<"Section">; count: number }[];
    form_notes?: TruthMeta<string>;
  };
  feel_language: TruthMeta<FeelLanguage[]>;
  dynamic_arc: TruthMeta<{
    overall: "FLAT" | "BUILD" | "DECAY" | "ARC" | "WAVE" | "CUSTOM";
    peak_section?: Ref<"Section">;
    notes?: string;
  }>;
  cue_system: {
    cues: { id: string; label: string; trigger: string; target_scene: Ref<"Scene">; section_ref?: Ref<"Section"> }[];
    auto_advance: boolean;
  };
  scene_links: { section_ref: Ref<"Section">; scene_ref: Ref<"Scene"> }[];
  take_history: Ref<"Take">[];
  rehearsal_history: Ref<"RehearsalSession">[];
  practical_deployment_variants: Ref<"Song">[];
  complexity_payoff: TruthMeta<{
    complexity: number;    // 0.0–1.0
    payoff: number;        // 0.0–1.0
    justification: string;
  }>;
  promotion_stage: PromotionStage;
  health: HealthMeta;
};

// --- Section (§V.17) --------------------------------------------------------

type SectionFormRole =
  | "INTRO" | "VERSE" | "PRE_CHORUS" | "CHORUS" | "POST_CHORUS"
  | "BRIDGE" | "BREAKDOWN" | "BUILD" | "DROP" | "SOLO"
  | "INTERLUDE" | "OUTRO" | "FILL" | "TRANSITION" | "TAG" | "CODA"
  | "VAMP" | "CUSTOM";

type DrumCockpitRole =
  | "TIMEKEEPING" | "BACKBEAT_ANCHOR" | "GROOVE_FOUNDATION"
  | "DYNAMIC_DRIVER" | "COLOR_TEXTURE" | "SOLO_FEATURE"
  | "SUPPORT" | "TACET" | "FREE";

type Section = {
  identity: EntityIdentity & { id: Id<"Section"> };
  song_ref: Ref<"Song">;
  form_role: TruthMeta<SectionFormRole>;
  drum_role: TruthMeta<DrumCockpitRole>;
  bar_count: TruthMeta<number>;
  beat_start: number;
  tempo_override?: TruthMeta<number>;
  meter_override?: TruthMeta<Meter>;
  feel_override?: TruthMeta<FeelLanguage[]>;
  dynamic_level: TruthMeta<number>;           // 0.0 (silent) – 1.0 (max)
  scene_ref?: Ref<"Scene">;
  transition_in: TruthMeta<{
    type: "CUT" | "FILL" | "BUILD" | "BREAKDOWN" | "CROSSFADE" | "FERMATA";
    bar_count?: number;
    notes?: string;
  }>;
  transition_out: TruthMeta<{
    type: "CUT" | "FILL" | "BUILD" | "BREAKDOWN" | "CROSSFADE" | "FERMATA";
    bar_count?: number;
    notes?: string;
  }>;
  arrangement_notes: TruthMeta<string>;
  weak_spots: {
    description: string;
    severity: "MINOR" | "MODERATE" | "MAJOR";
    detected_by: "USER" | "REHEARSAL_DIRECTOR" | "AI_COACH";
    detected_at: Instant;
    resolved: boolean;
    resolved_at?: Instant;
  }[];
  take_refs: Ref<"Take">[];
  linked_fragments: Ref<"MusicalFragment">[];
  promotion_stage: PromotionStage;
  health: HealthMeta;
};

// --- Setlist (§V.18) --------------------------------------------------------

type Setlist = {
  identity: EntityIdentity & { id: Id<"Setlist"> };
  entries: SetlistEntry[];
  total_duration_estimate: TruthMeta<Duration>;
  show_date?: Instant;
  venue?: string;
  rehearsal_readiness: TruthMeta<{
    songs_ready: number;
    songs_total: number;
    weakest_song_ref?: Ref<"Song">;
    overall_confidence: Confidence;
  }>;
  linked_rehearsals: Ref<"RehearsalSession">[];
  promotion_stage: PromotionStage;
  health: HealthMeta;
};

type SetlistEntry = {
  song_ref: Ref<"Song">;
  position: number;
  transition_note?: string;
  scene_override?: Ref<"Scene">;
  skip: boolean;
  estimated_duration_ms: Duration;
};

// --- Musical Fragment (§V.26, §XXIII, §XXV) ---------------------------------

type FragmentKind =
  | "GROOVE" | "FILL" | "LICK" | "TRANSITION" | "INTRO_PATTERN"
  | "ENDING" | "SOLO_PHRASE" | "TEXTURE" | "EFFECT" | "OSTINATO"
  | "RUDIMENT_APPLICATION" | "CUSTOM";

type MusicalFragment = {
  identity: EntityIdentity & { id: Id<"MusicalFragment"> };
  kind: FragmentKind;
  source: "COMPOSED" | "IMPROVISED" | "TRANSCRIBED" | "AI_SUGGESTED" | "IMPORTED";
  payload:
    | { type: "MIDI"; data_ref: string; blake3: Blake3 }
    | { type: "AUDIO"; file_ref: string; blake3: Blake3 }
    | { type: "NOTATION"; text: string }
    | { type: "BEHAVIOR_SEQUENCE"; behaviors: { kind: BehaviorKind; velocity: number; offset_ms: number; instrument_ref: Ref<"Instrument"> }[] }
    | { type: "DESCRIPTION"; text: string };
  tempo_range?: { min_bpm: number; max_bpm: number };
  feel_tags: TruthMeta<FeelLanguage[]>;
  genre_tags: TruthMeta<string[]>;
  complexity: TruthMeta<number>;               // 0.0–1.0
  linked_songs: Ref<"Song">[];
  linked_sections: Ref<"Section">[];
  vocabulary_entry_ref?: Ref<"VocabularyEntry">;
  authorship: {
    author: "SELF" | "BAND" | "TRANSCRIPTION" | "AI";
    created_at: Instant;
    rationale_ref?: Ref<"Rationale">;
  };
  promotion_stage: PromotionStage;
  health: HealthMeta;
};

// --- Vocabulary Entry (§V.27, §II.16 Taste Memory) --------------------------

type VocabularyEntry = {
  identity: EntityIdentity & { id: Id<"VocabularyEntry"> };
  term: TruthMeta<string>;
  definition: TruthMeta<string>;
  category: "GROOVE" | "FILL" | "TECHNIQUE" | "SOUND" | "FEEL" | "CONCEPT" | "RUDIMENT" | "STICKING" | "CUSTOM";
  fragments: Ref<"MusicalFragment">[];
  usage_count: number;
  last_used_at?: Instant;
  mastery: TruthMeta<number>;                  // 0.0–1.0
  related_entries: Ref<"VocabularyEntry">[];
  health: HealthMeta;
};

// --- Rehearsal Note (§XVII) -------------------------------------------------

type RehearsalNoteKind =
  | "WEAK_SPOT" | "BREAKTHROUGH" | "ARRANGEMENT_IDEA" | "TIMING_ISSUE"
  | "DYNAMICS_NOTE" | "FEEL_NOTE" | "TRANSITION_NOTE" | "CUE_MISS"
  | "ENERGY_NOTE" | "GENERAL" | "SOUND_NOTE" | "BAND_COMMUNICATION";

type SharingStratum = "PRIVATE" | "BAND" | "TRUSTED_CIRCLE" | "COMMUNITY" | "PUBLIC";

type RehearsalNote = {
  identity: EntityIdentity & { id: Id<"RehearsalNote"> };
  kind: RehearsalNoteKind;
  session_ref: Ref<"RehearsalSession">;
  song_ref?: Ref<"Song">;
  section_ref?: Ref<"Section">;
  take_ref?: Ref<"Take">;
  timestamp_in_session: Instant;
  content: TruthMeta<string>;
  author: "SELF" | "BAND_MEMBER" | "REHEARSAL_DIRECTOR" | "AI_COACH";
  priority: "LOW" | "MEDIUM" | "HIGH" | "CRITICAL";
  resolved: boolean;
  resolved_at?: Instant;
  linked_fragments: Ref<"MusicalFragment">[];
  sharing_stratum: SharingStratum;
  health: HealthMeta;
};

// --- Take (§V.21, §XVI) ----------------------------------------------------

type TakeKind =
  | "FULL_SONG" | "SECTION" | "FRAGMENT" | "PUNCH"
  | "REHEARSAL_RUN" | "PRACTICE_DRILL" | "FREE_PLAY"
  | "SOUNDCHECK" | "EXPERIMENT";

type TakeStreamRef =
  | { kind: "AUDIO";  file_rel_path: string; channels: number; sr: number; blake3: Blake3 }
  | { kind: "MIDI";   file_rel_path: string; blake3: Blake3 }
  | { kind: "EVENTS"; file_rel_path: string; blake3: Blake3 }
  | { kind: "SENSOR"; file_rel_path: string; sensor_ref: Ref<"Sensor">; blake3: Blake3 };

type Take = {
  identity: EntityIdentity & { id: Id<"Take"> };
  kind: TakeKind;
  song_ref?: Ref<"Song">;
  section_ref?: Ref<"Section">;
  setlist_ref?: Ref<"Setlist">;
  scene_activation_ref?: Ref<"SceneActivation">;
  captured_at: TimeWindow;
  streams: TakeStreamRef[];
  monitoring_profile_ref?: Ref<"Scene">;
  click_active: boolean;
  performer_state_snapshot: {
    readiness: TruthMeta<number>;
    fatigue: TruthMeta<number>;
    confidence: TruthMeta<number>;
  };
  groove_snapshot?: TruthMeta<{
    pocket: number; push_drag: number; stability: number;
    feel_tags: FeelLanguage[];
  }>;
  take_judgment: {
    best_feel?: boolean;
    tightest?: boolean;
    highest_confidence?: boolean;
    most_alive?: boolean;
    judged_at?: Instant;
    judged_by?: "SELF" | "BAND" | "AI_RECORDING_COACH";
    rationale_ref?: Ref<"Rationale">;
  };
  over_optimization_risk_flag?: TruthMeta<boolean>;
  linked_notes: Ref<"RehearsalNote">[];
  linked_fragments: Ref<"MusicalFragment">[];
  promotion_stage: PromotionStage;
  health: HealthMeta;
};
```

---

## 6E. Scene / world / relationship schemas

**Basis:** §V.14 Scene, §V.15 Transform Layer, §VI Relationships, §V.25 Experiment, §V.29 Collaboration Link, §XXVIII Project World, §XXIX.2 World Branching, §XXXVI Memory Palace, §II.7 Relationship-First, §II.51 Sharing Strata, §XXX Ritual.

```ts
// --- Relationship (§VI) — first-class entity ---------------------------------

type RelationshipKind =
  | "CROSSTALK" | "BLEED" | "SYMPATHETIC_RESONANCE"
  | "DEPENDENCY" | "CONFLICT" | "COMPLEMENT" | "SUBSTITUTE"
  | "PARENT_CHILD" | "VARIANT_OF" | "DERIVED_FROM"
  | "BLEND" | "RIVALRY" | "REINFORCEMENT"
  | "PHYSICAL_PROXIMITY" | "SIGNAL_CHAIN" | "SCENE_CO_ACTIVATION"
  | "MUSICAL_CALL_RESPONSE" | "RHYTHMIC_INTERLOCK"
  | "PERFORMER_INSTRUMENT" | "PERFORMER_PERFORMER"
  | "TEACHING" | "MENTORSHIP"
  | "CUSTOM";

type RelationshipDirection = "UNIDIRECTIONAL" | "BIDIRECTIONAL" | "ASYMMETRIC";

type Relationship = {
  identity: EntityIdentity & { id: Id<"Relationship"> };
  kind: RelationshipKind;
  direction: RelationshipDirection;
  participants: {
    a: EntityRef;
    b: EntityRef;
    a_role?: string;
    b_role?: string;
  };
  intensity: TruthMeta<number>;                // 0.0–1.0
  polarity: TruthMeta<"POSITIVE" | "NEGATIVE" | "NEUTRAL" | "MIXED">;
  scene_specific?: Ref<"Scene">;
  song_specific?: Ref<"Song">;
  section_specific?: Ref<"Section">;
  history: RelationshipHistoryEntry[];
  recommendations: TruthMeta<string[]>;
  active: boolean;
  confidence: Confidence;
  health: HealthMeta;
};

type RelationshipHistoryEntry = {
  timestamp: Instant;
  event: string;
  intensity_before: number;
  intensity_after: number;
  source: TruthSource;
  notes?: string;
};

// --- Scene (§V.14) ----------------------------------------------------------

type Scene = {
  identity: EntityIdentity & { id: Id<"Scene"> };
  station_ref: Ref<"Station">;
  description: TruthMeta<string>;
  parameter_values: SceneParameter[];
  sound_assignments: { instrument_ref: Ref<"Instrument">; sound_ref: Ref<"Sound"> }[];
  fx_state: { fx_id: string; enabled: boolean; params: Record<string, TruthMeta<number>> }[];
  mix_state: { bus_id: string; level_db: TruthMeta<number>; pan: TruthMeta<number>; mute: boolean; solo: boolean }[];
  mapping_overrides: Ref<"Mapping">[];
  visual_theme?: { color: string; icon?: string; background?: string };
  song_ref?: Ref<"Song">;
  section_ref?: Ref<"Section">;
  is_fallback: boolean;
  is_neutral: boolean;
  transition_time_ms: TruthMeta<number>;
  promotion_stage: PromotionStage;
  health: HealthMeta;
};

type SceneParameter = {
  entity_ref: EntityRef;
  field_path: string;
  value: TruthMeta<unknown>;
  scope: Scope;
};

// --- Transform Layer (§V.15) ------------------------------------------------

type TransformLayer = {
  identity: EntityIdentity & { id: Id<"TransformLayer"> };
  scene_ref: Ref<"Scene">;
  deltas: TransformDelta[];
  priority: number;
  active: boolean;
  toggle_mapping_ref?: Ref<"Mapping">;
  auto_remove_after_ms?: Duration;
  scope: Scope;
  promotion_stage: PromotionStage;
  health: HealthMeta;
};

type TransformDelta = {
  entity_ref: EntityRef;
  field_path: string;
  operation: "SET" | "ADD" | "MULTIPLY" | "TOGGLE" | "BLEND";
  value: unknown;
  blend_factor?: number;
};

// --- Collaboration Link (§V.29, §XXXII) ------------------------------------

type CollaborationLink = {
  identity: EntityIdentity & { id: Id<"CollaborationLink"> };
  peer_station_id?: string;
  peer_performer_name: TruthMeta<string>;
  transport: "LAN_OSC" | "LAN_WEBSOCKET" | "P2P" | "CLOUD_RELAY" | "LOCAL_MULTI";
  status: TruthMeta<"CONNECTED" | "DISCONNECTED" | "NEGOTIATING" | "ERROR">;
  shared_objects: EntityRef[];
  sharing_stratum: SharingStratum;
  latency_ms?: TruthMeta<number>;
  last_sync_at?: Instant;
  sync_conflicts: {
    entity_ref: EntityRef;
    field_path: string;
    local_value: unknown;
    remote_value: unknown;
    detected_at: Instant;
    resolved: boolean;
  }[];
  health: HealthMeta;
};

// --- Ritual State (§XXX) ---------------------------------------------------

type RitualKind =
  | "WARM_UP" | "SOUNDCHECK" | "PRE_SHOW" | "POST_SHOW"
  | "SESSION_OPEN" | "SESSION_CLOSE" | "DAILY_PRACTICE"
  | "WEEKLY_REVIEW" | "CUSTOM";

type RitualState = {
  identity: EntityIdentity & { id: Id<"RitualState"> };
  kind: RitualKind;
  steps: {
    label: string;
    completed: boolean;
    completed_at?: Instant;
    optional: boolean;
    engine_action?: string;
    notes?: string;
  }[];
  last_performed_at?: Instant;
  streak_count: number;
  customizable: boolean;
  linked_scene_ref?: Ref<"Scene">;
  linked_practice_plan_ref?: Ref<"PracticePlan">;
  health: HealthMeta;
};

// --- Experiment (§V.25, §XXIX.2) -------------------------------------------

type Experiment = {
  identity: EntityIdentity & { id: Id<"Experiment"> };
  hypothesis: TruthMeta<string>;
  kind: "A_B_TEST" | "BRANCH_EXPLORE" | "PARAMETER_SWEEP" | "FREE_EXPLORE";
  status: "PROPOSED" | "ACTIVE" | "CONCLUDED" | "ABANDONED";
  branches: {
    branch_name: string;
    snapshot_ref: Ref<"Snapshot">;
    description: string;
    created_at: Instant;
  }[];
  active_branch?: string;
  evaluation: TruthMeta<{
    winner?: string;
    criteria: string[];
    rationale: string;
    rationale_ref?: Ref<"Rationale">;
  }>;
  linked_takes: Ref<"Take">[];
  linked_insights: Ref<"Insight">[];
  started_at: Instant;
  concluded_at?: Instant;
  health: HealthMeta;
};

// --- World Branch (§XXIX.2) -------------------------------------------------

type WorldBranch = {
  id: Id<"WorldBranch">;
  name: string;
  parent_branch?: Ref<"WorldBranch">;
  snapshot_ref: Ref<"Snapshot">;
  created_at: Instant;
  created_by: "USER" | "EXPERIMENT" | "ENGINE";
  status: "ACTIVE" | "MERGED" | "ABANDONED" | "ARCHIVED";
  merge_target?: Ref<"WorldBranch">;
  merged_at?: Instant;
  description?: string;
  event_cursor_at_branch: number;
};

// --- Project World (§XXVIII, §XLI.2) ----------------------------------------

type ProjectWorld = {
  identity: EntityIdentity & { id: Id<"ProjectWorld"> };
  manifest: PortabilityManifest;
  root_path: string;                           // relative, never absolute
  active_branch: Ref<"WorldBranch">;
  branches: Ref<"WorldBranch">[];
  station_refs: Ref<"Station">[];
  created_from?: {
    source_world_ref?: string;
    inherited_at: Instant;
    inheritance_scope: "FULL" | "STRUCTURE_ONLY" | "SOUNDS_ONLY" | "SCENES_ONLY";
  };
  published: boolean;
  published_at?: Instant;
  sharing_stratum: SharingStratum;
  last_opened_at?: Instant;
  last_backed_up_at?: Instant;
  backup_targets: { path: string; last_sync: Instant; auto: boolean }[];
  health: HealthMeta;
};

// --- Memory Artifact (§V.31, §XXXVI) ----------------------------------------

type MemoryFacet =
  | "TEXTUAL" | "MUSICAL" | "TEMPORAL" | "SPATIAL" | "EMOTIONAL"
  | "RELATIONAL" | "SONIC" | "KINESTHETIC" | "VISUAL";

type MemoryLink = {
  target: EntityRef;
  relationship: string;
  strength: number;                            // 0.0–1.0
};

type MemoryArtifact = {
  identity: EntityIdentity & { id: Id<"MemoryArtifact"> };
  subject: EntityRef;
  facets: MemoryFacet[];
  title: TruthMeta<string>;
  summary: TruthMeta<string>;
  rationale_ref?: Ref<"Rationale">;
  links: MemoryLink[];
  sharing_stratum: SharingStratum;
  retention: {
    policy: "PERMANENT" | "SESSION" | "EPHEMERAL" | "UNTIL_SUPERSEDED";
    expires_at?: Instant;
  };
  captured_at: Instant;
  captured_by: "USER" | "BAND" | "ENGINE" | "INTELLIGENCE";
  confidence: Confidence;
  promotion_stage: PromotionStage;
  health: HealthMeta;
};
```

---

## 6F. Intelligence / output schemas

**Basis:** §XXXV Intelligence Layer, §XXXV.4 Confidence and Rationale, §XXXV.6 Trust Thresholds, §XXXV.7 Machine Companions, §XXXVII Analytics, §XIX Practice/Coaching, §XX Game, §XXIX.4 Capability Promotion, §XVIII.3 Fallback/Safety, §II.23 Intervention Wisdom.

```ts
// --- Rationale (§XXXV.4) — attached to every AI output -----------------------

type Rationale = {
  id: Id<"Rationale">;
  summary: string;
  reasoning_steps: string[];
  evidence_refs: EntityRef[];
  confidence: Confidence;
  model_id?: string;                           // which LLM/ML model produced this
  prompt_hash?: Blake3;                        // for reproducibility
  generated_at: Instant;
  token_cost?: number;
  cached: boolean;
};

// --- Explanation (§XXXV.4) --------------------------------------------------

type Explanation = {
  id: Id<"Explanation">;
  subject: EntityRef;
  question: string;
  answer: TruthMeta<string>;
  depth: "BRIEF" | "STANDARD" | "DETAILED" | "EXPERT";
  rationale_ref: Ref<"Rationale">;
  follow_up_questions?: string[];
  generated_at: Instant;
};

// --- Insight (§V.32, §XXXV) ------------------------------------------------

type InsightKind =
  | "GROOVE_OBSERVATION" | "FEEL_ANALYSIS" | "ARRANGEMENT_SUGGESTION"
  | "SOUND_RECOMMENDATION" | "PRACTICE_RECOMMENDATION"
  | "WEAKNESS_DETECTED" | "STRENGTH_DETECTED" | "PATTERN_DISCOVERED"
  | "FATIGUE_WARNING" | "HEARING_WARNING"
  | "EQUIPMENT_ISSUE" | "CALIBRATION_DRIFT"
  | "RECORDING_COACH" | "REHEARSAL_COACH"
  | "OVER_OPTIMIZATION_WARNING" | "COMPLEXITY_PAYOFF_ALERT"
  | "GROWTH_MILESTONE" | "REGRESSION_ALERT"
  | "REDUCTION_SUGGESTION" | "EXPERIMENT_PROPOSAL"
  | "RELATIONSHIP_CHANGE" | "CUSTOM";

type Insight = {
  identity: EntityIdentity & { id: Id<"Insight"> };
  kind: InsightKind;
  subject: EntityRef;
  title: string;
  body: TruthMeta<string>;
  rationale_ref: Ref<"Rationale">;
  actionable: boolean;
  suggested_actions: SuggestedAction[];
  urgency: "NONE" | "LOW" | "MEDIUM" | "HIGH" | "IMMEDIATE";
  suppressed: boolean;                         // §II.23 intervention wisdom
  suppression_reason?: string;
  companion_ref: Ref<"CompanionRegistryEntry">;
  trust_tier_required: TrustTier;
  expires_at?: Instant;
  acknowledged: boolean;
  acknowledged_at?: Instant;
  linked_entities: EntityRef[];
  generated_at: Instant;
  health: HealthMeta;
};

type SuggestedAction = {
  label: string;
  description: string;
  command?: { engine: string; command: string; payload?: Record<string, unknown> };
  reversible: boolean;
  requires_confirmation: boolean;
  trust_tier_required: TrustTier;
  rationale_ref?: Ref<"Rationale">;
};

// --- Suggestion (wrapper for UI-facing AI proposals) -------------------------

type Suggestion = {
  id: Id<"Suggestion">;
  insight_ref: Ref<"Insight">;
  target: EntityRef;
  field_path?: string;
  proposed_value: unknown;
  current_value?: unknown;
  rationale_ref: Ref<"Rationale">;
  status: "PENDING" | "ACCEPTED" | "REJECTED" | "EXPIRED" | "SUPERSEDED";
  accepted_at?: Instant;
  rejected_at?: Instant;
  rejection_reason?: string;
  reversibility: {
    reversible: boolean;
    rollback_snapshot?: Ref<"Snapshot">;
    undo_command?: { engine: string; command: string; payload?: Record<string, unknown> };
  };
  trust_tier_required: TrustTier;
  promotion_stage: PromotionStage;
};

// --- Agent Job system (§XXXV) -----------------------------------------------

type AgentJobStatus =
  | "QUEUED" | "RUNNING" | "COMPLETED" | "FAILED" | "CANCELLED" | "TIMED_OUT";

type AgentJobRequest = {
  id: Id<"AgentJobRequest">;
  companion_ref: Ref<"CompanionRegistryEntry">;
  job_kind: string;
  input_snapshot_ref?: Ref<"Snapshot">;
  input_entities: EntityRef[];
  parameters: Record<string, unknown>;
  requested_by: "USER" | "ENGINE" | "SCHEDULER" | "COMPANION";
  requested_at: Instant;
  priority: "LOW" | "NORMAL" | "HIGH";
  max_duration_ms: Duration;
  trust_tier_required: TrustTier;
};

type AgentJobResult = {
  id: Id<"AgentJobResult">;
  request_ref: Ref<"AgentJobRequest">;
  status: AgentJobStatus;
  started_at: Instant;
  completed_at?: Instant;
  duration_ms?: Duration;
  outputs: {
    insights: Ref<"Insight">[];
    suggestions: Ref<"Suggestion">[];
    explanations: Ref<"Explanation">[];
    analytics_artifacts: Ref<"AnalyticsArtifact">[];
    memory_artifacts: Ref<"MemoryArtifact">[];
  };
  rationale_ref: Ref<"Rationale">;
  error?: { code: string; message: string; recoverable: boolean };
  token_usage?: { prompt: number; completion: number; total: number };
  cache_hit: boolean;
};

// --- Companion Registry (§XXXV.7) -------------------------------------------

type CompanionRegistryEntry = {
  id: Id<"CompanionRegistryEntry">;
  name: string;
  scope: string;                               // what this companion is about
  description: string;
  allowed_input_families: EntityFamily[];
  allowed_output_kinds: InsightKind[];
  trust_tier: TrustTier;
  max_concurrent_jobs: number;
  rate_limit: { max_per_hour: number; max_per_session: number };
  model_requirements: {
    type: "LOCAL_LLM" | "LOCAL_ML" | "EMBEDDING" | "RULE_BASED";
    model_id?: string;
    model_path?: string;
    min_context_tokens?: number;
  };
  enabled: boolean;
  last_invoked_at?: Instant;
  total_invocations: number;
  average_duration_ms?: number;
  health: HealthMeta;
};

// --- Analytics Artifact (§V.30, §XXXVII) ------------------------------------

type AnalyticsKind =
  | "HEATMAP" | "GROOVE_SUMMARY" | "TAKE_COMPARISON"
  | "CONFIDENCE_CHART" | "FATIGUE_TRACE" | "HEARING_EXPOSURE_REPORT"
  | "CUE_SUCCESS_REPORT" | "COMPLEXITY_PAYOFF_REPORT"
  | "DYNAMIC_CONTOUR" | "VELOCITY_DISTRIBUTION"
  | "TIMING_ANALYSIS" | "TRANSITION_QUALITY"
  | "PRACTICE_PROGRESS" | "GROWTH_TRAJECTORY"
  | "SESSION_SUMMARY" | "WEEKLY_REVIEW" | "CUSTOM";

type AnalyticsArtifact = {
  identity: EntityIdentity & { id: Id<"AnalyticsArtifact"> };
  kind: AnalyticsKind;
  subject: EntityRef;
  time_range: TimeWindow;
  data_sources: EntityRef[];
  result_payload:
    | { format: "JSON"; data: Record<string, unknown> }
    | { format: "SVG"; svg_content: string }
    | { format: "TABLE"; columns: string[]; rows: unknown[][] }
    | { format: "SERIES"; points: { t: Instant; v: number }[]; unit: string }
    | { format: "HISTOGRAM"; bins: { label: string; count: number }[] }
    | { format: "COMPARISON"; items: { label: string; metrics: Record<string, number> }[] };
  summary: TruthMeta<string>;
  rationale_ref?: Ref<"Rationale">;
  sharing_stratum: SharingStratum;
  generated_at: Instant;
  generated_by: "ENGINE" | "INTELLIGENCE" | "USER_QUERY";
  confidence: Confidence;
  health: HealthMeta;
};

// --- Training / Practice module (§XIX) --------------------------------------

type PracticePlan = {
  identity: EntityIdentity & { id: Id<"PracticePlan"> };
  title: TruthMeta<string>;
  focus_areas: TruthMeta<string[]>;
  drills: PracticePlanDrill[];
  adaptive: boolean;
  generated_by: "USER" | "AI_COACH" | "HYBRID";
  rationale_ref?: Ref<"Rationale">;
  duration_target_minutes: TruthMeta<number>;
  difficulty_level: TruthMeta<number>;         // 0.0–1.0
  progress: {
    sessions_completed: number;
    drills_mastered: number;
    drills_total: number;
    current_streak_days: number;
    last_session_at?: Instant;
  };
  linked_weaknesses: EntityRef[];
  linked_songs: Ref<"Song">[];
  promotion_stage: PromotionStage;
  health: HealthMeta;
};

type PracticePlanDrill = {
  drill_ref: Ref<"Drill">;
  position: number;
  target_bpm?: number;
  target_accuracy?: number;
  repetitions?: number;
  duration_minutes?: number;
  mastered: boolean;
  mastered_at?: Instant;
  skip: boolean;
};

type Drill = {
  identity: EntityIdentity & { id: Id<"Drill"> };
  title: TruthMeta<string>;
  description: TruthMeta<string>;
  category: "RUDIMENT" | "GROOVE" | "FILL" | "COORDINATION" | "SPEED"
          | "DYNAMICS" | "READING" | "INDEPENDENCE" | "ENDURANCE"
          | "MUSICALITY" | "TECHNIQUE" | "CUSTOM";
  difficulty: TruthMeta<number>;               // 0.0–1.0
  tempo_range: { min_bpm: number; max_bpm: number };
  requires_hardware: HardwareFamily[];
  notation_ref?: string;
  audio_demo_ref?: string;
  fragment_ref?: Ref<"MusicalFragment">;
  scoring: {
    metrics: string[];
    pass_threshold: number;
  };
  health: HealthMeta;
};

// --- Game module (§XX) ------------------------------------------------------

type GameSession = {
  identity: EntityIdentity & { id: Id<"GameSession"> };
  game_mode: "LANE_PLAY" | "CHALLENGE" | "FREE_SCORE" | "CONSTRAINT_MODE" | "CUSTOM";
  song_ref?: Ref<"Song">;
  section_ref?: Ref<"Section">;
  constraints: GameConstraint[];
  score: GameScore;
  duration: TimeWindow;
  performer_state_snapshot: {
    fatigue: TruthMeta<number>;
    confidence: TruthMeta<number>;
  };
  take_ref?: Ref<"Take">;
  achievements: { id: string; label: string; earned_at: Instant }[];
  health: HealthMeta;
};

type GameConstraint =
  | { kind: "VELOCITY_RANGE"; min: number; max: number }
  | { kind: "INSTRUMENT_ONLY"; refs: Ref<"Instrument">[] }
  | { kind: "TEMPO_LOCKED"; bpm: number }
  | { kind: "NO_FILLS" }
  | { kind: "GHOST_NOTES_ONLY" }
  | { kind: "ONE_HAND_ONLY"; hand: "LEFT" | "RIGHT" }
  | { kind: "CUSTOM"; label: string; rule: string };

type GameScore = {
  total: number;
  accuracy: number;                            // 0.0–1.0
  timing_score: number;                        // 0.0–1.0
  dynamics_score: number;                      // 0.0–1.0
  streak_max: number;
  combo_multiplier: number;
  rank?: "S" | "A" | "B" | "C" | "D" | "F";
};

// --- Coaching Recommendation -------------------------------------------------

type CoachingRecommendation = {
  id: Id<"CoachingRecommendation">;
  source_companion: Ref<"CompanionRegistryEntry">;
  target_performer: Ref<"Performer">;
  category: "PRACTICE" | "REHEARSAL" | "RECORDING" | "SOUND" | "ERGONOMIC" | "HEARING" | "GROWTH";
  title: string;
  body: TruthMeta<string>;
  rationale_ref: Ref<"Rationale">;
  priority: "LOW" | "MEDIUM" | "HIGH";
  actionable_steps: string[];
  linked_drills: Ref<"Drill">[];
  linked_insights: Ref<"Insight">[];
  accepted: boolean;
  accepted_at?: Instant;
  expires_at?: Instant;
  health: HealthMeta;
};

// --- Safety / Trust / Fallback events (§XVIII.3, §XXIX.4, §XXXV.6) ----------

type SafetyEventKind =
  | "PANIC_STOP" | "FALLBACK_ACTIVATED" | "NEUTRAL_STATE_ENGAGED"
  | "SENSOR_QUARANTINED" | "SENSOR_RESTORED"
  | "CAPABILITY_PROMOTED" | "CAPABILITY_DEMOTED"
  | "AI_OUTPUT_SUPPRESSED" | "AI_OUTPUT_GATED"
  | "TRUST_THRESHOLD_BLOCKED" | "TRUST_THRESHOLD_PASSED"
  | "SHOW_MODE_LOCKED" | "SHOW_MODE_UNLOCKED"
  | "SNAPSHOT_ROLLBACK" | "IRREVERSIBLE_ACTION_BLOCKED"
  | "DISK_FAILURE_DETECTED" | "GRACEFUL_DEGRADATION_ACTIVATED";

type SafetyEvent = {
  id: Id<"SafetyEvent">;
  kind: SafetyEventKind;
  timestamp: Instant;
  triggered_by: "SAFETY_LAYER" | "ENGINE" | "USER" | "SYSTEM";
  subject?: EntityRef;
  details: Record<string, unknown>;
  severity: "INFO" | "WARNING" | "CRITICAL" | "EMERGENCY";
  auto_resolved: boolean;
  resolved_at?: Instant;
  resolution_action?: string;
  snapshot_before?: Ref<"Snapshot">;
};

type TrustDecision = {
  id: Id<"TrustDecision">;
  action_requested: string;
  requesting_entity: EntityRef;
  required_tier: TrustTier;
  actual_confidence: Confidence;
  decision: "ALLOWED" | "BLOCKED" | "DEFERRED_TO_USER";
  reason: string;
  user_override?: { allowed: boolean; overridden_at: Instant };
  timestamp: Instant;
};

type CapabilityPromotionEvent = {
  id: Id<"CapabilityPromotionEvent">;
  entity_ref: EntityRef;
  from_stage: PromotionStage;
  to_stage: PromotionStage;
  promoted_by: "USER" | "ENGINE" | "SAFETY_LAYER" | "AI_SUGGESTION";
  rationale: string;
  rationale_ref?: Ref<"Rationale">;
  safety_checks_passed: string[];
  safety_checks_failed: string[];
  rollback_snapshot: Ref<"Snapshot">;
  timestamp: Instant;
};

type FallbackEvent = {
  id: Id<"FallbackEvent">;
  trigger: "SCENE_CORRUPTION" | "SENSOR_FAILURE" | "DISK_UNMOUNT"
         | "ENGINE_CRASH" | "AI_TIMEOUT" | "USER_PANIC" | "SHOW_MODE_VIOLATION";
  fallback_scene_ref: Ref<"Scene">;
  previous_scene_ref?: Ref<"Scene">;
  timestamp: Instant;
  auto_recovery_attempted: boolean;
  recovered: boolean;
  recovered_at?: Instant;
  recovery_action?: string;
  safety_event_ref: Ref<"SafetyEvent">;
};

// --- Connectivity Link (§V.28, §XI.5) ----------------------------------------

type ConnectivityLink = {
  identity: EntityIdentity & { id: Id<"ConnectivityLink"> };
  kind: "MIDI_DEVICE" | "OSC_PEER" | "AUDIO_INTERFACE" | "HID_DEVICE"
      | "SERIAL_DEVICE" | "DAW_BRIDGE" | "PLUGIN_HOST" | "NETWORK_PEER"
      | "CLOUD_SERVICE" | "STORAGE_MOUNT" | "CUSTOM";
  protocol: string;
  device_name: TruthMeta<string>;
  device_id?: string;
  connection_params: Record<string, string>;
  status: TruthMeta<"CONNECTED" | "DISCONNECTED" | "ERROR" | "ABSENT">;
  sensors: Ref<"Sensor">[];
  auto_reconnect: boolean;
  last_connected_at?: Instant;
  last_disconnected_at?: Instant;
  sovereign_identity_verified: boolean;        // §II.1 — external never defines identity
  health: HealthMeta;
};
```

---

