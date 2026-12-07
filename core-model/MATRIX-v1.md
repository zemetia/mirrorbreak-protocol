# MBP Matrix

**12 Sub-Dimensi: Persona-Breaking Grid**

---

## ⚠️ PENTING: MBP BUKAN PSIKOMETRI KUANTITATIF

**MBP adalah analisis kualitatif struktural dengan uncertainty quantification.**

| BUKAN INI | TAPI INI |
|-----------|----------|
| Tes psikometri (MBTI, Big Five, dll) | Wawancara mendalam + pattern recognition |
| Skor angka = truth | Angka = estimasi posisi pada spektrum |
| Valid/invalid, understand/don't understand | Confidence level = ketidakpastian interpretasi |
| Measure stable traits | Expose structural tensions & persona cracks |
| Quantitative assessment | Qualitative structural analysis |

**Angka (0-100) adalah ordinal ranking untuk komunikasi, bukan interval measurement untuk komputasi.**

---

## Filosofi 12D: Tension Network untuk Persona-Breaking

**12D Matrix bukan alat ukur.** Ini adalah **12 lensa sengaja dipasang untuk saling patahkan** — ketika dimensi saling kontradiksi, disitulah persona crack terexpose.

```
Dimensi A claim: "Saya analytical, tenang"
    ↓
Dimensi B detect: Somatic freeze dengan onset <200ms
    ↓
Dimensi C detect: Pre-cognitive overwhelm
    ↓
CONTRADICTION = DATA → Persona crack exposed
```

**Kontradiksi bukan error — itu feature.** Cross-validation failure = struktur inti terlihat.

---

## 12 Dimensi Struktural

**Scale 0–100 & Categorical Pole:** `position_score` (`0..100 | null`) adalah posisi estimasi pada spektrum, **bukan nilai absolut**. Untuk dimensi yang memiliki variasi arah kualitatif (`Processing_Style`, `Stress_Response`, `ARP`), sistem juga mencatat `categorical_pole`; untuk `ASC`, sistem mencatat `asc_legitimacy` (`unassessed | genuine | glorified`) — lihat [`specs/AI-PROCESS-AND-DATA-MODEL.md`](../specs/AI-PROCESS-AND-DATA-MODEL.md).

```
0 ──────────────────────────────────────────── 100
Concrete                    Abstract              (AB)
Surface                     Systemic              (CDI)
Binary                      Fluid                 (CRF)
Intuitive                   Analytical            (Processing_Style)
Low precision               High precision        (EG)
Suppress                    Express               (RSI)
Closed                      Authentic             (VB)
Freeze (Immobilization)     Fight/Flight (Mobilization) (Stress_Response)
Rebellious         Compliant (50)       Dominant  (ARP)
Low                         High                  (RS)
External                    Internal              (COI)
Glorified Adaptation        Genuine Strength      (ASC)
```

**Yang lebih penting dari angka:**
- **Supporting evidence** (kutipan internal / `fact_dictionary`, behavioral cues)
- **Interpretation rationale** (kenapa posisi & pole ini dideteksi)
- **Cross-dimension tension** (kontradiksi antar dimensi)

---

### Domain Kognitif

| # | Sub-Dimensi (`dimension_code`) | Spektrum 0–100 & Pole | Fungsi dalam Cross-Validation |
|---|--------------------------------|-----------------------|------------------------------|
| 1 | **Abstraction Bandwidth (`AB`)** | Concrete (0) ↔ Abstract (100) | Validasi claim kognitif vs respons aktual |
| 2 | **Causal Depth Index (`CDI`)** | Surface (0) ↔ Systemic (100) | Deteksi analytical depth atau intellectualization |
| 3 | **Cognitive Rigidity/Flexibility (`CRF`)** | Binary (0) ↔ Fluid (100) | Toleransi ambiguitas — rigid = defense marker |
| 4 | **Processing Style (`Processing_Style`)** | Intuitive (0) ↔ Analytical (100) · `categorical_pole`: `intuitive \| balanced \| analytical` | **Tension detector** — claim vs somatic & emotional bypass evidence |

### Domain Emosional

| # | Sub-Dimensi (`dimension_code`) | Spektrum 0–100 & Pole | Fungsi dalam Cross-Validation |
|---|--------------------------------|-----------------------|------------------------------|
| 5 | **Emotional Granularity (`EG`)** | Low precision (0) ↔ High precision (100) | Awareness vs expression gap detector |
| 6 | **Regulation Strategy (`RSI`)** | Suppress (0) ↔ Express (100) | Defense sophistication marker |
| 7 | **Vulnerability Bandwidth (`VB`)** | Closed (0) ↔ Authentic (100) | Attachment proxy — protectedness level |
| 8 | **Stress Response (`Stress_Response`)** | Freeze / Immobilization (0) ↔ Fight/Flight / Mobilization (100) · `categorical_pole`: `freeze \| fawn \| flight \| fight \| mixed` | **Pre-cognitive truth** — somatic bypass persona |

### Domain Relasional

