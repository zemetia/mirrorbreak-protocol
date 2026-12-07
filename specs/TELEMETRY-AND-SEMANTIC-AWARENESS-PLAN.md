# Telemetry & Semantic Awareness Plan (v3.5+)

> **Status: Planning / Rencana (Future Implementation — v3.5+ Roadmap)**  
> Dokumen ini adalah spesifikasi perencanaan (*design plan*) untuk pengumpulan telemetri aktivitas pengguna yang deterministik dan kesadaran lintas-sinyal (*cross-signal awareness*) di dalam asesmen berbasis teks. Seluruh mekanisme di dokumen ini tunduk pada **Blind Telemetry Rule** dan prinsip anti-kebocoran pada [`ADAPTIVE-ASSESSMENT-UX.md`](./ADAPTIVE-ASSESSMENT-UX.md).

---

## 1. Latar Belakang: Mengapa Telemetri Dibutuhkan di Medium Teks?

Dalam wawancara tatap muka, analis dapat melihat *micro-hesitation*, jeda napas, atau ketegangan postur saat subjek berkata *"aku baik-baik aja"* (*Somatic-Cognitive Split*). Dalam asesmen berbasis teks yang berjalan secara asinkron tanpa kamera atau audio, sinyal pra-kognitif tersebut tidak terlihat dari teks final semata.

Di medium teks, **proses penyusunan jawaban** (jeda sebelum mengetik, keraguan di tengah kalimat, penghapusan massal, dan revisi kata emosional menjadi kata netral) merupakan ekuivalen digital dari *somatic hesitation*. Namun, data mentah *keystroke* tidak boleh dikirim langsung ke LLM karena berisik, boros token, dan rawan disalahartikan.

---

## 2. Arsitektur 3-Layer: Frontend → Deterministic Backend → AI Input Layer

```
┌────────────────────────────────────────────────────────────────────┐
│ 1. FRONTEND CAPTURE (Browser / Client)                             │
│    - Measure timing & edit counters locally per question screen    │
│    - Optional opt-in client check for semantic_revision_flag       │
│    - Send structured telemetry metrics with Continue submit         │
└─────────────────────────────────┬──────────────────────────────────┘
                                  ▼
┌────────────────────────────────────────────────────────────────────┐
│ 2. DETERMINISTIC BACKEND AGGREGATION                               │
│    - Normalize metrics against user's own session baseline         │
│    - Map raw numbers into discrete categorical summary schema      │
│    - Discard raw keystroke timings from LLM prompt payload         │
└─────────────────────────────────┬──────────────────────────────────┘
                                  ▼
┌────────────────────────────────────────────────────────────────────┐
│ 3. AI INPUT LAYER (<internal_thought> Cross-Signal Awareness)      │
│    - Receives ONLY deterministic summary flags (no raw ms logs)    │
│    - Cross-checks Text + Linguistic Drift + Telemetry Summary      │
│    - Enforces BLIND TELEMETRY RULE in user-facing output           │
└────────────────────────────────────────────────────────────────────┘
```

---

## 3. Sinyal Aktivitas Pengguna (Frontend Capture)

Untuk setiap layar pertanyaan (dari pertanyaan selesai dirender hingga tombol `Continue` ditekan), frontend mencatat metrik berikut:

| Metrik | Definisi | Makna Perilaku Potensial |
|---|---|---|
| `ttft_ms` | *Time to First Typing* — jeda (milidetik) antara pertanyaan tampil hingga ketikan pertama | Latensi pemrosesan emosional / keterkejutan kognitif atau pencarian jawaban "aman" |
| `compose_duration_ms` | Total durasi penyusunan dari ketikan pertama hingga klik `Continue` | Total beban kognitif/emosional saat merangkai narasi |
| `typing_speed_cps` | Kecepatan mengetik efektif (*characters per second*) | Ketenangan aliran cerita vs ketegangan / kehati-hatian berlebih |
| `mid_typing_pauses` | Jumlah & total durasi jeda panjang (mis. `> 2000 ms`) di tengah pengetikan | *Mid-sentence freeze*, penyensoran diri (*self-editing*), atau konflik internal saat kalimat hampir terucap |
| `backspace_ratio` | Rasio karakter yang dihapus terhadap total karakter yang diketik | Tingkat *filtering*, koreksi berulang, atau perfeksionisme narasi |
| `burst_delete_count` | Jumlah kejadian penghapusan cepat beruntun (mis. menghapus ≥ 15 karakter atau satu klausa sekaligus) | Indikator kuat penarikan diri (*retraction*) setelah sempat menuliskan sesuatu yang terlalu jujur/raw |
| `semantic_revision_flag` *(Optional, Privacy-Consented)* | Penanda boolean/kategorikal jika pengguna sempat mengetik kata/frasa bermuatan emosional tinggi lalu menggantinya menjadi kata netral/minimizer sebelum mengirim | Indikasi langsung *self-censorship* (e.g., mengetik *"marah/takut"* lalu menghapus dan mengirim *"biasa aja"*) |

