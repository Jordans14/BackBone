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
