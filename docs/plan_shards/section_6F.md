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