### Batasan Privasi untuk `semantic_revision_flag`
- **Strictly Opt-In:** Hanya aktif jika pengguna memberikan persetujuan eksplisit di awal sesi (privacy consent).
- **Zero Raw Draft Retention:** Evaluasi dilakukan secara lokal/ephemeral untuk menghasilkan flag kategorikal saja (mis. `true` / `"emotional_to_neutral"`). Teks draft yang dihapus **tidak disimpan** dan **tidak dikirim** ke LLM agar privasi pikiran yang batal diucapkan tetap terlindungi.
- **Untimed Compatibility:** Karena sesi MBP v3.5 bersifat **untimed** (user boleh beristirahat kapan saja), jeda super panjang (mis. `ttft_ms > 60000 ms` atau tab tidak aktif / `document.hidden`) harus ditandai terpisah sebagai `idle_break_ignored: true` (`latency_status: "idle_break_ignored"`) oleh backend agar waktu istirahat user tidak salah dibaca sebagai "hesitation trauma".

---

## 4. Deterministic Summary Schema (Input ke LLM)

Backend melakukan agregasi deterministik dengan membandingkan metrik giliran aktif terhadap **baseline kecepatan & gaya mengetik user sendiri** (yang terbentuk pada Turns 1–3), lalu mengirim **ringkasan kategorikal** berikut ke AI Input Layer—**bukan** angka mentah keystroke:

```json
{
  "telemetry_summary": {
    "latency_status": "baseline | fast | delayed | prolonged_hesitation | idle_break_ignored",
    "edit_friction": "low | moderate | high | heavy_self_censorship",
    "pacing_anomaly": "none | mid_sentence_freeze | rushed_deflection | extended_pause",
    "idle_break_ignored": false,
    "language_shift_flags": [
      "semantic_revision_detected",
      "id_to_en_switch",
      "minimizer_added"
    ]
  }
}
```

### Aturan Pemetaan Deterministik (Contoh Threshold Relatif)
- **`idle_break_ignored` & `latency_status`**:
  - `idle_break_ignored: true` (`latency_status: "idle_break_ignored"`): tab sempat kehilangan fokus / durasi melebihi ambang istirahat (mis. `> 60s` tanpa aktivitas) → diabaikan sebagai sinyal psikologis agar istirahat *untimed* tidak dianggap *hesitation*.
  - `fast`: `ttft_ms` jauh lebih cepat dari baseline pribadi bersamaan dengan jawaban singkat (*deflection* otomatis).
  - `baseline`: berada dalam rentang normal pengguna.
  - `delayed`: `ttft_ms` `1.75x – 3x` lebih lama dari baseline pribadi.
  - `prolonged_hesitation`: `ttft_ms` `> 3x` baseline pribadi (tanpa status idle tab).
- **`edit_friction`**:
  - `low`: `backspace_ratio` rendah & `burst_delete_count == 0`.
  - `moderate`: revisi editorial wajar.
  - `high`: `backspace_ratio` melonjak di atas baseline atau `burst_delete_count >= 1`.
  - `heavy_self_censorship`: `burst_delete_count >= 2` atau kombinasi `high backspace_ratio` + `semantic_revision_flag == true`.
- **`pacing_anomaly`**:
  - `none`: aliran mengetik konsisten dengan baseline.
  - `mid_sentence_freeze`: terdeteksi `mid_typing_pauses` berulang di tengah pengetikan.
  - `rushed_deflection`: `compose_duration_ms` sangat pendek + kalimat pendek/minimizer pada topik sensitif.
  - `extended_pause`: jeda panjang sebelum pengiriman final (sering terjadi tepat sebelum klik `Continue`).
- **`language_shift_flags`**: Array flag diskrit gabungan sinyal telemetri & pre-parser linguistik (mis. `semantic_revision_detected`, `id_to_en_switch`, `minimizer_added`, `agency_drop`).

---

## 5. AI Agent Cross-Signal Awareness

