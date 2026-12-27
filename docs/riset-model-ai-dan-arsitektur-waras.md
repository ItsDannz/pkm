# Riset Model AI dan Rancangan Arsitektur Sistem WARAS

**Proyek:** WARAS — PKM-PM  
**Fokus:** Chatbot/asisten percakapan kesehatan yang menerima input teks dan suara, bahasa Indonesia + bahasa daerah (Jawa atau Madura)  
**Tanggal:** 26 Desember 2026  
**Status:** draft riset untuk diskusi tim, bukan rekomendasi final sebelum uji data lapangan

> **Keputusan tim (26 Desember 2026):** bahasa yang dipilih adalah **Bahasa Madura**. Bagian tentang Bahasa Jawa di dokumen ini dipertahankan sebagai pembanding/arsip. Rencana operasional untuk Madura ada di `rencana-waras-bahasa-madura.md`.

> **Asumsi:** sistem ini adalah **media pendukung program pemberdayaan kader**. Bukan diagnosis, bukan pemberi dosis obat, bukan pengganti petugas. Keputusan klinis tetap pada tenaga kesehatan.

---

## 0. Ringkasan Rekomendasi

### 0.1 Stack yang disarankan

| Lapisan | Pilihan utama — **Jawa** | Pilihan utama — **Madura** | Catatan |
|---|---|---|---|
| **ASR** (suara → teks) | **BuzzASR/javanese** (Whisper large-v3 fine-tune) atau **Omnilingual ASR 1B `jav_Latn`** | **MMS-1B-all `mad`** atau **Omnilingual ASR 300M/1B `mad_Latn`** | Jawa punya model lebih matang; Madura harus uji ketat |
| **Fallback ASR** | Whisper large-v3 / Omnilingual 1B | MMS 1B / Omnilingual 1B | Jangan pakai Whisper untuk Madura |
| **LLM teks** | **Qwen3-4B/8B** (Jawa & Indonesia) atau **Komodo-7B-Instruct** | **Komodo-7B-Instruct** | Komodo mendukung Jawa & Madura; Qwen3 tidak mencantumkan Madura |
| **Retrieval** | **BM25/FTS5 + BGE-M3** (hybrid) | Sama | Korpus 100–150 entri; exact/fuzzy wajib |
| **TTS/audio** | Rekaman penutur asli + **MMS-TTS `jav`** (eksperimental) | Rekaman penutur asli + **MMS-TTS `mad`** (eksperimental) | Rekaman lebih aman untuk frasa penting |
| **Safety** | Rules + template + retrieval-only; LLM opsional | Sama | Red flag → eskalasi; dosis → "tanyakan petugas" |
| **Deployment** | Server lokal 1×GPU 16–24GB; PWA/Android | Sama | Model 30B tidak diperlukan |

### 0.2 Prinsip desain

1. **Retrieval-first, bukan LLM-first.** Jawaban harus berasal dari korpus klinis tervalidasi; LLM hanya menyusun kalimat, bukan sumber pengetahuan.
2. **Teks-first, suara opsional.** Input suara berguna, tetapi untuk lansia/bising/daerah, keandalan belum tentu; sediakan fallback teks.
3. **Kecil, spesialis, dan terukur.** Model 0,3B–7B lebih realistis daripada model 30B; pilih berdasarkan uji WER/retrieval, bukan ukuran.
4. **Safety by design.** Red flag, dosis, diagnosis, data pribadi ditangani aturan deterministik.
5. **Offline-first.** Inti sistem (kamus, retrieval, template, audio) harus tetap jalan tanpa internet.
6. **Manusia tetap di loop.** Kader/petugas mengonfirmasi; output selalu punya disclaimer dan tombol eskalasi.

### 0.3 Yang **tidak** disarankan

| Model/pendekatan | Alasan |
|---|---|
| Whisper large-v3 **zero-shot** untuk Jawa | WER Jawa masih sangat tinggi; perlu fine-tune |
| Whisper untuk **Madura** | Tidak ada kode bahasa Madura di tokenizer Whisper |
| Qwen3-Omni 30B-A3B | 30B+ parameter, tidak mendukung suara Jawa/Madura, terlalu berat |
| Qwen3-ASR 1.7B untuk daerah | Hanya 30 bahasa; Indonesia ada, Jawa/Madura tidak |
| SeamlessM4T | Tidak mencakup Madura; berat; lisensi non-komersial |
| NusaMT-7B | Fokus Bali/Minangkabau, bukan Jawa/Madura |
| LLM bebas tanpa RAG untuk jawaban medis | Risiko halusinasi dan kesalahan klinis tinggi |
| Google Translate/STT sebagai tulang punggung | Tidak ada Madura, tidak bisa dikurasi, privasi/ketergantungan API |

---

## 1. Kebutuhan Sistem

### 1.1 Fungsi utama

- Menerima **teks** atau **suara** dalam bahasa Indonesia/Jawa/Madura.
- Menjawab dalam teks dan/atau audio.
- Empat mode:
  1. **Pahami Keluhan** (Jawa/Madura → Indonesia): beberapa kemungkinan makna + pertanyaan klarifikasi.
  2. **Jelaskan Istilah** (Indonesia → Jawa/Madura): penjelasan sederhana, register yang tepat, audio.
  3. **Latihan Kader**: role-play pasien lansia; umpan balik.
  4. **Red Flag/Eskalasi**: gejala bahaya diarahkan ke petugas.
