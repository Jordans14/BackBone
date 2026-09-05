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