Di dalam `<internal_thought>`, AI menggabungkan 3 sumber bukti:
1. **Submitted Text Content** (apa yang ditulis)
2. **Linguistic Drift** (bagaimana gaya bahasa bergeser dibanding baseline — [`LINGUISTIC-CALIBRATION-PLAN.md`](./LINGUISTIC-CALIBRATION-PLAN.md))
3. **Telemetry Summary** (`latency_status`, `edit_friction`, `pacing_anomaly`, `language_shift_flags`)

### 5.1 Mendeteksi *Text–Telemetry Gap* (Ekuivalen *Somatic-Cognitive Split*)
Dalam medium teks, **Text–Telemetry Gap** terjadi ketika isi teks final terlihat tenang, singkat, atau meremehkan masalah, tetapi `telemetry_summary` menunjukkan gesekan penyusunan yang tinggi.

**Contoh Pola Cross-Signal di `<internal_thought>`:**
```json
<internal_thought>
{
  "current_phase": "Phase 4",
  "turn_neutrality": "defensive",
  "active_hypothesis": "Conflict avoidance masked by 'chill' persona",
  "dimension_updates": {
    "RSI": { "position_score": 20, "confidence": 84 },
    "Stress_Response": { "position_score": 25, "categorical_pole": "freeze", "confidence": 79 }
  },
  "rapport_confidence": 82,
  "integration_status": "compartmentalized",
  "contradiction_detected": "Text–Telemetry Gap: User submits 'biasa aja kok, not a big deal' while telemetry shows prolonged_hesitation + heavy_self_censorship + mid_sentence_freeze",
  "selected_strategy": "Phase 4 Approach C - Somatic Bridge (gentle situational framing, NO telemetry mention)",
  "target_12D": "AB_x_Stress_Response, Processing_Style_x_RSI",
  "pacing_state": "soft_pivot",
  "telemetry_signal": {
    "latency_status": "prolonged_hesitation",
    "edit_friction": "heavy_self_censorship",
    "pacing_anomaly": "mid_sentence_freeze",
    "idle_break_ignored": false,
    "language_shift_flags": ["semantic_revision_detected", "minimizer_added"]
  }
}
</internal_thought>
```

### 5.2 Bagaimana AI Merespons Cross-Signal Secara Aman?
- **Penyesuaian Confidence & Hipotesis:** *Text–Telemetry Gap* menaikkan bobot hipotesis adanya proteksi/supresi (`RSI`, `VB`, `Stress Response`), namun tetap diperlakukan sebagai **hipotesis** (bukan bukti absolut karena gangguan eksternal tetap mungkin terjadi).
- **Penyesuaian Pacing:** Jika `edit_friction == "heavy_self_censorship"` terjadi berturut-turut, AI menurunkan tekanan pertanyaan (*soften*) atau berpindah ke pendekatan tidak langsung (mis. metafora, skenario pihak ketiga, atau Phase 5 grounding) alih-alih mendesak lebih dalam.

---

## 6. The Blind Telemetry Rule (Aturan Keras Anti-Kebocoran)

> **INVARIANT MUTLAK:** AI **DILARANG KERAS** menyebut, menyiratkan, atau menunjukkan kesadaran terhadap kecepatan mengetik, jeda berpikir, jumlah hapus (*backspace*), revisi kata, atau waktu respons pengguna.

| Terlarang (Melanggar Blind Telemetry) ❌ | Diperbolehkan (Menggunakan Sinyal Secara Diam-Diam) ✅ |
|---|---|
| *"Kamu terlihat ragu dan lama mengetik jawaban ini..."* | *(Menggunakan skenario tematik yang lebih lembut atau berpindah sudut pandang)* |
| *"Kenapa tadi kamu sempat menghapus tulisanmu sebelum menjawab?"* | *"Dalam situasi seperti itu, hal apa yang paling sering terasa sulit untuk diucapkan secara langsung?"* |
| *"Responmu cepat banget kali ini, seperti menghindar ya?"* | *"Kalau situasinya terjadi mendadak tanpa sempat dipikirkan, bagian mana yang biasanya paling terasa di tubuh?"* |

**Mengapa aturan ini krusial?** Begitu pengguna tahu aktivitas mengetiknya diawasi, rasa aman psikologis runtuh dan pengguna akan menyusun jawaban di aplikasi lain (copy-paste) atau berhenti berekspresi secara jujur. Telemetri adalah **kompas internal** agen, bukan materi percakapan.

---

*MirrorBreak Protocol v3.5+ — Telemetry & Semantic Awareness Plan (Planning Document)*
