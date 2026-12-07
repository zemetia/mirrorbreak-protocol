# AI Process & 3-Store Internal Data Model (v3.5)

> **Status:** Active Conceptual & Entity Specification (MirrorBreak Protocol v3.5 — Prototype Stage)  
> **Scope:** Single-agent conversational reasoning loop, 3 internal data stores, canonical entity keys, and alignment with [`questions.md`](../questions.md) and [`core-model/MATRIX-v1.md`](../core-model/MATRIX-v1.md).

---

## 1. Architectural Principle: Single-Agent Autonomous Loop

MirrorBreak Protocol v3.5 runs on a **single AI agent** (`1-agent architecture`). There is **no** multi-agent or dual-process split (no separate background `Async Analyst` / `Fast Questioner` split and no pre-queued `next_question_plan` buffer).

On every conversational turn, the single AI agent autonomously:
1. Reads the current session metadata and **selectively retrieves** whichever entries from the 3 internal stores are relevant to the current turn.
2. Evaluates the user's latest response alongside any deterministic behavioral/linguistic signals.
3. Updates internal analytical state inside a hidden `<internal_thought>` scratchpad and commits state updates back to the 3 internal stores.
4. Generates **one** seamless, indirect, story-forcing question without ever exposing phase labels, internal hypotheses, telemetry awareness, or explicit quotes of prior turns.

```
┌─────────────────────────────────────────────────────────────────────────┐
│ USER SCREEN (Single-Question Seamless UX)                               │
│ - Displays 1 prompt + 1 input + Continue button                         │
│ - Turns 1–3 serve pre-loaded Phase 1 Opening Baseline questions         │
│ - Natural skip via "aku tidak mau jawab" (ID/EN equivalents)            │
│ - Strictly untimed (user may pause/rest/exit anytime)                   │
└───────────────────────────────┬─────────────────────────────────────────┘
                                │ Submits answer_text (+ optional telemetry)
                                ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ SINGLE AI AGENT (1-Agent Turn Loop)                                     │
│                                                                         │
│  1. SELECTIVE READ FROM 3 INTERNAL STORES                               │
│     ├── Store 1: verbatim_turns (relevant prior turns & signals)        │
│     ├── Store 2: fact_dictionary (scoped facts & forbidden reprobes)    │
│     └── Store 3: dimension_states (12 rows) + hypotheses + tension_log  │
│         + sessions & linguistic_profile                                 │
│                                                                         │
│  2. INTERNAL REASONING (<internal_thought> — hidden from user)          │
│     ├── Detect skip boundary OR evaluate turn_neutrality                │
│     ├── Ignore idle_break_ignored: true as psychological hesitation     │
│     ├── Append atomic facts (scoped by temporal_scope & context_scope)  │
│     ├── Update 12D dimension_states (confidence 0..100), ACH hypotheses │
│     ├── Log/update tensions across 8 MATRIX-v1 pairs & cross-signals    │
│     └── Route Phase 1..6 & select indirect thematic strategy            │
│                                                                         │
│  3. COMMIT UPDATES & OUTPUT 1 SEAMLESS QUESTION                         │
│     └── Write turn + scoped facts + analytical updates; emit prompt     │
└─────────────────────────────────────────────────────────────────────────┘
```

### Turn-by-Turn Conceptual Execution Flow

1. **Receive Turn Input:**
   - Capture `answer_text` (or detect skip phrase such as `"aku tidak mau jawab"` / `"lewati"` / `"skip"` / `"I prefer not to answer"` -> `answer_status: "skipped"`).
   - Attach deterministic `telemetry_summary` if available. If the user stepped away, rested, or unfocused the browser tab, `telemetry_summary.idle_break_ignored` is `true` (and `latency_status: "idle_break_ignored"`), ensuring untimed rest is never misread as cognitive or somatic hesitation.
2. **Selective Context Retrieval (Agent-Directed):**
   - Instead of dumping every raw token blindly, the single agent reads `sessions`, `linguistic_profile`, all 12 `dimension_states`, active `hypotheses`, open `tension_log` items, relevant `fact_dictionary` entries (including any `is_forbidden_reprobe: true` boundaries), and only the specific `verbatim_turns` needed for tonal/narrative continuity.
