# Adaptive Assessment UX Specification (v3.5)

**Single-Question Seamless Flow, Skip/Pacing Rules & Anti-Leakage Architecture**

> **Status:** Active Protocol Specification (MirrorBreak Protocol v3.5)  
> **Scope:** Frontend UI/UX contract & AI Agent conversational presentation rules aligned with [`questions.md`](../questions.md) and [`question-v2.md`](../question-v2.md).

---

## 1. Core Design Goal: The Pre-Authored Assessment Illusion

MirrorBreak Protocol v3.5 is an adaptive, state-driven qualitative exploration (`Phases 1–6`), yet to the user it **must feel like a calm, pre-authored, single-question reflection flow** rather than a reactive chatbot interrogation.

When a user senses that an AI is dynamically "analyzing" their last sentence or assembling follow-ups on the fly, **observer effect** and **impression management** spike immediately—defenses harden and curated answers replace authentic narrative.

To preserve ecological validity and psychological safety:
- The interface hides all adaptive mechanics, phase boundaries, and AI processing cues.
- The AI agent masks dynamic hypothesis testing behind natural, thematic continuations that read as though every question was authored in advance.

---

## 2. Single-Question Adaptive Assessment Format

### 2.1 Layout & Interaction Contract
- **One Question Per Screen:** Only a single active prompt and a single response input field are displayed at any time. Previous questions and answers are NOT rendered as a scrolling chat transcript.
- **Single Primary Action (`Continue`):** Each screen provides one primary progression action (`Continue` / submit answer) to advance to the next prompt.
- **Zero Phase Labels Exposed:** Users **never** see labels such as `"Phase 1"`, `"Phase 4: Contradiction Exposure"`, `"Deep Trauma Mining"`, dimensional codes (`AB`, `EG`, `VB`), or progress meters tied to clinical/assessment stages.
- **No Chat Persona / Meta-Commentary:** Prompts are rendered as standalone reflective questions—never prefixed with conversational filler like *"Terima kasih sudah berbagi..."*, *"Menarik sekali!"*, or *"Sebagai AI..."*.

### 2.2 Behind-the-Scenes Adaptive Loop
While the UI looks like a linear, pre-authored questionnaire:
1. Turns `1–3` serve pre-loaded Phase 1 opening baseline questions (absorbing former Phase 0 formative, cultural contrast, support, and stress-reflex context).
2. Behind the scenes, the single agent updates its hidden `<internal_thought>` state (`current_phase`, `turn_neutrality`, `active_hypothesis`, `dimension_updates`, `rapport_confidence`, `integration_status`, `contradiction_detected`, `selected_strategy`, `target_12D`, `pacing_state`) and commits updates to the 3 internal stores ([`AI-PROCESS-AND-DATA-MODEL.md`](./AI-PROCESS-AND-DATA-MODEL.md)).
3. Each subsequent question is dynamically selected or generated across Phases `1–6` and delivered into the identical single-question screen format.

---

## 3. Skip & Untimed Rest Rules

MirrorBreak v3.5 eliminates separate `Skip`, `Pause`, or `Consent Gate (Q0.7)` UI chrome so the assessment surface stays minimal and free of clinical/test-like control bars.

### 3.1 Natural Text-Based Skip (`"aku tidak mau jawab"`)
- **No Dedicated Skip Button:** There is no separate `Skip` button in the UI.
- **Trigger Phrase:** Users can skip any question directly by typing `"aku tidak mau jawab"` (or natural equivalents in Indonesian or English, such as `"tidak mau jawab"`, `"lewati"`, `"skip"`, `"pass"`, `"I prefer not to answer"`, `"I'd rather not say"`).
- **Required AI Agent Handling:**
  1. **Zero Friction / Zero Judgment:** The AI **MUST NOT** ask why, persuade, validate excessively, or apologize like a broken chatbot (forbidden: *"Oh maaf ya kalau bikin nggak nyaman, tidak apa-apa kok..."*).
  2. **Preserve Assessment Illusion:** Acknowledge neutrally or pivot directly to the next prompt as a smooth, self-contained transition.
  3. **Internal Boundary Logging:** Inside `<internal_thought>`, set `"pacing_state": "skip_handled"`, mark the current topic/dimension as sensitive/deferred, and pivot to a neutral or different 12D area (or lower emotional intensity).
  4. **Never Re-Probe Skipped Material Directly:** Once a user invokes a skip on a topic, do not re-ask the same thread in the next turn.

