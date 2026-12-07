# MirrorBreak Protocol

**Empirical Pattern Deconstruction Model (EPDM)**

A systematic framework for understanding human behavioral patterns through empirical observation and structural analysis.

---

## ⚠️ EPISTEMOLOGICAL CLARIFICATION

**MirrorBreak Protocol is NOT psychometric assessment. MBP is qualitative structural analysis with uncertainty quantification.**

| BUKAN INI ❌ | TAPI INI ✅ |
|--------------|-------------|
| Tes psikometri (MBTI, Big Five, NEO-PI-R) | Wawancara mendalam + pattern recognition |
| Quantitative measurement — angka sebagai truth | Uncertainty quantification — angka sebagai komunikasi ketidakpastian |
| Valid/invalid assessment | Confidence-based interpretation (0-100%) |
| Stable trait measurement | State-dependent structure exposure |
| Score profile | Pattern map + tension analysis |

**Angka dalam MBP (0-100) adalah ordinal ranking untuk komunikasi, bukan interval measurement untuk komputasi.**

---

## Core Philosophy

> **Observe → Hypothesize → Stress-test → Affirm/Reject → Refine → Structural Extract**

MirrorBreak is not about labeling personalities. It's about understanding the adaptive systems that drive human behavior.

**Fundamental Insight:** Every observable pattern is an adaptation to formative pressure. The goal is not to categorize but to reconstruct the logic of adaptation.

---

## Key Principles

1. **Humans are Adaptive Systems** — Not fixed types. What we observe are: adaptations, compensations, defense structures, energy directions.

2. **Every Pattern is an Adaptation** — There's no "bad" trait. Only adaptations to specific pressures.
   - Excessive control → adaptation to uncertainty
   - People pleasing → adaptation to relational threat

3. **Contradiction is More Informative than Consistency** — The system weights higher on: energy shifts, value tensions, narrative inconsistencies. That's where the core structure reveals itself.

4. **12D Matrix as Tension Network** — 12 interpretive lenses intentionally arranged to contradict each other, exposing gaps between claimed identity and operating structure.

5. **Cultural Context Matters** — Behavior is interpreted within its meaning system. What looks like "suppression" in one culture may be "sabar" (virtue) in another.

---

## The v3.5 Single-Agent Exploration Workflow (Phases 1–6)

MirrorBreak v3.5 operates as a **single-agent, state-driven conversational protocol** (see [`questions.md`](./questions.md)) backed by **3 internal stores** (`verbatim_turns`, `fact_dictionary` with scoped non-destructive append, and analytical state `dimension_states` / `hypotheses` / `tension_log` — see [`specs/AI-PROCESS-AND-DATA-MODEL.md`](./specs/AI-PROCESS-AND-DATA-MODEL.md)) and presented through a **single-question seamless UX** (see [`specs/ADAPTIVE-ASSESSMENT-UX.md`](./specs/ADAPTIVE-ASSESSMENT-UX.md)). Before generating each user-facing question, the single agent updates a hidden `<internal_thought>` JSON scratchpad tracking `current_phase`, `turn_neutrality`, `active_hypothesis`, `dimension_updates` (canonical 12D codes with `position_score` & `0–100` integer `confidence`), `rapport_confidence`, `integration_status`, `contradiction_detected`, `selected_strategy`, `target_12D`, and `pacing_state`—delivering only one indirect, story-forcing question per screen (`Continue` button, no phase labels, no overt quoting of prior answers).

> **v3.5 Skip & Untimed Pacing Rule:** No separate Skip or Pause UI buttons and no standalone Phase 0 consent gate (`Q0.7`) are used. Users can skip any question naturally by typing `"aku tidak mau jawab"` (or natural ID/EN equivalents), and because the session is strictly **untimed**, users can rest or stop anytime (`idle_break_ignored: true` prevents untimed rest from being misread as hesitation).

### Phase 1: Core Pattern Exposure (Entry & Baseline)
**Entry: 2–3 Pre-Loaded Opening Probes (0 ms) | AI Autonomy: Moderate | Strategy: Indirect Storytelling**