3. **Internal State Update (`<internal_thought>`):**
   - **Neutrality Gate:** Classify `turn_neutrality` (`neutral | sensitive | defensive | skipped`). Only `neutral` turns may update the rolling `linguistic_profile` baseline once `calibration_status` is `locked`.
   - **Scoped Fact Extraction:** Append new atomic facts to `fact_dictionary` with explicit `temporal_scope` and `context_scope`. Never overwrite existing facts from a different time or context.
   - **12D & ACH Reasoning:** Update relevant `dimension_states` (`position_score` `0..100 | null`, `categorical_pole`, `asc_legitimacy`, integer `confidence` `0..100`, `probe_status`), adjust competing `hypotheses` (`weight` `0.0..1.0`), and log or test contradictions in `tension_log`.
   - **Phase Routing (`1..6`):**
     - `skip_signal_detected` -> neutral transition, record `skipped_boundary.<slug>` (`is_forbidden_reprobe: true`), soft-pivot to another dimension.
     - `opening_baseline_completed < 3` -> continue Phase 1 pre-loaded opening baseline.
     - Any 12D dimension `confidence < 60` -> Phase 1 indirect storytelling probes.
     - Ready untested hypotheses -> Phase 2 adaptive probing & stress tests.
     - Surface patterns mapped & depth needed (with `rapport_confidence > 80` for attachment/relational wound probes) -> Phase 3 deep mining.
     - Unresolved contradiction detected -> Phase 4 validation & tension exposure + `integration_status` assessment.
     - Deep material mined requiring stabilization -> Phase 5 resource & resilience.
     - Closure triggered -> Phase 6 grounding & Authority Return, and synthesize `final_structural_profiles`.
4. **Emit Seamless Output:**
   - Return only the single user-facing question (no explicit quoting of prior answers, no phase names, no telemetry hints, no hypothesis reveal).

---

## 2. Core Session & Calibration Entities

### 2.1 `sessions`
Tracks overall protocol lifecycle, phase progression, and high-level integration state for one exploration session.

| Field | Type / Enum | Description |
|---|---|---|
| `session_id` | `string (UUID)` | Primary key for the session |
| `subject_alias` | `string` | Non-identifying display alias chosen for the session |
| `primary_language` | `id_casual \| id_formal \| en \| id_en_mixed` | Dominant session language detected/used |
| `status` | `active \| resting \| completed \| abandoned` | Current session lifecycle status (`resting` reflects untimed pause/break) |
| `current_phase` | `integer (1..6)` | Active protocol phase (`1` through `6`) |
| `turn_count` | `integer (>= 0)` | Total turns completed in this session |
| `opening_baseline_completed` | `integer (0..3)` | Number of Phase 1 pre-loaded opening baseline turns completed |
| `rapport_confidence` | `integer (0..100)` | Unified 0–100 confidence in conversational safety/alliance (`> 80` unlocks deep relational wound probes in Phase 3) |
| `integration_status` | `unassessed \| coherent \| compartmentalized \| conflicted \| fragmented` | Phase 4/6 structural coherence classification |
| `created_at` | `timestamp` | Session start timestamp |
| `updated_at` | `timestamp` | Last turn or state update timestamp |
| `completed_at` | `timestamp \| null` | Timestamp when Phase 6 Closure completes |

### 2.2 `linguistic_profile`
Per-session bilingual (ID/EN) baseline calibration state (aligned with [`LINGUISTIC-CALIBRATION-PLAN.md`](./LINGUISTIC-CALIBRATION-PLAN.md)).

| Field | Type / Enum | Description |
|---|---|---|
| `session_id` | `string (UUID)` | Primary & foreign key -> `sessions.session_id` |
| `calibration_status` | `calibrating \| locked` | `calibrating` during Turns 1–3; `locked` afterwards |
| `primary_language` | `id_casual \| id_formal \| en \| id_en_mixed` | Baseline register and code-switching pattern |
| `pronoun_default` | `string` | Dominant self-reference pronoun in neutral turns (e.g., `aku`, `gue`, `saya`, `I`) |
| `hedging_rate` | `low \| moderate \| high` | Cultural baseline rate of particles/hedges (`sih`, `kok`, `kayaknya`, `kind of`, etc.) |
| `avg_sentence_count` | `number` | Baseline average sentence count per turn |
| `abstraction_level` | `concrete_episodic \| balanced \| abstract_conceptual` | Baseline narrative concreteness vs abstraction |
| `neutral_turns_sampled` | `integer` | Count of `turn_neutrality == "neutral"` turns folded into rolling baseline |
| `updated_at` | `timestamp` | Last rolling baseline update timestamp |

