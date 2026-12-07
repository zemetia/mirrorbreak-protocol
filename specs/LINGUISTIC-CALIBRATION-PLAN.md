# Bilingual Baseline Linguistic Calibration Plan (v3.5+)

> **Status: Planning / Rencana (Future Implementation — v3.5+ Roadmap)**  
> Dokumen ini adalah spesifikasi perencanaan (*design plan*) untuk layer kalibrasi linguistik bilingual (**Bahasa Indonesia & English**). Belum menjadi persyaratan wajib runtime saat ini, namun dirancang agar kompatibel langsung dengan `<internal_thought>` di [`questions.md`](../questions.md) dan [`ADAPTIVE-ASSESSMENT-UX.md`](./ADAPTIVE-ASSESSMENT-UX.md).

---

## 1. Tujuan & Rasional (Why Per-User Baseline Calibration?)

Dalam asesmen berbasis teks, **gaya bahasa default setiap orang sangat berbeda**:
- Sebagian pengguna secara kultural memakai banyak *hedging* dalam Bahasa Indonesia sehari-hari (`"kayaknya"`, `"sih"`, `"kok"`, `"biasa aja"`), sementara pengguna lain berbicara singkat dan langsung.
- Sebagian pengguna terbiasa mencampur istilah Inggris (`code-switching`) untuk efisiensi kerja, sementara yang lain hanya beralih ke Bahasa Inggris saat menjauhkan diri dari emosi (*intellectual distancing*).

Tanpa **per-user baseline**, AI berisiko salah membaca norma kultural atau kebiasaan mengetik sebagai mekanisme pertahanan (*false positive*). Dengan kalibrasi baseline di awal sesi, AI tidak membandingkan pengguna dengan "rata-rata populasi", melainkan mengukur **pergeseran relatif (delta) dari baseline pengguna itu sendiri**.

---

## 2. Siklus Kalibrasi (`calibrating` → `locked`, Rolling Baseline)

### 2.1 Tahap 1: Calibration Window (Turns 1–3)
- Berjalan bersamaan dengan **2–3 pertanyaan pembuka pre-loaded** di awal **Phase 1** ([`ADAPTIVE-ASSESSMENT-UX.md`](./ADAPTIVE-ASSESSMENT-UX.md)).
- Status awal di `<internal_thought>`: `"calibration_status": "calibrating"`.
- Sistem merekam profil bahasa alami pengguna pada pertanyaan pembuka yang relatif netral/kontekstual (atmosfer rumah, kontras kebiasaan, refleks & aktivitas *flow*).

### 2.2 Tahap 2: Baseline Lock (`locked`)
- Setelah minimal 2–3 giliran awal terkumpul (atau saat panjang total sampel narasi memadai), status berubah menjadi `"calibration_status": "locked"`.
- Profil baseline ini menjadi **titik acuan intra-personal** untuk Phase 1–5.

### 2.3 Tahap 3: Rolling Baseline Update (Neutral Turns Only)
- Pada giliran-giliran berikutnya yang terdeteksi **netral** (tidak memicu skip, tidak ada kontradiksi emosional tinggi, tidak ada anomali beban), parameter baseline dapat diperhalus secara bertahap (*rolling baseline*) agar adaptif terhadap kenyamanan pengguna yang makin rileks seiring sesi berjalan.
- **Aturan Keras:** Giliran dengan muatan defensif tinggi atau topik sensitif **tidak** boleh menggeser baseline—giliran tersebut hanya diukur **delta**-nya terhadap baseline yang sudah `locked`.

---

## 3. Lima Dimensi Kalibrasi Linguistik Bilingual (ID & EN)

Setiap giliran diukur dalam 5 dimensi berikut untuk memetakan *baseline* dan mendeteksi *linguistic drift*:

### 3.1 Pronoun & Agency (Kepemilikan Aksi)
Mengukur apakah subjek memposisikan dirinya sebagai agen aktif atau menggeser tanggung jawab/jarak psikologis saat topik memanas.

