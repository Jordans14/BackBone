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