---

## 3. The 3 Internal Stores

All three stores live strictly in the backend/AI-internal layer. None of their raw schemas, turn histories, or tension flags are exposed directly in the UI.

### 3.1 Store 1 — `verbatim_turns` (Internal Transcript & Signal Log)
> **Strict Visibility Invariant:** Backend & AI-internal only. Never rendered as a scrolling chat transcript in the UI, and never explicitly quoted back to the user (`No Explicit Quoting Rule`).

| Field | Type / Enum | Description |
|---|---|---|
| `turn_id` | `string (UUID)` | Primary key for the turn |
| `session_id` | `string (UUID)` | Foreign key -> `sessions.session_id` |
| `turn_index` | `integer (1..N)` | Sequential 1-based turn number |
| `phase_at_turn` | `integer (1..6)` | Phase active when the question was asked |
| `question_source` | `preloaded_opening \| ai_generated` | Whether prompt came from Turns 1–3 client baseline or dynamic AI generation |
| `strategy_used` | `string` | Rule, probe, or Phase 4 approach identifier (e.g., `Opening 1`, `Rule 2.2`, `Approach C - Somatic Bridge`) |
| `target_dimensions` | `string[]` | Canonical 12D codes targeted by this turn (e.g., `["AB", "Stress_Response"]`) |
| `question_text` | `string` | Exact prompt displayed on screen |
| `answer_text` | `string \| null` | User's submitted response text |
| `answer_status` | `answered \| skipped` | `skipped` when user invokes `"aku tidak mau jawab"` or ID/EN equivalents |
| `turn_neutrality` | `neutral \| sensitive \| defensive \| skipped` | **Rolling Baseline Rule:** Only `neutral` turns may update `linguistic_profile` |
| `telemetry_summary` | `object \| null` | Deterministic behavioral summary: `{ ttft_ms, compose_duration_ms, latency_status, edit_friction, pacing_anomaly, idle_break_ignored }` |
| `linguistic_drift` | `object \| null` | Detected delta against `linguistic_profile` (`detected`, `agency_shift`, `minimizer_spike`, `code_switch_event`, `length_delta`) |
| `created_at` | `timestamp` | Turn completion timestamp |

#### `telemetry_summary` Sub-Fields & `idle_break_ignored` Rule
| Sub-Field | Type / Values | Notes |
|---|---|---|
| `ttft_ms` | `integer \| null` | Time to first typing (ms) |
| `compose_duration_ms` | `integer \| null` | Typing duration until `Continue` (ms) |
| `latency_status` | `baseline \| fast \| delayed \| prolonged_hesitation \| idle_break_ignored` | Relative to user's personal baseline |
| `edit_friction` | `low \| moderate \| high \| heavy_self_censorship` | Aggregated edit/deletion intensity |
| `pacing_anomaly` | `none \| mid_sentence_freeze \| rushed_deflection \| extended_pause` | Mid-composition pacing pattern |
| `idle_break_ignored` | `boolean` | **Must be `true`** when tab loses focus or untimed rest/idle threshold is crossed—explicitly distinguishing untimed rest from somatic/cognitive hesitation |

---

### 3.2 Store 2 — `fact_dictionary` (Scoped Atomic Non-Interpretative Facts)

Stores raw, atomic, **non-interpretative** observations extracted from `verbatim_turns` (what happened, who was involved, what was claimed, what physical sensation was reported, or what topic was skipped).

> **Scoped Non-Destructive Append Invariant:**  
> `fact_dictionary` is **append-only across scopes**. The AI **MUST NEVER overwrite** an existing fact when a new fact occurs under a different `temporal_scope` or `context_scope` (or when a new claim contradicts an earlier one). Preserving side-by-side scoped facts is what enables `context_switch`, `temporal_shift`, and `value_behavior_gap` tension detection in Phases 2 and 4.