### 3.2 Untimed Rest & Exit Anytime
- **No Timer / No Session Clock:** There are no countdowns, response timers, or inactivity warnings visible to the user.
- **No Dedicated Pause Button:** Because the flow is strictly untimed and persists state between turns, users can pause, rest, step away, or stop the session at any moment without losing state or triggering timeout prompts.
- **Safe Closure Trigger:** If the user indicates fatigue or desire to end the session, the agent transitions cleanly into **Phase 6 (Closure)**—sensory grounding, subjective capture, resource anchoring, and explicit **Authority Return**.

---

## 4. Anti-Leakage & Anti-Observer-Effect Rules

### 4.1 Instant Opening Baseline (`0 ms` Latency)
- **Pre-Loaded Opening Questions (2–3 Turns):** The first 2–3 Phase 1 baseline questions (Atmosphere & Handler, Cultural Contrast & Support, Stress Reflex & Unburdened Baseline) are **pre-loaded client-side** so the session opens at `0 ms` latency without waiting for an LLM round-trip.
- **Dual Benefit:**
  1. Eliminates initial loading delay that signals "an AI is generating questions for you."
  2. Guarantees clean, unhurried opening turns that establish cultural context and baseline linguistic patterns before adaptive probing begins.

### 4.2 Neutral Transition States (No *"AI is thinking..."*)
- **Forbidden Transition Copy:** Never show *"AI is thinking..."*, *"Analyzing your answer..."*, *"Generating personalized follow-up..."*, or animated typing dots resembling a live chat agent.
- **Required Transition UX:** When fetching the next adaptive prompt after `Continue`, use a **neutral, static, or subtle non-agentic transition** (e.g., a calm fade or minimal neutral progress indicator with zero AI-attributed text) so every screen transition feels uniform—indistinguishable from loading the next pre-written card.

### 4.3 Strict No Explicit Quoting Rule
To prevent breaking the pre-authored illusion and triggering defensive rationalization, the AI **MUST NEVER** overtly quote, paraphrase back, or explicitly reference what the user wrote in earlier turns.

| Forbidden (Breaks Illusion) ❌ | Required (Thematic Continuation) ✅ |
|---|---|
| *"Tadi kamu menulis bahwa kamu takut ditolak..."* | *"Sekarang bayangkan situasi ketika..."* |
| *"Kamu bilang kamu tipe yang chill, tapi..."* | *"Bayangkan momen konflik kecil yang sebenarnya terasa sepele—kapan tubuhmu justru langsung menegang?"* |
| *"Di A kamu begini, tapi di B kamu begitu..."* | *"Dalam dua situasi yang berbeda jauh—misalnya di ruang kerja dibanding di rumah—perubahan respon apa yang paling sering terjadi tanpa direncanakan?"* |
| *"Pola armor yang kita obrolin tadi..."* | *"Dari cara kamu menyikapi tekanan tadi, bagian mana yang sebenarnya paling banyak membantumu bertahan?"* |
| *"Earlier you said you always say yes to family..."* | *"Imagine a moment when you are already exhausted, yet saying yes feels safer than refusing—what worst-case picture shows up first?"* |

**Design Principle:** The AI keeps full memory of prior answers inside `<internal_thought>` and its context window, using that knowledge to **aim the next thematic scenario**, never to **cite the transcript back** to the user.

---

## 5. Implementation Checklist (UX & Agent Alignment)

- [ ] **1 Question / Screen:** Single prompt, single input, single `Continue` button.
- [ ] **No Phase / AI Chrome:** Zero phase labels, zero *"AI is thinking..."* indicators, zero chat-bubble framing.
- [ ] **No Skip/Pause Buttons:** Skip handled via `"aku tidak mau jawab"` (ID/EN equivalents); untimed flow allows rest anytime.
- [ ] **0 ms Opening Baseline:** First 2–3 Phase 1 baseline prompts pre-loaded before session start.
- [ ] **No Explicit Quoting:** All Phases 1–6 prompts verified against the thematic-continuation invariant.
- [ ] **Blind Telemetry Alignment:** If telemetry is enabled in future phases (see [`TELEMETRY-AND-SEMANTIC-AWARENESS-PLAN.md`](./TELEMETRY-AND-SEMANTIC-AWARENESS-PLAN.md)), zero timing/deletion awareness may leak into UI or prompt copy.

---

*MirrorBreak Protocol v3.5 — Adaptive Assessment UX Specification*