Phase 1 serves as the natural, non-blocking entry phase (absorbing former Phase 0 context & cultural contrast elements):
- **Instant Opening Baseline (Turns 1–3):** 2–3 pre-loaded baseline questions covering formative emotional atmosphere & handler dynamics, cultural contrast & support topology, and stress reflex & unburdened flow (`0 ms` latency).
- **Adaptive Storytelling Probes:** Triggered when any 12D dimension has `confidence < 60`. The agent selects from 13 indirect storytelling probes (e.g., *Alien Reaction*, *Body Betrayal*, *Swallowed Truth*, *Power Silence*, *Haunting Decision*, *Flow State & Nuance Probe*) anchored to specific memories (`"Kapan terakhir kali..."`) as seamless thematic continuations without quoting prior answers.

---

### Phase 2: Adaptive Probing (Hypothesis Testing)
**AI Autonomy: High | Strategy: Blind Hypothesis Testing**

Tests internal hypotheses without revealing them or labeling the user:
- **Targeted Rules (`2.1–2.6` + `2.6.b`):** Suppression, People-Pleasing, Control Need, Validation Seeking, Perfectionism, Hyper-Independence, and Core Joy Capacity (*The "Light" Base*).
- **Stress Tests (`2.7–2.10`):** Temporal Contradiction, Context Switch, Value-Behavior Gap, and Somatic-Cognitive Split.

---

### Phase 3: Deep Trauma & Adaptation Mining
**AI Autonomy: High | Strategy: Core Vulnerability Extraction**

Explores deeper survival structures when surface patterns are mapped and pacing/rapport confidence allows (`rapport_confidence > 80` for relational wound probes):
- **Targeted Layers (`3.1–3.12`):** Pre-verbal somatic memory, attachment wounds, repetition compulsion, shame core, dissociation patterns, rapport/alliance resistance, implicit family rules, deferred living, protected core, pattern breakdown, trust perimeter, and adaptation cost accounting.

---

### Phase 4: Validation & Contradiction Exposure
**Fixed: 0% | AI Flexible: 100%**

Uses **12D Matrix Tension Pairs** to surface persona-structure gaps with innocent curiosity rather than accusation:
- **6 Approaches:** *Innocent Mirror*, *Genuine Puzzle*, *Somatic Bridge*, *Cost Probe*, *Temporal Question*, and *Resistance Test*.
- **Integration Type Assessment:** Classifies pattern coherence as `Coherent`, `Compartmentalized`, `Conflicted`, or `Fragmented`.

---

### Phase 5: Resource & Resilience (Eksplorasi Kekuatan)
**AI Autonomy: Moderate | Strategy: Active Grounding & Strength Recognition**

Follows deep exploration with active conversational stabilization:
- **Rule 5.1 (Survival Logic Validation):** Recognizes defense mechanisms ("armor") as past protectors.
- **Rule 5.2 (Authentic Core):** Reconnects with unburdened moments of aliveness and flow.
- **Rule 5.3 (Hidden Reservoir):** Surfaces implicit resilience from past challenges.

---

### Phase 6: Closure
**AI Autonomy: Low | Strategy: Grounding & Authority Return**

Ensures a grounded exit without validation-seeking: present-moment somatic grounding, subjective capture, personal resource anchoring, next step, and explicit **Authority Return** (*"Ini eksplorasi—bukan diagnosis. Kamu punya otoritas penuh atas interpretasi dirimu."*).

---

## The 12D Matrix: Persona-Breaking Grid

**12D is NOT a measuring instrument. It is a persona-breaking grid** — interpretive lenses that expose structural tensions when they contradict each other.

### Domain Kognitif
- **AB (Abstraction Bandwidth)**: Concrete (0) ↔ Abstract (100)
- **CDI (Causal Depth Index)**: Surface (0) ↔ Systemic (100)
- **CRF (Cognitive Rigidity/Flexibility)**: Binary (0) ↔ Fluid (100)
- **Processing_Style (Processing Style)**: Intuitive (0) ↔ Analytical (100) · `categorical_pole`: `intuitive | balanced | analytical`

### Domain Emosional
- **EG (Emotional Granularity)**: Low precision (0) ↔ High precision (100)
- **RSI (Regulation Strategy Index)**: Suppress (0) ↔ Express (100)
- **VB (Vulnerability Bandwidth)**: Closed (0) ↔ Authentic (100)
- **Stress_Response (Stress Response)**: Freeze (0) ↔ Fight/Flight (100) · `categorical_pole`: `freeze | fawn | flight | fight | mixed`