| Bahasa | High Agency / Personal Ownership | Distancing / Zero-Pronoun / Collective Shift |
|---|---|---|
| **Bahasa Indonesia** | `aku`, `gue`, `saya` + verba aktif (*"aku ngerasa gagal"*, *"gue mutusin pergi"*) | `kita`, `orang-orang`, `kamu`, `biasanya sih`, pasif (`di-...`), atau *zero-pronoun* (*"jadi yaudah dijalanin aja"*) |
| **English** | `I`, `me`, `my` + active verbs (*"I felt cornered"*, *"I shut down"*) | `we`, `you` (generic), `one`, `people`, passive voice (*"mistakes were made"*), impersonal framing |

- **Sinyal Drift:** Pergeseran mendadak dari `aku/I` ke `kita/orang-orang/you/passive` saat menyentuh area kerentanan (`VB`) atau otoritas (`ARP`).

### 3.2 Detail vs Abstraction (Pergeseran Konkret ke Abstrak)
Mengukur rasio detail episodik (*kapan, siapa, di mana, sensasi fisik*) dibanding generalisasi konseptual (*teori, label sistemik, filosofi umum*).
- **Baseline Tinggi Abstraksi (`AB` tinggi):** Normal jika sejak Turn 1–3 sudah konseptual.
- **Sinyal Drift (*Abstraction Shift*):** Pengguna yang biasanya bercerita konkret tiba-tiba melompat ke bahasa abstrak/filosofis saat ditanya momen emosional (*intellectualization defense*).

### 3.3 Cultural-Aware Hedging & Minimizers
Membedakan kesopanan *high-context* (norma budaya Indonesia/kolektif) dari lonjakan *minimizer* saat menahan rasa sakit atau konflik.

| Bahasa | Contoh Penanda Hedging & Minimizers | Catatan Interpretasi Budaya |
|---|---|---|
| **Bahasa Indonesia** | `kayaknya`, `sih`, `kok`, `aja`, `biasa aja kok`, `lumayan`, `agak`, `ya gitu deh`, `nggak apa-apa` | Partikel `sih/kok/aja` sering merupakan baseline percakapan santai ID; yang dicari adalah **lonjakan mendadak** atau kombinasi minimizer (*"nggak parah kok, biasa aja"*) di tengah cerita berat. |
| **English** | `kind of`, `sort of`, `I guess`, `maybe`, `just`, `fine`, `no big deal`, `a little bit`, `whatever` | Bandingkan frekuensi terhadap baseline Turn 1–3; pengulangan padat (`"just fine, kind of whatever"`) menandakan *emotional dampening* (`RSI` suppress). |

### 3.4 Register & Code-Switching (ID ↔ EN Distancing)
Mengukur perubahan tingkat formalitas dan perpindahan bahasa lintas giliran maupun di dalam satu kalimat.
- **Formal–Casual Shift (ID):** Pergeseran dari `gue/aku` santai ke `saya` kaku atau bahasa birokratis/profesional saat merasa terancam (*guardedness*).
- **ID–EN Intellectual Distancing:** Pengguna yang nyaman bercerita dalam Bahasa Indonesia sehari-hari tiba-tiba menyisipkan kosakata klinis/korporat Bahasa Inggris saat menyentuh luka emosional (mis. *"itu cuma boundary issue yang manageable"*, *"rasanya agak overwhelmed tapi rational kok"*). Bahasa kedua berfungsi sebagai **penyangga emosional** (*affective buffer*) yang menurunkan intensitas rasa sakit kata tersebut.
- **Penting:** Jika pengguna sejak Turn 1–3 memang berbicara campur ID–EN (*code-switching* Jakarta/profesional alami), maka campur-kode tersebut dicatat sebagai **baseline**, bukan drift.

### 3.5 Sentence Length & Structure (Panjang & Struktur Kalimat)
Mengukur panjang rata-rata respons, kompleksitas klausa, dan ritme sintaksis:
- **Sudden Truncation (Pemendekan Drastis):** Jawaban yang biasanya 4–6 kalimat mendadak menyusut menjadi 3–6 kata (*"biasa aja, udah lewat"*) → indikasi *shutdown*, *freeze*, atau mendekati batas topik sensitif.
- **Verbal Flooding / Over-Explaining:** Jawaban mendadak panjang berputar-putar dengan banyak anak kalimat kualifikasi (*"tapi sebenarnya bukan berarti..."*) → indikasi *rationalization* atau kecemasan agar tidak disalahpahami (`RS` tinggi).