- Tidak memberi diagnosis, dosis, atau interpretasi laboratorium.
- Bisa dipakai tanpa internet untuk konten inti.
- Log anonim untuk evaluasi dan perbaikan.

### 1.2 Target kualitas

| Komponen | Target awal (indikatif) |
|---|---|
| ASR pada frasa kesehatan terbatas | WER ≤15–20% pada pengguna sasaran; jika tidak tercapai → teks-first |
| Retrieval | Recall@1 ≥90% pada 50–100 query uji |
| Jawaban | Akurasi klinis ≥90% menurut klinisi; critical safety error = 0 |
| Usability | Task success ≥85%; SUS ≥70 |
| Latensi | Teks <2–3 dtk; suara <5–8 dtk (termasuk ASR) |
| Privasi | Tidak ada data pribadi tersimpan tanpa consent |

---

## 2. Riset Model per Lapisan

## 2.1 ASR (Speech-to-Text)

### A. Whisper large-v3 / large-v3-turbo — OpenAI

| Aspek | Keterangan |
|---|---|
| Ukuran | large-v3 **1,55B**; turbo **~0,8B** |
| Lisensi | MIT |
| Bahasa | 99 bahasa; Indonesia (`id`), Jawa (`jw`), Sunda (`su`); **tidak ada Madura** |
| Data | ±680 ribu jam data web; large-v3 1 juta weak + 4 juta pseudo-label (±5 juta jam) |
| Kekuatan | Baseline populer, banyak tooling (whisper.cpp, faster-whisper), multibahasa, open |
| Kelemahan | Zero-shot Jawa sangat tinggi error-nya (puluhan persen); tidak ada Madura; bukan untuk percakapan klinis lansia secara langsung |
| Untuk WARAS | **Jangan dipakai zero-shot untuk Jawa.** Bisa jadi baseline/pembanding; untuk Jawa pakai versi fine-tune (BuzzASR) atau Omnilingual. Untuk Madura: tidak dipakai. |

### B. BuzzASR/javanese — fine-tune Whisper large-v3

| Aspek | Keterangan |
|---|---|
| Ukuran | ~1,55B (Whisper large-v3) |
| Lisensi | MIT |
| Bahasa | Jawa |
| Kekuatan | Dilatih khusus untuk Jawa; dilaporkan lebih baik daripada Whisper large-v3 zero-shot pada benchmark FLEURS/Common Voice; mudah dipasang di pipeline Whisper |
| Kelemahan | Tetap model 1,55B; perlu GPU; belum tentu cocok untuk lansia, logat Blitar, bising, istilah klinis; belum ada uji klinis |
| Untuk WARAS | **Kandidat utama ASR Jawa** setelah diuji pada 50–100 frasa/20 penutur sasaran. Siapkan fallback Omnilingual 1B. |

### C. MMS-1B-all — Meta

| Aspek | Keterangan |
|---|---|
| Ukuran | 1B parameter; adapter per bahasa |
| Lisensi | **CC-BY-NC 4.0** (non-komersial; cocok untuk PKM, bukan produk komersial) |
| Bahasa | 1.162 bahasa; **Jawa (`jav`) dan Madura (`mad`)** untuk ASR; proyek MMS juga menyediakan TTS dan LID |
| Data | MMS-lab (bacaan teks religius) + FLEURS/Common Voice/VoxPopuli/MLS |
| Kekuatan | Satu model untuk banyak bahasa; adapter `jav`/`mad` tersedia; ~1B cukup untuk server; menyediakan TTS `mms-tts-jav`/`mms-tts-mad` |
| Kelemahan | Data dominan bacaan/religius; performa pada percakapan spontan/lansia/bising belum teruji; kualitas Madura belum tentu memadai; lisensi NC |
| Untuk WARAS | **Baseline utama ASR Madura** dan fallback Jawa; wajib uji WER pada penutur asli. Jangan klaim akurasi sebelum diuji. |

### D. Omnilingual ASR — Meta

| Aspek | Keterangan |
|---|---|
| Ukuran | 300M, 1B, 3B, 7B (CTC/LLM); inferensi 1B ~3–6GB VRAM; 7B ~17GB |
| Lisensi | **Apache 2.0** |
| Bahasa | 1.600+ bahasa; **Jawa (`jav_Latn`), Madura (`mad_Latn`), Indonesia (`ind_Latn`)** |
| Data | ±4,3 juta jam, 1.600+ bahasa; data publik + komunitas |
| Kekuatan | Cakupan bahasa sangat luas; mendukung Madura; lisensi Apache 2.0; pilihan ukuran 300M–7B; lebih baru (2025) |
| Kelemahan | Model 7B berat; versi standar membatasi audio 40 detik; belum tentu kuat pada percakapan klinis/lansia; perlu evaluasi; bukan streaming asli |
| Untuk WARAS | **Kandidat utama Madura (300M/1B)** dan pembanding Jawa; 7B hanya jika GPU cukup dan hasil uji menunjukkan perlu. |

