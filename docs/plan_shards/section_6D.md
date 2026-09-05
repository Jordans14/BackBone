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