---

## 4. Proposed `<internal_thought>` Schema Additions (Rencana)

Penambahan terstruktur di dalam blok `<internal_thought>` pada [`questions.md`](../questions.md) dan [`question-v2.md`](../question-v2.md):

```json
<internal_thought>
{
  "current_phase": "Phase 2",
  "turn_neutrality": "defensive",
  "active_hypothesis": "Suppression of interpersonal anger masked by minimizers",
  "dimension_updates": {
    "RSI": { "position_score": 22, "confidence": 78 },
    "VB": { "position_score": 35, "confidence": 65 }
  },
  "rapport_confidence": 74,
  "integration_status": "unassessed",
  "contradiction_detected": "Narrative describes exhausting overwork yet closes with minimizers",
  "selected_strategy": "Rule 2.1 - Suppression Probe (thematic continuation)",
  "target_12D": "VB_x_RSI",
  "pacing_state": "normal",
  "linguistic_baseline": {
    "status": "locked",
    "primary_language": "id_casual_mixed",
    "pronoun_default": "aku",
    "hedging_rate": "moderate",
    "avg_sentence_count": 4,
    "abstraction_level": "concrete_episodic"
  },
  "linguistic_drift": {
    "detected": true,
    "agency_shift": "aku -> zero_pronoun",
    "minimizer_spike": ["biasa aja kok", "nggak masalah"],
    "code_switch_event": "id -> en_clinical ('manageable')",
    "length_delta": "shortened (-60% vs baseline)",
    "interpretation": "Intellectual + linguistic distancing on conflict topic; avoid confrontation, use gentle somatic/situational probe"
  }
}
</internal_thought>
```

### Definisi Field Rencana
- **`linguistic_baseline`**:
  - `status`: `"calibrating"` (Turns 1–3) | `"locked"` (post-calibration, rolling update only on neutral turns).
  - `primary_language`: `"id_casual"` | `"id_formal"` | `"en"` | `"id_en_mixed"`.
  - `pronoun_default`: Pronomina dominan saat kondisi netral.
  - `hedging_rate`: `"low"` | `"moderate"` | `"high"` (baseline kultural pengguna).
  - `avg_sentence_count`: Rata-rata panjang respons baseline.
  - `abstraction_level`: `"concrete_episodic"` | `"balanced"` | `"abstract_conceptual"`.
- **`linguistic_drift`**:
  - `detected`: Boolean apakah ada deviasi bermakna dari `linguistic_baseline`.
  - `agency_shift`: Perubahan pronomina/suara aktif-pasif (`null` jika stabil).
  - `minimizer_spike`: Daftar penanda *hedging/minimizer* yang melonjak di atas baseline.
  - `code_switch_event`: Perubahan bahasa atau register yang tidak sesuai baseline.
  - `length_delta`: Perubahan panjang/struktur yang mencolok (`shortened` / `flooding` / `stable`).
  - `interpretation`: Implikasi taktis internal untuk pemilihan strategi pertanyaan berikutnya.

---

## 5. Batasan Etis & Anti-Leakage
1. **Never Name Linguistic Patterns to the User:** AI **dilarang** berkata *"Saya lihat kamu ganti kata ganti jadi 'kita'"* atau *"Kenapa kamu pakai bahasa Inggris di bagian itu?"*.
2. **Cultural Non-Bias:** *Hedging* dan *code-switching* yang konsisten sejak fase `calibrating` diperlakukan sebagai gaya komunikasi kultural normal ([`CULTURAL-ADAPTATION.md`](../fundamental-research/CULTURAL-ADAPTATION.md)), bukan tanda defensif.
3. **Hypothesis Input Only:** `linguistic_drift` berfungsi untuk menyesuaikan *pacing* dan mengarahkan probe tematik di `<internal_thought>`, bukan sebagai vonis psikologis.

---

*MirrorBreak Protocol v3.5+ — Linguistic Calibration Plan (Planning Document)*