### E. Qwen3-ASR-1.7B / 0.6B — Alibaba

| Aspek | Keterangan |
|---|---|
| Ukuran | 0,6B / 1,7B |
| Lisensi | Apache 2.0 |
| Bahasa | 30 bahasa + 22 dialek Tionghoa; **Indonesia ada; Jawa/Madura tidak** |
| Kekuatan | Ringan, streaming, akurasi kuat untuk bahasa yang didukung |
| Kelemahan | Tidak mendukung bahasa daerah target |
| Untuk WARAS | Tidak dipilih untuk Jawa/Madura. Bisa dipertimbangkan hanya untuk input suara **bahasa Indonesia** jika ingin satu model kecil, tetapi menambah kompleksitas; belum perlu. |

### F. Perbandingan ASR

| Model | Parameter | Jawa | Madura | Lisensi | Rekomendasi |
|---|---:|---|---|---|---|
| Whisper large-v3 | 1,55B | `jw` (zero-shot buruk) | Tidak | MIT | Baseline/pembanding; bukan ASR utama Jawa tanpa fine-tune |
| BuzzASR/javanese | 1,55B | Ya (fine-tune) | Tidak | MIT | **Kandidat utama Jawa** |
| MMS-1B-all | 1B | `jav` | `mad` | CC-BY-NC 4.0 | **Baseline Madura & fallback Jawa** |
| Omnilingual ASR | 300M–7B | `jav_Latn` | `mad_Latn` | Apache 2.0 | **Kandidat utama Madura; pembanding Jawa** |
| Qwen3-ASR | 0,6B/1,7B | Tidak | Tidak | Apache 2.0 | Tidak dipilih |
| Whisper zero-shot | 1,55B | `jw` | Tidak | MIT | Tidak disarankan untuk Jawa |

**Kesimpulan ASR:**

- **Jawa:** uji **BuzzASR/javanese** vs **Omnilingual 1B** vs **MMS 1B** pada 50–100 frasa/20 penutur; pilih yang WER-nya terendah pada lansia/bising.
- **Madura:** uji **MMS-1B `mad`** vs **Omnilingual 300M/1B `mad_Latn`**; tidak ada model siap pakai yang tervalidasi untuk domain klinis.
- **Semua:** jangan pakai suara bebas tanpa fallback teks; siapkan tombol konfirmasi.

---

## 2.2 LLM Teks (pemahaman, terjemahan, penyusun jawaban)

### A. Komodo-7B-Instruct — Yellow.ai

| Aspek | Keterangan |
|---|---|
| Ukuran | 7B |
| Lisensi | Llama 2 (cek model card Instruct; bukan Apache) |
| Bahasa | Indonesia, Inggris, + 11 bahasa daerah: termasuk **Jawa dan Madura** |
| Kekuatan | Salah satu LLM populer yang secara eksplisit mendukung **Jawa dan Madura**; pernah dilaporkan unggul pada beberapa tugas bahasa daerah (NusaX-Senti) |
| Kelemahan | Generasi 2024; bukan model klinis; bisa halusinasi; lisensi Llama 2; kualitas pada domain kesehatan belum diuji; ukuran 7B perlu GPU/kuantisasi |
| Untuk WARAS | **Kandidat utama LLM teks untuk Madura** dan pendamping Jawa; gunakan hanya dengan RAG + template; jangan jawab bebas tanpa korpus. |

### B. Qwen3-8B / Qwen3-4B — Alibaba

| Aspek | Keterangan |
|---|---|
| Ukuran | 8B / 4B (keluarga Qwen3 0,6B–235B) |
| Lisensi | Apache 2.0 |
| Bahasa | 119 bahasa; **Indonesia, Jawa, Sunda, Bali, Banjar, Minangkabau**; **Madura tidak disebut** |
| Kekuatan | Kuat untuk Indonesia/Inggris; penalaran dan instruksi bagus; 4B/8B bisa di-QLoRA di GPU 16–24GB; lisensi Apache 2.0 |
| Kelemahan | Tidak mendukung Madura secara eksplisit; bukan model khusus bahasa daerah; dapat halusinasi |
| Untuk WARAS | **Kandidat utama LLM untuk Jawa/Indonesia**; untuk Madura gunakan Komodo. Bisa juga dipakai sebagai model "reasoning" di belakang retrieval, tetapi output tetap dibatasi. |

### C. Alternatif yang dipertimbangkan (tidak dipilih sebagai utama)

- **Qwen3-Omni-30B-A3B:** 30B+ total, 19 bahasa suara (Indonesia ada, Jawa/Madura tidak), berat; tidak dipilih.
- **NusaMT-7B:** fokus Bali/Minangkabau; tidak dipilih untuk Jawa/Madura.
- **Llama 3.1 8B / Gemma 3:** bagus untuk Indonesia umum, tetapi tidak untuk bahasa daerah target; bisa jadi cadangan jika Qwen3 bermasalah, tetapi tidak memberi nilai tambah.
- **NLLB-200 / M2M100 fine-tune:** berguna untuk terjemahan teks (lihat Prayoga et al., 2026), tetapi untuk chatbot klinis lebih aman retrieval + template; bisa dipertimbangkan untuk pipeline terjemahan offline.

