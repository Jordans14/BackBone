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