| # | Sub-Dimensi (`dimension_code`) | Spektrum 0–100 & Pole | Fungsi dalam Cross-Validation |
|---|--------------------------------|-----------------------|------------------------------|
| 9 | **Authority Response Pattern (`ARP`)** | Rebellious (0) ↔ Compliant (50) ↔ Dominant (100) · `categorical_pole`: `rebellious \| strategic_compliance \| compliant \| avoidant \| dominant` | Power dynamics — compensation & submission detector |
| 10 | **Recognition Sensitivity (`RS`)** | Low (0) ↔ High (100) | Validation need — drive tersembunyi |
| 11 | **Control Orientation (`COI`)** | External (0) ↔ Internal (100) | Predictability need — anxiety marker |
| 12 | **Adaptive Strength Conversion (`ASC`)** | Glorified Adaptation (0) ↔ Genuine Integrated Strength (100) · `asc_legitimacy`: `unassessed \| genuine \| glorified` | **Legitimacy test** — genuine vs glorified adaptation |

---

## Confidence Level: Uncertainty Quantification

**Confidence 0–100 (integer) = Seberapa yakin kita dengan interpretasi ini, bukan seberapa "benar" subjeknya.**

| Confidence (`0–100`) | Interpretasi |
|----------------------|--------------|
| 80–100 | Evidence padat, konsisten, contradictions minimal |
| 60–79 | Evidence cukup, beberapa gaps atau tensions |
| 40–59 | Evidence terbatas, high uncertainty |
| < 40 | Insufficient data — butuh lebih banyak probing (`< 60` memicu probing Phase 1) |

**Key principle:** Confidence rendah = oke. Artinya butuh evidence lebih, bukan "failed".

---

## Persona-Breaking: Dimension Pairs (8 Official Tension Pairs)

Pasangan dimensi yang paling powerful untuk expose persona (kode canonical `pair_code` untuk `tension_log`):

| Pair (`pair_code`) | Mekanisme Persona Crack |
|--------------------|------------------------|
| **AB × Stress Response** (`AB_x_Stress_Response`) | Claim "analytical" vs somatic freeze (pre-cognitive overwhelm) |
| **Processing Style × RSI** (`Processing_Style_x_RSI`) | Claim "think then feel" vs immediate suppression (intuitive bypass) |
| **EG × VB** (`EG_x_VB`) | High granularity + low bandwidth = emotional trap (paham tapi nggak bisa ekspresi) |
| **RS × ARP** (`RS_x_ARP`) | High sensitivity + dominant response = dominance sebagai rejection compensation |
| **VB × RSI** (`VB_x_RSI`) | Low vulnerability + suppression/controlled disclosure = strategic authenticity |
| **CDI × COI** (`CDI_x_COI`) | Systemic causal awareness + rigid control = intellectualized over-management |
| **CRF × AB** (`CRF_x_AB`) | Rigid binary framing in specific contexts despite high abstract flexibility claim |
| **ASC × Emotional Structure (EG+VB+RSI)** (`ASC_x_Emotional_Structure`) | Claim "strength from wound" vs emotional structure = glorification defense |

---

## Cross-Validation Failure & v3.5 Integration Types

Ketika 12D tidak bisa diintegrasikan ke satu pola tunggal, Phase 4 v3.5 (`questions.md`) memetakannya melalui **Integration Type Assessment** (`Coherent`, `Compartmentalized`, `Conflicted`, `Fragmented`):

```
Integration Status:
├── Coherent            → Semua dimensi nyambung dan konsisten lintas konteks
└── Tensions Unresolved (Integration Status: FAILED)
    ├── Compartmentalized → Type B: Compartmentalization (split domains tanpa cross-talk)
    │                       & Type C: Context-Dependent Structure (persona beda per konteks)
    ├── Conflicted        → Dua dorongan/bagian internal yang saling bertentangan (terkait Type A: Multiplicity / IFS parts)
    └── Fragmented        → Data antar domain tidak terhubung sama sekali (Type A/B tanpa benang merah)
```

**Failure = finding.** Lebih informatif daripada profile yang dipaksa terlihat rapi.

---

## Contoh Output: Qualitative + Confidence

### Case: "Analytical Professional"

| Dimensi (`dimension_code`) | Position / Pole | Confidence (`0–100`) | Supporting Evidence |
|---|---|---|---|
| `AB` | ~75 | 72 | "Saya suka breaking down complex problems" [line_12]; frequent use of frameworks [line_18] |
| `Processing_Style` | Analytical (~80, `analytical`) | 68 | Self-reported: "I think before I feel" [line_5] |
| `Stress_Response` | Freeze (~15, `freeze`) | 85 | Response delay 3.2s [telemetry]; "tubuh saya langsung kaku" [line_23] |
| `RSI` | Suppress (~20) | 70 | "I manage emotions well" [line_8]; no affective display observed |

**Tension Detected:** `AB_x_Stress_Response` & `Processing_Style_x_RSI` — analytical claim vs pre-cognitive freeze & suppression

**Interpretasi:** Analytical persona = cognitive override of pre-cognitive overwhelm. Somatic truth bypasses conscious narrative.

**Confidence:** 78 — Evidence padat untuk tension ini.

---

## Integrasi dengan Core Model

- **Psychological Analysis** → Mengapa (origin, luka, drive)
- **Matrix** → Bagaimana (cara beroperasi, pola)
- **12D Tension** → **Dimana persona bocor** (kontradiksi expose struktur)

Matrix beroperasi sebagai **koordinat di belakang layar** — pertanyaan natural di depan, tension detection di belakang.

---

*MirrorBreak Protocol v3.5 — Persona-Breaking Grid (Qualitative Structural Analysis)*
*Core 12D Matrix*