**Kesimpulan LLM:**

- **Jawa/Indonesia:** Qwen3-4B/8B (atau Komodo-7B jika ingin satu model untuk dua bahasa daerah).
- **Madura:** Komodo-7B-Instruct.
- **Semua:** LLM hanya dipakai setelah retrieval; prompt dibatasi; output JSON; temperature rendah; untuk jawaban berisiko gunakan template.

---

## 2.3 Embedding dan Retrieval

### A. BGE-M3 — BAAI

| Aspek | Keterangan |
|---|---|
| Ukuran | ~568M; vektor 1024 dimensi; input sampai 8.192 token |
| Lisensi | MIT |
| Bahasa | 100+ bahasa; mendukung dense, sparse, dan multi-vector retrieval |
| Kekuatan | Multibahasa; bisa hybrid dense+sparse; ringan di GPU/CPU; bagus untuk RAG |
| Kelemahan | Dukungan untuk Jawa/Madura belum tentu kuat; jangan andalkan embedding saja |
| Untuk WARAS | **Kandidat utama embedding**; pasangkan dengan **BM25/SQLite FTS5 + fuzzy matching (RapidFuzz)**. Untuk korpus 100–150 entri, exact + BM25 saja sudah kuat; embedding untuk variasi kalimat. |

**Mengapa hybrid?**

- `mumet` harus cocok persis dengan entri `mumet` → exact/fuzzy.
- Variasi kalimat ("kula ngrasa mumet") → BM25/embedding.
- Jangan mengandalkan embedding untuk bahasa daerah yang tidak banyak muncul di data latih embedding.

### B. Opsi lain

- **IndoBERT / IndoBERT-base:** bagus untuk klasifikasi intent bahasa Indonesia; kurang untuk Jawa/Madura; bisa dipakai untuk intent classifier jika data cukup.
- **Multilingual-E5-large:** alternatif embedding; tetapi BGE-M3 lebih fleksibel (dense+sparse).
- **Tidak perlu vector DB berat:** SQLite FTS5 + FAISS/Chroma lokal cukup untuk 100–1.000 entri.

### C. BM25 + SQLite FTS5 — riset singkat

**BM25** adalah algoritma ranking retrieval klasik (Best Matching 25, keluarga Okapi). Ini **bukan model generatif dan tidak perlu training**; ia hanya menghitung skor kecocokan kata antara query dan dokumen.

Rumus umum:

```
Skor(D,Q) = Σ untuk setiap kata q di Q:
            IDF(q) × [ f(q,D) × (k1 + 1) ]
                     / [ f(q,D) + k1 × (1 − b + b × |D|/avgdl) ]
```

- `f(q,D)` = frekuensi kata q di dokumen D;
- `IDF(q)` = bobot kelangkaan kata (kata yang jarang lebih informatif);
- `|D|` = panjang dokumen; `avgdl` = rata-rata panjang dokumen;
- `k1` (biasanya 1,2–2,0) = seberapa cepat tambahan frekuensi kata berhenti menambah skor;
- `b` (biasanya 0,75) = seberapa kuat penalti dokumen panjang.

**Mengapa cocok untuk WARAS:**

- Korpus kecil 100–150 entri → BM25 sangat cukup dan cepat.
- Query pendek seperti `mumet`, `mriyang`, `hipertensi` → exact matching kuat.
- Deterministik, bisa dijelaskan, tanpa GPU, bisa offline.
- Tidak butuh data latih; tidak ada risiko halusinasi model.
- Bisa dijalankan langsung di **SQLite FTS5** (`bm25()`), tanpa server pencarian tambahan.

**Batasan:**