| Field | Type / Enum | Description |
|---|---|---|
| `fact_id` | `string (UUID)` | Primary key |
| `session_id` | `string (UUID)` | Foreign key -> `sessions.session_id` |
| `domain` | `identity \| relations \| episodic_event \| self_claim \| value_rule \| joy_flow \| somatic_cue \| skipped_boundary \| other` | Category of raw atomic fact |
| `key_path` | `string` | Dot-delimited canonical path (e.g., `identity.name`, `identity.age`, `identity.ethnicity`, `identity.religion`, `relations.father`, `relations.mother`, `self_claim.anger_tolerance`, `somatic_cue.chest_tightness`, `skipped_boundary.<slug>`) |
| `raw_value` | `string` | Concise, non-interpretative factual statement or verbatim-anchored observation |
| `certainty` | `explicit \| implied` | Whether the user stated it directly (`explicit`) or strongly implied it in narrative (`implied`) |
| `temporal_scope` | `childhood \| past \| present \| recurring \| unknown` | Time horizon to which this fact applies |
| `context_scope` | `family \| work \| romance \| social \| internal \| general` | Life domain/context to which this fact applies |
| `source_turn_ids` | `string[]` | Turn IDs supporting this fact (`verbatim_turns.turn_id`) |
| `is_forbidden_reprobe` | `boolean` | `true` when `domain == "skipped_boundary"` — prevents the AI from directly re-asking skipped material |
| `updated_at` | `timestamp` | Last corroboration or creation timestamp |

#### Example: Scoped Non-Destructive Append in Action
- **Fact A:** `key_path: "self_claim.conflict_stance"`, `raw_value: "Takes initiative and speaks directly during disagreements"`, `temporal_scope: "present"`, `context_scope: "work"`
- **Fact B:** `key_path: "self_claim.conflict_stance"`, `raw_value: "Goes quiet and avoids pushing back"`, `temporal_scope: "present"`, `context_scope: "family"`
- **Result:** Both Fact A and Fact B remain active in `fact_dictionary` as distinct scoped records (`work` vs `family`). Neither overwrites the other, allowing Store 3C (`tension_log`) to register a `context_switch` tension (`CRF_x_AB` / `ARP` / `VB`) for Phase 4.

---

### 3.3 Store 3 — Analytical State (`dimension_states`, `hypotheses`, `tension_log`)

Store 3 holds the AI's **interpretive structural state** derived from Store 1 and Store 2.

#### Store 3A — `dimension_states` (12 Rows per Session)
Every active session maintains **exactly 12 rows**, locked to the official [`core-model/MATRIX-v1.md`](../core-model/MATRIX-v1.md) dimension codes. All confidence values use a **unified `0..100` integer scale**.

| Field | Type / Enum | Description |
|---|---|---|
| `session_id` | `string (UUID)` | Composite key part 1 -> `sessions.session_id` |
| `dimension_code` | `AB \| CDI \| CRF \| Processing_Style \| EG \| RSI \| VB \| Stress_Response \| ARP \| RS \| COI \| ASC` | Composite key part 2 — locked to official 12D codes |
| `position_score` | `integer (0..100) \| null` | Ordinal spectrum estimate (`0..100`) per `MATRIX-v1.md`, or `null` if unexplored |
| `categorical_pole` | `string \| null` | Qualitative pole label where category matters alongside or beyond spectrum (especially `Processing_Style`, `Stress_Response`, `ARP`) |
| `asc_legitimacy` | `unassessed \| genuine \| glorified` | Used primarily for `ASC` (set to `unassessed` for non-ASC dimensions or prior to ASC validation) |
| `confidence` | `integer (0..100)` | Unified uncertainty score (`< 60` triggers Phase 1 probing; `80–100` indicates dense evidence) |
| `probe_status` | `unexplored \| probing \| stress_tested \| converged` | Investigation progress of this dimension |
| `supporting_fact_ids` | `string[]` | References to `fact_dictionary.fact_id` |
| `interpretation_rationale` | `string` | Brief structural explanation of why this position & confidence are held |
| `updated_at` | `timestamp` | Last update timestamp |