### Domain Relasional
- **ARP (Authority Response Pattern)**: Rebellious (0) ↔ Compliant (50) ↔ Dominant (100) · `categorical_pole`: `rebellious | strategic_compliance | compliant | avoidant | dominant`
- **RS (Recognition Sensitivity)**: Low (0) ↔ High (100)
- **COI (Control Orientation Index)**: External (0) ↔ Internal (100)
- **ASC (Adaptive Strength Conversion)**: Glorified Adaptation (0) ↔ Genuine Integrated Strength (100) · `asc_legitimacy`: `unassessed | genuine | glorified`

### 8 Official Tension Pairs (Persona-Breaking)
- **AB × Stress Response** (`AB_x_Stress_Response`): Claim "analytical" vs somatic freeze (pre-cognitive overwhelm)
- **Processing Style × RSI** (`Processing_Style_x_RSI`): Claim "think then feel" vs immediate suppression (intuitive bypass)
- **EG × VB** (`EG_x_VB`): High granularity + low bandwidth = emotional trap
- **RS × ARP** (`RS_x_ARP`): High sensitivity + dominant response = rejection compensation
- **VB × RSI** (`VB_x_RSI`): Low vulnerability + suppression/controlled disclosure = strategic authenticity
- **CDI × COI** (`CDI_x_COI`): Systemic causal awareness + rigid control = intellectualized over-management
- **CRF × AB** (`CRF_x_AB`): Rigid binary framing despite high abstract flexibility claim
- **ASC × Emotional Structure (EG+VB+RSI)** (`ASC_x_Emotional_Structure`): Legitimacy test for glorification defense

---

## Confidence Level: Uncertainty Quantification

**Confidence 0-100% = Seberapa yakin kita dengan interpretasi, bukan seberapa "benar" subjeknya.**

| Confidence | Interpretasi |
|------------|--------------|
| 80-100% | Evidence padat, konsisten, contradictions minimal |
| 60-79% | Evidence cukup, beberapa gaps atau tensions |
| 40-59% | Evidence terbatas, high uncertainty |
| <40% | Insufficient data — butuh lebih banyak probing |

**Key principle:** Confidence rendah = butuh data lebih, bukan "failed".

---

## Cultural Adaptation Framework

MBP recognizes that behavior must be interpreted within its cultural meaning system.

**Open-Ended Cultural Assessment:**
- Parental/family cultural background
- Current residence community norms
- Religious/spiritual intensity and functional role

**Analysis Approach:**
- Map cultural norms (family origin + current)
- Detect deviation: alignment, rebellion, or code-switching
- Interpret within context: "Is this cultural norm or individual defense?"

**⚠️ Religious Context:** Used only as context, never as explanation. Validate spiritual claims against emotional structure (EG, VB, RSI).

---

## Why This Model Works

- Not dependent on single theory
- No claim of universal truth
- Always uses multi-hypothesis approach
- Provides confidence scores (uncertainty quantification)
- Cross-validates via tension network (not internal consistency)
- Replicable
- Testable
- Culturally contextualized

**This isn't mysticism. This is iterative structural modeling with proper epistemological foundation.**

---

## Model Versions

| Version | Name | Status | Description |
|---------|------|--------|-------------|
| v1.0 | EPDM (4 Dimensions) | Legacy (Superseded) | Empirical Pattern Deconstruction Model — 4 domain utama |
| v1.1 | Matrix (12 Sub-Dimensions) | Integrated | Cross-structural sub-dimensions sebagai tension network |
| v2.0–2.1 | Qualitative Reframe | Integrated | Epistemological clarity: NOT psychometrics, uncertainty quantification, cultural adaptation |
| v3.2 | Single-Agent EPDM | Integrated | Single-agent `<internal_thought>` state engine, Phases 0–6 (`Q0.1–Q0.7`), Phase 5 Resource & Resilience |
| **v3.5** | **Seamless Adaptive EPDM** | **✅ Current** | **Phases 1–6 (Phase 0 merged into Phase 1 entry), single-question seamless UX (`"aku tidak mau jawab"` skip, untimed flow, no explicit quoting), plus v3.5+ specs for Linguistic Calibration & Blind Telemetry** ⭐ |

## Repository Structure