- Tidak memahami makna/sinonim: "pusing" tidak otomatis menemukan "mumet" kecuali ada keduanya di indeks.
- Tidak menangani typo/varian ejaan (`mumet` vs `mumêt`) tanpa normalisasi/fuzzy.
- Tidak menangani register (ngoko/krama/enjâ'-iyâ/engghi-enten) kecuali diberi label.
- Untuk query sangat pendek, skor bisa kurang diskriminatif; perlu fallback klarifikasi.
- Bukan model AI generatif; ia adalah komponen retrieval statistik.

**Implementasi praktis:**

1. **Normalisasi** teks: lowercase, seragamkan diakritik (`mumêt` → `mumet`), simpan bentuk tampilan asli.
2. **SQLite FTS5** dengan kolom: `istilah`, `varian`, `padanan`, `kategori`, `register`; ranking dengan `bm25()`.
3. **RapidFuzz** untuk typo/varian ejaan; exact match untuk istilah persis.
4. **BGE-M3** opsional untuk variasi kalimat; gabungkan skor (mis. RRF/weighted) dan uji ablation.
5. **Aturan keputusan:** exact match tinggi → jawab; BM25 cukup → jawab dengan klarifikasi; skor rendah → minta klarifikasi/eskalasi.

**Keputusan untuk WARAS:** jadikan **BM25/FTS5 sebagai tulang punggung retrieval**; embedding hanya pendamping. Untuk korpus kecil, BM25 + normalisasi + fuzzy lebih mudah dipertanggungjawabkan daripada mengandalkan embedding untuk Bahasa Madura yang datanya terbatas.



## 2.4 TTS (Text-to-Speech) dan Audio

### A. MMS-TTS — Meta

| Aspek | Keterangan |
|---|---|
| Model | `facebook/mms-tts-jav`, `facebook/mms-tts-mad`, `facebook/mms-tts-ind` (cek koleksi MMS-TTS) |
| Lisensi | **CC-BY-NC 4.0** (non-komersial) |
| Kekuatan | Tersedia untuk Jawa dan Madura; satu keluarga model; cukup untuk prototipe/audio playback |
| Kelemahan | Kualitas dan pelafalan belum tentu natural; tidak semua kata/istilah klinis benar; register tidak terkontrol; bukan pengganti rekaman penutur asli |
| Untuk WARAS | **Eksperimental**. Untuk frasa penting (red flags, instruksi obat), gunakan **rekaman penutur asli**. TTS hanya untuk kalimat dinamis/penjelasan umum. |

### B. Rekaman penutur asli

- Paling aman untuk frasa tetap: "minum obat", "periksa tekanan darah", "segera ke puskesmas".
- Bisa direkam 2–3 penutur (pria/wanita, ngoko/krama atau enjâ'-iyâ/engghi-enten).
- Simpan sebagai file audio lokal; tidak perlu model.

---

## 2.5 Safety/Guardrail (bukan model)

- **Rule engine** (deterministik): red flag, dosis obat, diagnosis, data pribadi, permintaan di luar domain.
- **Template** untuk jawaban berisiko tinggi.
- **Classifier** opsional (IndoBERT) untuk intent; tetapi aturan tetap utama.
- **RAGAS** untuk evaluasi faithfulness/answer relevance (Es et al., 2024).
- **Human-in-the-loop:** tombol eskalasi; kader/petugas mengonfirmasi.

---

## 2.6 Model yang ditolak dan alasannya

| Model | Alasan ditolak |
|---|---|
| Qwen3-Omni 30B-A3B | 30B+ parameter; butuh GPU besar; 19 bahasa suara tidak mencakup Jawa/Madura; overkill untuk 5 bulan |
| Whisper large-v3 untuk Madura | Tidak ada token bahasa Madura; hasil tidak dapat diandalkan |
| Whisper zero-shot untuk Jawa | WER sangat tinggi; harus fine-tune |
| Qwen3-ASR untuk daerah | Tidak mendukung Jawa/Madura |
| SeamlessM4T | Tidak mencakup Madura; berat; lisensi CC-BY-NC; tidak perlu untuk teks |
| NusaMT-7B | Hanya Bali/Minangkabau |
| LLM tanpa RAG | Halusinasi; tidak bisa dipertanggungjawabkan secara klinis |
| TTS generatif untuk instruksi kritis | Risiko salah ucap/inti; rekaman lebih aman |

---

## 3. Arsitektur Sistem

### 3.1 Diagram besar

```
┌──────────────────────────────┐
│  HP / Tablet (PWA/Android)   │
│  - input teks / tombol suara │
│  - pilih bahasa (ID/Jawa/Madura) │
│  - audio playback            │
│  - tombol "hubungi petugas"  │
└──────────────┬───────────────┘
               │ HTTPS / JSON / audio
               ▼
┌──────────────────────────────┐
│  API Gateway (FastAPI)       │
│  auth sederhana, rate limit  │
└──────────────┬───────────────┘
               ▼
┌──────────────────────────────────────────────────────┐
│  ORCHESTRATOR                                        │
│  1. Normalisasi input                                │
│  2. Deteksi bahasa (manual/otomatis)                 │
│  3. Safety filter (red flag, dosis, PII, out-of-domain)│
│  4. Intent classifier (rules + embedding)            │
│  5. Retrieval hybrid (BM25/FTS5 + BGE-M3 + fuzzy)    │
│  6. LLM opsional (hanya dengan konteks retrieval)    │
│  7. Template/guardrail output                        │
│  8. Log anonim + feedback                            │
└───────┬──────────────┬──────────────┬────────────────┘
        │              │              │
        ▼              ▼              ▼
┌────────────┐  ┌────────────┐  ┌──────────────┐
│ ASR Service │  │ Retriever  │  │ LLM Service  │
│ Whisper/    │  │ SQLite FTS5│  │ Qwen3/       │
│ BuzzASR/    │  │ + BGE-M3   │  │ Komodo-7B    │
│ MMS/Omni    │  │ + RapidFuzz│  │ (4-bit/8-bit)│
└────────────┘  └────────────┘  └──────────────┘
        │              │              │
        └──────────────┴──────────────┘
                       ▼
              ┌─────────────────┐
              │ TTS / Audio     │
              │ MMS-TTS / rekaman│
              └─────────────────┘
                       ▼
              ┌─────────────────┐
              │ Log & Dashboard │
              │ anonim, evaluasi│
              └─────────────────┘
```

### 3.2 Alur input teks

1. Pengguna mengetik: "Aku mumet, mriyang telung dina" (contoh Jawa).
2. Pilih bahasa: Jawa (manual; auto-detect hanya fallback).
3. Normalisasi: lowercase, ejaan, variasi dialek; jangan ubah makna.
4. **Safety filter**:
   - ada red flag? (nyeri dada, sesak, pingsan, kejang, perdarahan) → eskalasi.
   - ada permintaan dosis/obat/diagnosis? → template "tanyakan petugas".
   - ada data pribadi? → minta hapus; jangan simpan.
5. Intent: `keluhan` / `istilah` / `edukasi` / `latihan_kader` / `red_flag` / `di_luar_domain`.
6. Retrieval: cari entri `mumet`, `mriyang`, dll. Ambil top-k (mis. 3–5).
7. Jika retrieval confidence rendah → minta klarifikasi; jangan panggil LLM.
8. LLM (opsional) menyusun jawaban **hanya** dari konteks retrieval; output JSON:
   ```json
   {
     "intent": "keluhan",
     "bahasa": "jawa",
     "kandidat_makna": ["pusing", "sakit kepala", "vertigo"],
     "pertanyaan_klarifikasi": ["Apa pusingnya berputar?", "Apakah disertai demam?"],
     "jawaban": "...",
     "sumber": ["KW-012", "KW-027"],
     "keyakinan": 0.82,
     "eskalasi": false,
     "disclaimer": "Bukan diagnosis. Hubungi petugas bila memburuk."
   }
   ```
9. Tampilkan teks + audio; tombol eskalasi.
10. Simpan log anonim: intent, retrieval IDs, confidence, feedback; tanpa identitas.

### 3.3 Alur input suara

1. Pengguna menekan tombol suara; rekam 3–10 detik.
2. Audio dikirim ke **ASR service**:
   - Jawa: BuzzASR/javanese atau Omnilingual 1B.
   - Madura: MMS-1B `mad` atau Omnilingual 1B `mad_Latn`.
   - Indonesia: model yang sama/Whisper/Qwen3-ASR.
3. ASR → teks + confidence.
4. Jika confidence rendah: "Suara kurang jelas. Ulangi atau ketik."
5. Teks masuk ke alur yang sama seperti 3.2.
6. Audio dihapus setelah transkripsi (default), kecuali ada consent untuk evaluasi.
7. Jika online/LLM tidak tersedia: retrieval + template + audio tetap jalan.

### 3.4 Mode offline

| Fitur | Offline | Online |
|---|---|---|
| Kamus/frasa | Ya | Ya |
| Retrieval BM25/FTS5 | Ya | Ya |
| Audio playback | Ya (file lokal) | Ya |
| ASR | Terbatas; model kecil jika ada | Ya |
| LLM | Tidak | Opsional |
| TTS generatif | Terbatas | Ya |

**Rekomendasi:** inti (kamus, retrieval, template, audio) 100% offline; ASR/LLM sebagai layanan tambahan saat tersedia.

### 3.5 Skema data korpus

Minimal:

```json
{
  "id": "KW-012",
  "kategori": "keluhan_umum",
  "istilah_jawa": "mumet",
  "variasi": ["mumet", "mumêt"],
  "padanan_indonesia": ["pusing", "sakit kepala", "vertigo"],
  "register": ["ngoko", "krama"],
  "definisi_sederhana": "rasa tidak nyaman di kepala",
  "pertanyaan_klarifikasi": ["Apakah berputar?", "Apakah disertai demam?"],
  "red_flag": false,
  "audio": "audio/mumet_ngoko.mp3",
  "sumber": "validasi penutur asli + klinisi",
  "status_validasi": "tervalidasi",
  "validator": ["PN-01", "KL-02"],
  "versi": 1
}
```

Untuk Madura: ganti field `istilah_jawa` → `istilah_madura`, `register` → `enjâ'-iyâ/engghi-enten/engghi-bhunten`.

### 3.6 Safety layer

**Red flag (langsung eskalasi):**

- nyeri dada, sesak napas berat, pingsan, kejang, perdarahan, bicara pelo, kelemahan separuh tubuh, nyeri perut hebat, demam tinggi dengan penurunan kesadaran, dehidrasi berat, dll.

**Dosis/obat:**

- Pertanyaan dosis, ganti obat, hentikan obat → "Tanyakan petugas/apoteker; jangan mengubah dosis sendiri."

**Diagnosis:**

- "Apa penyakit saya?" → "Saya tidak bisa mendiagnosis; saya bantu menjelaskan istilah dan gejala untuk dibicarakan dengan petugas."

**PII:**

- Nama, NIK, alamat, nomor telepon, tanggal lahir → jangan disimpan; minta dihapus.

### 3.7 Peran LLM

LLM **hanya**:
- merangkai jawaban dari retrieval;
- menyederhanakan bahasa;
- membuat pertanyaan klarifikasi;
- menerjemahkan penjelasan yang sudah tervalidasi.

LLM **tidak boleh**:
- menambah fakta medis di luar konteks;
- memberi diagnosis/dosis;
- membuat janji kesembuhan;
- menjawab red flag tanpa eskalasi.

Prompt sistem (ringkas):

> Kamu adalah asisten komunikasi kesehatan. Jawab hanya berdasarkan konteks yang diberikan. Jangan mendiagnosis, jangan memberi dosis, jangan menambah fakta medis di luar konteks. Jika konteks tidak cukup, katakan "tidak yakin" dan minta klarifikasi. Selalu tampilkan disclaimer dan opsi eskalasi.

### 3.8 Deployment dan perangkat

| Komponen | Server lokal (disarankan) | Cloud | Laptop/edge |
|---|---|---|---|
| ASR 1B | GPU 8–16GB; CPU bisa lambat | Ya | Terbatas |
| LLM 7B 4-bit | GPU 12–24GB | Ya | CPU lambat |
| LLM 4B 4-bit | GPU 8–12GB | Ya | Mungkin |
| BGE-M3 | GPU 4–8GB / CPU | Ya | CPU bisa |
| PWA/Android | Tidak perlu GPU | — | Ya, untuk klien |

**Rekomendasi:** server lokal dengan **1×GPU 24GB** (mis. RTX 3090/4090/A5000) atau 32–48GB untuk kenyamanan; akses dari HP kader via PWA. Jika tidak ada GPU, mulai dari **teks + retrieval + audio**; ASR/LLM ditunda.

--- 

## 4. Contoh Skenario

### Skenario 1 — Pasien lansia (Jawa)

**Input:** "Mbah, kula mumet, mriyang telung dina."

**Proses:**
- ASR → teks.
- Retrieval `mumet`, `mriyang`.
- Output:
  - `mumet`: pusing/sakit kepala/vertigo.
  - `mriyang`: meriang/demam.
  - Pertanyaan klarifikasi: "Pusingnya berputar?", "Apakah demam diukur?", "Apakah mual/muntah?"
  - Disclaimer + "hubungi kader/petugas".

### Skenario 2 — Kader bertanya istilah

**Input:** "Apa itu hipertensi?"

**Proses:**
- Intent `istilah`, retrieval definisi hipertensi.
- Output dalam Jawa sederhana + audio:
  - "Hipertensi = tekanan darah tinggi. Perlu diperiksa tekanan darahnya di fasilitas layanan kesehatan."
  - Sumber: `KW-031`.
  - Bukan dosis/pengobatan.

### Skenario 3 — Red flag

**Input:** "Nyeri dada sampai ke lengan kiri, keringat dingin."

**Proses:**
- Safety filter mendeteksi red flag.
- Tidak memanggil LLM.
- Output: "Ini bisa darurat. Segera hubungi petugas/puskesmas/fasilitas kesehatan terdekat." + tombol telepon.
- Log eskalasi.

### Skenario 4 — Madura

- Semua alur sama; ASR memakai MMS/Omnilingual `mad`; LLM Komodo; frasa uji harus divalidasi penutur asli. Jangan menampilkan contoh kalimat Madura yang belum divalidasi.

---

## 5. Evaluasi dan Rencana Uji

### 5.1 Uji ASR (minggu 1–3)

- Rekam 50–100 frasa kesehatan dari 10–20 penutur asli (lansia, pria/wanita, kondisi bising).
- Hitung WER/CER per model: BuzzASR vs Omnilingual vs MMS (Jawa); MMS vs Omnilingual (Madura).
- Bandingkan per kelompok usia, jenis kelamin, noise, dan panjang kalimat.
- Pilih model dengan WER terendah pada kondisi sasaran, bukan pada benchmark publik.

### 5.2 Uji retrieval dan jawaban

- 50–100 query uji (keluhan, istilah, red flag, out-of-domain).
- Ukur Recall@1/@3, akurasi klinis, critical safety error, hallucination.
- Uji ablation: retrieval-only vs retrieval+LLM; template vs free generation.

### 5.3 Uji usability

- 5–10 kader, 10–20 lansia.
- Ukur task success, waktu, jumlah klarifikasi, SUS/UMUX, pemahaman audio.

### 5.4 Uji program

- Pre-post pengetahuan/self-efficacy kader.
- Teach-back pasien.
- FGD, observasi, log penggunaan anonim.

---

## 6. Lisensi dan Kepatuhan

| Model | Lisensi | Catatan |
|---|---|---|
| Whisper | MIT | Bebas |
| BuzzASR | MIT | Bebas |
| MMS-1B-all / MMS-TTS | CC-BY-NC 4.0 | Non-komersial; PKM oke, produk komersial tidak |
| Omnilingual ASR | Apache 2.0 | Bebas |
| Qwen3-4B/8B | Apache 2.0 | Bebas |
| Qwen3-ASR | Apache 2.0 | Bebas |
| Komodo-7B | Llama 2 | Cek ketentuan; bukan Apache |
| BGE-M3 | MIT | Bebas |

**Data privacy:** UU PDP No. 27/2022; Permenkes 24/2022; consent untuk audio; anonimisasi log; retensi terbatas; jangan kirim data pasien ke API pihak ketiga tanpa izin.

---

## 7. Risiko dan Mitigasi

| Risiko | Mitigasi |
|---|---|
| ASR Madura tidak akurat | Batasi frasa, konfirmasi, fallback teks; uji dulu; jangan janjikan suara bebas |
| ASR Jawa lansia/bising buruk | Uji pada penutur sasaran; pilih model terbaik; tombol ulangi/ketik |
| LLM halusinasi | Retrieval-only, template, guardrail, evaluasi klinisi, critical error = 0 |
| Register salah | Label register, validasi penutur asli, audio contoh, pelatihan kader |
| Data pribadi bocor | Konsen, enkripsi lokal, akses terbatas, tanpa cloud default |
| Model terlalu berat | 300M/1B ASR + 4B/7B 4-bit; server 24GB; siapkan mode teks-only |
| Lisensi NC/komersial | PKM non-komersial; catat; jika ingin komersial ganti MMS dengan Omnilingual/Whisper |
| Waktu habis | Prioritaskan teks + retrieval + audio; ASR/LLM opsional |

---

## 8. Rencana 30 Hari

1. **Minggu 1:** putuskan bahasa (Jawa/Madura) berdasarkan mitra & penutur asli; kumpulkan 50 frasa; siapkan 20 penutur uji.
2. **Minggu 2:** uji ASR kandidat (BuzzASR, Omnilingual, MMS) pada frasa terkumpul; catat WER/CER.
3. **Minggu 3:** uji LLM (Qwen3-4B/8B, Komodo-7B) untuk terjemahan/penjelasan terbatas dengan RAG; uji BGE-M3 retrieval.
4. **Minggu 4:** susun arsitektur final + prototipe teks (PWA sederhana) + safety layer; demo internal.
5. **Bulan 2:** integrasi ASR + audio; uji usability; mulai etik dan pelatihan kader.

---

## 9. Daftar Sumber

1. OpenAI Whisper model card — https://github.com/openai/whisper/blob/main/model-card.md
2. Whisper large-v3 — https://huggingface.co/openai/whisper-large-v3
3. Radford et al. (2023), Whisper — https://arxiv.org/abs/2212.04356
4. BuzzASR/javanese — https://huggingface.co/BuzzASR/javanese
5. BuzzASR paper (EMNLP Findings 2026) — https://aclanthology.org/2026.findings-emnlp.2335.pdf
6. Meta MMS-1B-all — https://huggingface.co/facebook/mms-1b-all
7. MMS language coverage — https://dl.fbaipublicfiles.com/mms/misc/language_coverage_mms.html
8. MMS paper (JMLR 2024) — https://www.jmlr.org/papers/volume25/23-1318/23-1318.pdf
9. MMS-TTS Madura — https://huggingface.co/facebook/mms-tts-mad
10. MMS-TTS Jawa — https://huggingface.co/facebook/mms-tts-jav
11. Omnilingual ASR — https://github.com/facebookresearch/omnilingual-asr
12. Omnilingual ASR blog — https://ai.meta.com/blog/omnilingual-asr-advancing-automatic-speech-recognition
13. Qwen3-ASR — https://github.com/QwenLM/Qwen3-ASR
14. Qwen3 — https://github.com/QwenLM/Qwen3
15. Qwen3-8B — https://huggingface.co/Qwen/Qwen3-8B
16. Qwen3-4B — https://huggingface.co/Qwen/Qwen3-4B
17. Qwen3-Omni-30B-A3B — https://huggingface.co/Qwen/Qwen3-Omni-30B-A3B-Instruct
18. Komodo-7B — https://arxiv.org/abs/2403.09362
19. Komodo-7B base — https://huggingface.co/Yellow-AI-NLP/komodo-7b-base
20. BGE-M3 — https://huggingface.co/BAAI/bge-m3
21. RAGAS — https://aclanthology.org/2024.eacl-demo.16
22. NusaX — https://aclanthology.org/2023.eacl-main.57
23. NusaWrites — https://aclanthology.org/2023.ijcnlp-main.60
24. InMAD — https://doi.org/10.1016/j.dib.2025.112046
25. Pranida et al. (2025), ASR under noise — https://aclanthology.org/2025.winlp-main.16
26. Prayoga et al. (2026), Indonesian–Javanese MT — https://doi.org/10.30871/jaic.v10i2.12326
27. Farhansyah et al. (2025), Javanese honorifics — https://aclanthology.org/2025.acl-long.1296/
28. UU PDP No. 27/2022 — https://peraturan.bpk.go.id/Details/229798/uu-no-27-tahun-2022
29. Permenkes No. 24/2022 — https://peraturan.go.id/id/permenkes-no-24-tahun-2022
30. Robertson, S., & Zaragoza, H. (2009). The probabilistic relevance framework: BM25 and beyond. *Foundations and Trends in Information Retrieval, 3*(4), 333–389. https://doi.org/10.1561/1500000019
31. Thakur, N., et al. (2021). BEIR: A heterogeneous benchmark for zero-shot evaluation of information retrieval models. https://arxiv.org/abs/2104.08663
32. SQLite. (2024). *SQLite FTS5 Extension* (termasuk fungsi `bm25()`). https://www.sqlite.org/fts5.html
33. Brown, D. (2022). *rank_bm25* [Library Python]. https://github.com/dorianbrown/rank_bm25