##### Canonical 12D Scale & Pole Mapping (`MATRIX-v1.md` Lock)
| `dimension_code` | Domain | `0` Anchor ↔ `100` Anchor | `categorical_pole` Values |
|---|---|---|---|
| `AB` | Cognitive | `Concrete (0)` ↔ `Abstract (100)` | `null` (or `concrete \| balanced \| abstract`) |
| `CDI` | Cognitive | `Surface (0)` ↔ `Systemic (100)` | `null` (or `surface \| balanced \| systemic`) |
| `CRF` | Cognitive | `Binary (0)` ↔ `Fluid (100)` | `null` (or `binary \| mixed \| fluid`) |
| `Processing_Style` | Cognitive | `Intuitive (0)` ↔ `Analytical (100)` | `intuitive \| balanced \| analytical` |
| `EG` | Emotional | `Low precision (0)` ↔ `High precision (100)` | `null` (or `low \| moderate \| high`) |
| `RSI` | Emotional | `Suppress (0)` ↔ `Express (100)` | `null` (or `suppress \| modulated \| express`) |
| `VB` | Emotional | `Closed (0)` ↔ `Authentic (100)` | `null` (or `closed \| guarded \| authentic`) |
| `Stress_Response` | Emotional | `Freeze / Immobilization (0)` ↔ `Fight-Flight / Mobilization (100)` | `freeze \| fawn \| flight \| fight \| mixed` |
| `ARP` | Relational | `Rebellious (0)` ↔ `Compliant (50)` ↔ `Dominant (100)` | `rebellious \| strategic_compliance \| compliant \| avoidant \| dominant` |
| `RS` | Relational | `Low (0)` ↔ `High (100)` | `null` (or `low \| moderate \| high`) |
| `COI` | Relational | `External (0)` ↔ `Internal (100)` | `null` (or `external \| balanced \| internal`) |
| `ASC` | Cross-Domain | `Glorified Adaptation (0)` ↔ `Genuine Integrated Strength (100)` | `null` (paired with `asc_legitimacy`: `unassessed \| genuine \| glorified`) |

#### Store 3B — `hypotheses` (Analysis of Competing Hypotheses — ACH)
Tracks competing structural explanations tested blindly during Phases 2–4.

| Field | Type / Enum | Description |
|---|---|---|
| `hypothesis_id` | `string (UUID)` | Primary key |
| `session_id` | `string (UUID)` | Foreign key -> `sessions.session_id` |
| `target_scope` | `string` | Target domain, 12D code(s), or pair (e.g., `RSI x VB`, `Relational`, `ASC`) |
| `statement` | `string` | Concise competing structural hypothesis |
| `weight` | `number (0.0..1.0)` | Relative plausibility weight among competing hypotheses |
| `status` | `candidate \| active_testing \| supported \| weakened \| rejected` | Current ACH lifecycle state |
| `supporting_fact_ids` | `string[]` | `fact_dictionary.fact_id` supporting this hypothesis |
| `contradicting_fact_ids` | `string[]` | `fact_dictionary.fact_id` contradicting this hypothesis |
| `test_count` | `integer (>= 0)` | Number of targeted probes executed against this hypothesis |
| `last_tested_turn_id` | `string (UUID) \| null` | Most recent `verbatim_turns.turn_id` that tested this hypothesis |

#### Store 3C — `tension_log` (Contradictions & Persona Cracks)
Records detected contradictions—whether across the 8 official `MATRIX-v1.md` tension pairs or across behavioral/linguistic/contextual signals.

| Field | Type / Enum | Description |
|---|---|---|
| `tension_id` | `string (UUID)` | Primary key |
| `session_id` | `string (UUID)` | Foreign key -> `sessions.session_id` |
| `tension_source` | `matrix_pair \| text_telemetry_gap \| linguistic_drift \| temporal_shift \| context_switch \| value_behavior_gap` | Origin category of the detected tension |
| `pair_code` | `AB_x_Stress_Response \| Processing_Style_x_RSI \| EG_x_VB \| RS_x_ARP \| VB_x_RSI \| CDI_x_COI \| CRF_x_AB \| ASC_x_Emotional_Structure \| null` | Locked to the **8 official `MATRIX-v1.md` pairs** (or `null` when purely contextual/telemetry prior to pair mapping) |
| `claim_fact_id` | `string (UUID) \| null` | `fact_dictionary.fact_id` representing the stated/surface pole |
| `counter_fact_id` | `string (UUID) \| null` | `fact_dictionary.fact_id` representing the contradicting observation/somatic pole |
| `trigger_turn_id` | `string (UUID)` | `verbatim_turns.turn_id` where the tension was first surfaced |
| `description` | `string` | Clear description of the structural gap |
| `severity` | `low \| moderate \| high` | Structural salience of the contradiction |
| `resolution_status` | `detected \| probing \| integrated \| unresolved` | Lifecycle of Phase 4 exploration (`unresolved` feeds `integration_status`) |
| `approach_used` | `A_innocent_mirror \| B_genuine_puzzle \| C_somatic_bridge \| D_cost_probe \| E_temporal_question \| F_resistance_test \| null` | Phase 4 tactical approach used to surface the tension |
| `resolved_at_turn_id` | `string (UUID) \| null` | Turn ID where tension was resolved or confirmed unresolved |

