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
