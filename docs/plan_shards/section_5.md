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