```
mirrorbreak-protocol/
├── README.md                                        # This overview
├── questions.md                                     # Canonical v3.5 single-agent prompt/spec (Indonesian) ⭐
├── question-v2.md                                   # Condensed English-framed v3.5 reference
├── specs/                                           # v3.5 Architecture, UX & v3.5+ Plans ⭐
│   ├── AI-PROCESS-AND-DATA-MODEL.md                 # Single-agent loop, 3 internal stores & entity keys ⭐
│   ├── ADAPTIVE-ASSESSMENT-UX.md                    # Single-question UX, skip/untimed rules & anti-leakage
│   ├── LINGUISTIC-CALIBRATION-PLAN.md               # Bilingual (ID/EN) baseline calibration plan (Planning)
│   └── TELEMETRY-AND-SEMANTIC-AWARENESS-PLAN.md     # Deterministic telemetry & Blind Telemetry Rule (Planning)
├── core-model/
│   └── MATRIX-v1.md                                 # 12D Persona-Breaking Grid
├── fundamental-research/
│   ├── EPISTEMOLOGY.md                              # MBP is NOT psychometric assessment ⭐
│   ├── 12D-PHILOSOPHY.md                            # Tension network philosophy
│   ├── CULTURAL-ADAPTATION.md                       # Cultural context framework ⭐
│   ├── MBP-DEFINITION.md                            # Official MBP definition
│   └── 01-psychological-analysis.md                 # Core structural output & analysis model
├── docs/
│   └── PERSONAL-USE.md                              # Guide for consensual personal exploration
└── human-readable-guide/
    ├── 01_what_is_mbp.md                            # Plain-English introduction
    ├── 02_core_philosophy.md                        # Adaptive systems & contradictions
    ├── 03_the_12_dimensions.md                      # Guide to the 12 dimensions
    └── 04_the_6_phases_of_analysis.md               # Guide to v3.5 Phases 1–6
```

---

## Quick Start

### For AI Agent & UX Implementation (v3.5)
1. Use [`questions.md`](./questions.md) as the authoritative system instruction set (includes `<internal_thought>` JSON state format, Phases 1–6 rules, 13 Phase 1 probes, 8 official tension pairs, Integration Type Assessment, and few-shot turn example).
2. Read [`specs/AI-PROCESS-AND-DATA-MODEL.md`](./specs/AI-PROCESS-AND-DATA-MODEL.md) for the single-agent conceptual loop, 3 internal stores (`verbatim_turns`, `fact_dictionary`, `dimension_states`/`hypotheses`/`tension_log`), and entity keys.
3. See [`question-v2.md`](./question-v2.md) if you need a condensed English-framed v3.5 reference.
4. Follow [`specs/ADAPTIVE-ASSESSMENT-UX.md`](./specs/ADAPTIVE-ASSESSMENT-UX.md) for the single-question UI contract, `"aku tidak mau jawab"` skip rule, untimed flow, and anti-leakage / no-quoting invariants.
5. Review the v3.5+ planning specs in [`specs/LINGUISTIC-CALIBRATION-PLAN.md`](./specs/LINGUISTIC-CALIBRATION-PLAN.md) and [`specs/TELEMETRY-AND-SEMANTIC-AWARENESS-PLAN.md`](./specs/TELEMETRY-AND-SEMANTIC-AWARENESS-PLAN.md).

### For Consensual Personal Exploration
See [`docs/PERSONAL-USE.md`](./docs/PERSONAL-USE.md) and the plain-English walkthrough in [`human-readable-guide/01_what_is_mbp.md`](./human-readable-guide/01_what_is_mbp.md).

### For Understanding the Framework
Start with:
1. [`fundamental-research/EPISTEMOLOGY.md`](./fundamental-research/EPISTEMOLOGY.md) — What MBP is and is not
2. [`fundamental-research/12D-PHILOSOPHY.md`](./fundamental-research/12D-PHILOSOPHY.md) — Tension network design
3. [`core-model/MATRIX-v1.md`](./core-model/MATRIX-v1.md) — 12D Persona-Breaking Grid
4. [`questions.md`](./questions.md) — Full v3.5 single-agent Phases 1–6 protocol

---

## Status

✅ **Active Protocol: v3.5 (EPDM)** — Consolidated around seamless single-agent conversational exploration (Phases 1–6) and consensual, non-interventional self-understanding. Not a diagnostic, clinical, or psychometric tool.

---

## License & Attribution

MirrorBreak Protocol is designed for consensual personal exploration and qualitative structural research. It is not intended for diagnosis, clinical intervention, or non-consensual screening.

---

*Built with rigorous empirical methodology. No pseudo-science. No mysticism. Just structural analysis.*

*MirrorBreak Protocol v3.5 — Qualitative Structural Analysis & EPDM Framework*