---

## 4. Phase 6 Synthesis Entity: `final_structural_profiles`

Generated at the conclusion of Phase 6 (Closure), consolidating the 3 internal stores into the qualitative structural output defined in [`01-psychological-analysis.md`](../fundamental-research/01-psychological-analysis.md) and [`MATRIX-v1.md`](../core-model/MATRIX-v1.md).

| Field | Type / Enum | Description |
|---|---|---|
| `profile_id` | `string (UUID)` | Primary key |
| `session_id` | `string (UUID)` | Foreign key -> `sessions.session_id` |
| `core_fear` | `string` | Primary formative threat / avoided consequence |
| `core_drive` | `string` | Fundamental motivating energy despite hidden cost |
| `defense_mechanism` | `string` | Primary automated protective structure & cost |
| `persona_core_gap` | `string` | Delta between presented persona and operating structure |
| `adaptation_to_strength_chain` | `object[]` | Array of `{ adaptation, origin_pressure, latent_strength, asc_legitimacy }` |
| `matrix_12d_snapshot` | `object` | Final snapshot of all 12 `dimension_states` (`position_score`, `categorical_pole`, `asc_legitimacy`, `confidence`, `supporting_fact_ids`) |
| `integration_status` | `coherent \| compartmentalized \| conflicted \| fragmented` | Final cross-domain coherence classification |
| `unresolved_tension_ids` | `string[]` | References to `tension_log.tension_id` remaining `unresolved` |
| `generated_at` | `timestamp` | Synthesis timestamp |

---

## 5. `<internal_thought>` Bridge to the 3 Stores

During each turn, the single AI agent emits a hidden `<internal_thought>` JSON block aligned directly with the canonical keys above:

```json
<internal_thought>
{
  "current_phase": "Phase 4",
  "turn_neutrality": "defensive",
  "active_hypothesis": "Analytical self-narrative overrides pre-cognitive freeze and immediate emotional suppression",
  "fact_appends": [
    {
      "domain": "self_claim",
      "key_path": "self_claim.conflict_handling",
      "raw_value": "Claims to pause and analyze objectively before reacting",
      "temporal_scope": "present",
      "context_scope": "work"
    },
    {
      "domain": "somatic_cue",
      "key_path": "somatic_cue.conflict_onset",
      "raw_value": "Reports jaw clenching and blank mind before speaking",
      "temporal_scope": "present",
      "context_scope": "family"
    }
  ],
  "dimension_updates": {
    "AB": { "position_score": 78, "confidence": 75 },
    "Processing_Style": { "position_score": 80, "categorical_pole": "analytical", "confidence": 72 },
    "Stress_Response": { "position_score": 20, "categorical_pole": "freeze", "confidence": 82 },
    "RSI": { "position_score": 25, "confidence": 78 }
  },
  "rapport_confidence": 84,
  "integration_status": "compartmentalized",
  "contradiction_detected": {
    "tension_source": "matrix_pair",
    "pair_code": "Processing_Style_x_RSI",
    "description": "Claims analytical step-by-step processing, yet somatic freeze and immediate suppression trigger before thought"
  },
  "selected_strategy": "Approach C - Somatic Bridge (no explicit quoting)",
  "target_12D": "Processing_Style_x_RSI, AB_x_Stress_Response",
  "pacing_state": "normal"
}
</internal_thought>
```

*(Note: `telemetry_summary.idle_break_ignored: true` is respected silently if present; only the single user-facing question generated after `<internal_thought>` is sent to the UI.)*

---

*MirrorBreak Protocol v3.5 — AI Process & 3-Store Internal Data Model*
