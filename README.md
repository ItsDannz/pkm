# Layanan Kesehatan Ramah Bahasa

**Asisten Percakapan Kesehatan Dwibahasa Indonesia–Madura**  
Media pendukung program pemberdayaan kader dan komunikasi kesehatan inklusif bagi pasien lansia penutur Bahasa Madura.

> [!IMPORTANT]
> Ini adalah **rancangan kerja**, bukan layanan medis. Sistem **tidak memberi diagnosis, dosis obat, atau interpretasi laboratorium**. Keputusan klinis tetap pada tenaga kesehatan. Program inti tetap pemberdayaan kader dan pendampingan; aplikasi hanya media pendukung.

**Skema:** PKM-Pengabdian kepada Masyarakat (PKM-PM)  
**Siklus:** PKM 2027 · target PIMNAS 40  
**Status:** Rancangan sistem v1.0 · 27 Desember 2026  
**Bahasa sasaran:** Indonesia dan Madura

---

## Dokumen

| Dokumen | Isi |
|---|---|
| [Rancangan Sistem (PDF)](docs/Rancangan-Sistem-Layanan-Kesehatan-Ramah-Bahasa-Madura.pdf) | Dokumen utama 13 halaman: stack, model, arsitektur, alur, deployment, data, safety, evaluasi, rencana 5 bulan |
| [Rencana Operasional Bahasa Madura](docs/rencana-waras-bahasa-madura.md) | Keputusan, mitra, judul, stack, risiko, tindakan 14 hari |
| [Riset Model dan Arsitektur](docs/riset-model-ai-dan-arsitektur-waras.md) | Perbandingan model, alasan pemilihan/penolakan, lisensi, BM25, deployment |
| [Diagram Mermaid](docs/diagram-waras-mermaid.md) | Kode sumber diagram arsitektur, alur suara, alur teks, deployment/offline |
| [Analisis Ide PKM](docs/analisis-ide-pkm-2027-warwas-hepabreath.md) | Analisis awal kedua ide WARAS dan HEPA-BREATH; bagian Jawa bersifat pembanding |
| [Arsip: analisis awal Bahasa Jawa](docs/archive/analisis-awal-bahasa-jawa.md) | README lama; dipertahankan sebagai arsip, bukan rencana yang berlaku |

> **Catatan nama:** “WARAS” adalah kata Jawa. Untuk konteks Bahasa Madura, nama program yang dipakai adalah **Layanan Kesehatan Ramah Bahasa** — nama netral karena jenis mitra (rumah sakit, puskesmas, atau posyandu) belum ditentukan.

---

## Ringkasan

Sistem menerima **teks atau suara** dalam Bahasa Indonesia atau Madura, lalu menjawab dengan **teks dan/atau audio**. Fokusnya membantu kader, petugas, dan pasien lansia:

- memahami beberapa kemungkinan makna keluhan (Madura → Indonesia);
- menjelaskan istilah medis dengan bahasa sederhana (Indonesia → Madura);
- melatih kader melalui role-play (opsional);
- mengeskalasi gejala berbahaya (red flag) ke petugas.

Prinsip inti: **retrieval-first**, **safety by design**, **human-in-the-loop**, **offline-first**, dan **berbasis korpus klinis tervalidasi**.

### Empat mode

| Mode | Input | Output | Batas |
|---|---|---|---|
| **Pahami Keluhan** | Keluhan singkat Madura | 2–4 kemungkinan makna + pertanyaan klarifikasi + audio | Bukan diagnosis |
| **Jelaskan Istilah** | Istilah penyakit/obat umum | Penjelasan sederhana, register sesuai sapaan, audio | Dosis/obat → tanyakan petugas |
| **Latihan Kader** | Skenario role-play | Pertanyaan latihan + umpan balik | Bukan pengganti pelatihan |
| **Red Flag / Eskalasi** | Gejala bahaya | Instruksi segera hubungi petugas/fasilitas kesehatan | Tanpa LLM bebas |

---

## Arsitektur

```mermaid
flowchart TB
    UI["PWA atau Android<br/>UI, tombol suara, audio playback"] -->|teks atau audio| API["FastAPI"]
    API -->|suara| ASR["ASR Service<br/>Omnilingual 1B mad_Latn atau MMS-1B mad"]
    API -->|teks| ORCH["Orchestrator"]
    ASR -->|teks dan confidence| ORCH
    ORCH --> SAFE["Safety Filter<br/>red flag, dosis, diagnosis, PII"]
    SAFE -->|aman| INTENT["Intent Classifier"]
    SAFE -->|red flag atau berisiko| RESP["Formatter / template eskalasi + disclaimer"]
    INTENT --> RET["Retriever<br/>BM25/FTS5 + BGE-M3 + RapidFuzz"]
    RET --> DB["SQLite FTS5<br/>korpus tervalidasi + log anonim"]
    RET -->|top-k| GEN["Generator Jawaban<br/>template atau LLM Komodo-7B<br/>hanya dengan konteks retrieval"]
    RET -->|entri langsung| RESP
    GEN --> RESP
    RESP --> TTS["Audio / TTS<br/>rekaman penutur asli atau MMS-TTS mad"]
    TTS --> AUD["File audio"]
    RESP -->|teks| OUT["Respons ke pengguna<br/>teks + audio + disclaimer"]
    TTS -->|audio| OUT
    ORCH -.->|log anonim| DB
```

Detail diagram alur: lihat [Diagram Mermaid](docs/diagram-waras-mermaid.md).

## Alur Input Suara

```mermaid
flowchart TD
    A["Pengguna menekan tombol suara<br/>pilih bahasa Madura atau Indonesia"] --> B["Rekam audio 3-10 detik"]
    B --> C["POST /asr"]
    C --> D["ASR: Omnilingual 1B mad_Latn atau MMS-1B mad"]
    D --> E{"Confidence cukup?"}
    E -->|tidak| F["Minta ulangi atau ketik"]
    E -->|ya| G["Safety Filter<br/>red flag, dosis, diagnosis, PII"]
    G --> H{"Red flag?"}
    H -->|ya| I["Eskalasi ke petugas<br/>tanpa LLM"]
    H -->|tidak| J["Retrieval hybrid<br/>BM25/FTS5 + BGE-M3 + RapidFuzz"]
    J --> K{"Skor retrieval cukup?"}
    K -->|tidak| L["Minta klarifikasi atau eskalasi"]
    K -->|ya| M["Template atau LLM opsional<br/>Komodo-7B, konteks retrieval"]
    M --> N["Guardrail + disclaimer + sumber"]
    N --> O["TTS / audio playback"]
    O --> P["Tampilkan teks + audio"]
    P --> Q["Log anonim + feedback"]
    F --> P
    I --> P
    L --> P
```

---

## Rencana Stack

| Lapisan | Utama | Fallback / opsional | Fungsi | Lisensi / catatan |
|---|---|---|---|---|
| **ASR** | **Omnilingual ASR 1B `mad_Latn`** (kandidat utama; menunggu uji WER) | **MMS-1B-all `mad`** (pembanding/fallback); fallback terakhir: input teks | Suara Madura/Indonesia → teks + confidence | Omnilingual: Apache 2.0; MMS: CC-BY-NC 4.0 |
| **LLM teks** | **Komodo-7B-Instruct** (4-bit; opsional) | **Template-only** sebagai default aman | Merangkai jawaban dari konteks retrieval | Llama 2; bukan Apache; bukan model klinis |
| **Retrieval** | **BM25 / SQLite FTS5 + RapidFuzz** | **BGE-M3** (hybrid opsional) | Mencari entri tervalidasi | BM25/FTS5 publik; BGE-M3 MIT |
| **TTS / audio** | **Rekaman penutur asli** | **MMS-TTS `mad`** (eksperimental); `mms-tts-ind` opsional | Membacakan jawaban | MMS-TTS: CC-BY-NC 4.0 |
| **Safety** | **Rules + template + retrieval-grounded generation** | Classifier intent opsional; **RAGAS untuk evaluasi** | Red flag, dosis, diagnosis, PII, eskalasi, disclaimer | Sistem tidak membuat keputusan klinis |
| **Deployment** | **Server lokal 1 GPU 24 GB VRAM** (24 GB disarankan; 16 GB minimum/uji) | Cloud GPU opsional; CPU teks-only; PWA/Android | Menjalankan API, ASR, retrieval, LLM opsional, TTS, SQLite | Data tetap lokal |

**Catatan model:**

- **Whisper tidak dipakai untuk Bahasa Madura** karena tidak memiliki token bahasa Madura. Qwen3-ASR juga tidak mencakup Madura.
- **MMS-1B-all adalah model ASR**; TTS adalah checkpoint terpisah (`mms-tts-mad`).
- **Qwen3-Omni 30B / Qwen3-4B/8B** tidak dipilih untuk teks Madura karena tidak mencantumkan Madura; Komodo-7B-Instruct yang mendukung Madura.

### Cara kerja singkat

```text
Suara  → ASR → teks Madura/Indonesia → Safety → Retrieval → Template/LLM opsional → Guardrail → TTS/audio → Respons
Teks   → Normalisasi → Safety → Intent → Retrieval → Template/LLM opsional → Guardrail → Teks + audio → Respons
```

- **Retrieval-first:** jawaban berasal dari korpus tervalidasi; LLM hanya merangkai kalimat.
- **Tidak ada LLM untuk red flag:** langsung eskalasi.
- **Template** untuk dosis, diagnosis, dan kasus berisiko tinggi.
- **Fallback teks** jika ASR/confidence rendah atau internet/server tidak tersedia.

---

## Keamanan dan Privasi

- **Red flag** (nyeri dada, sesak berat, pingsan, kejang, perdarahan, bicara pelo, kelemahan separuh tubuh, dll.) → eskalasi ke petugas/puskesmas/119; tanpa LLM; tanpa reassurance palsu.
- **Dosis/obat/diagnosis** → template “tanyakan petugas/apoteker; jangan mengubah dosis sendiri”.
- **Data pribadi** (nama, NIK, alamat, nomor telepon, tanggal lahir) tidak disimpan; log hanya anonim.
- **Consent** untuk rekaman/uji coba; audio dihapus setelah transkripsi secara default.
- **Offline-first:** kamus, BM25/FTS5, template, audio rekaman tetap berjalan tanpa internet.
- Patuh **UU No. 27 Tahun 2022** (Pelindungan Data Pribadi) dan **Permenkes No. 24 Tahun 2022** (Rekam Medis).
- Etika AI kesehatan mengacu pada **WHO (2021, 2023)**.

---

## Data, Evaluasi, dan Target

| Komponen | Target |
|---|---|
| Korpus klinis | 100–150 entri prioritas |
| Alur dialog | 20–30 skenario |
| Audio | 50–100 rekaman penutur asli (2–3 penutur) |
| Pengguna uji | 10–20 kader/lansia |
| Validator | 2–3 penutur asli Madura + 1–2 klinisi |
| Register | `enjâ'-iyâ`, `engghi-enten`, `engghi-bhunten` |
| WER ASR | ≤20% pada frasa terbatas; jika tidak → teks-first |
| Retrieval | Recall@1 ≥90% pada 50–100 query uji |
| Jawaban | Akurasi klinis ≥90%; critical safety error = 0 |
| Usability | Task success ≥85%; SUS ≥70 |

**Rencana uji ASR:** rekam 50–100 frasa kesehatan dari 10–20 penutur asli; bandingkan **Omnilingual 1B `mad_Latn`** vs **MMS-1B `mad`** pada data yang sama. Jangan memilih hanya dari benchmark publik.

---

## Status dan Rencana

- [x] Analisis ide dan pemilihan skema PKM-PM
- [x] Keputusan Bahasa Madura; nama program Layanan Kesehatan Ramah Bahasa
- [x] Riset model dan lisensi
- [x] Rancangan arsitektur, alur, data, safety, evaluasi, dan PDF v1.0
- [x] Diagram Mermaid
- [ ] Menentukan kabupaten/mitra (Bangkalan/Sampang/Pamekasan/Sumenep)
- [ ] Rekrut 2–3 penutur asli + 1 klinisi
- [ ] Kumpulkan 50 frasa dan 10–20 penutur untuk uji WER
- [ ] Uji Omnilingual 1B vs MMS-1B `mad`
- [ ] Bangun MVP teks + retrieval + safety
- [ ] Uji usability, pelatihan kader, pendampingan, evaluasi program
- [ ] Serah terima: Buku Pedoman Mitra, SOP, monitoring

### Rencana 5 bulan

| Bulan | Fokus | Milestone |
|---|---|---|
| 1 | Mitra, penutur asli, etik, korpus | Surat mitra; validator; 100–150 frasa; protokol etik; baseline; uji awal ASR |
| 2 | Media dan chatbot | Kamus digital; retrieval BM25; safety; UI PWA; rekaman audio; integrasi ASR; uji internal |
| 3 | Pelatihan dan uji coba | Pelatihan kader; uji usability 10–20 pengguna; perbaikan; mulai pendampingan |
| 4 | Pendampingan dan evaluasi | Pilot di mitra layanan; log anonim; pre-post; teach-back; FGD |
| 5 | Finalisasi dan serah terima | Buku Pedoman Mitra; SOP; laporan; video; artikel/poster; monitoring 3 bulan |

---

## Struktur Repositori

```text
.
├── README.md
└── docs/
    ├── Rancangan-Sistem-Layanan-Kesehatan-Ramah-Bahasa-Madura.pdf
    ├── rencana-waras-bahasa-madura.md
    ├── riset-model-ai-dan-arsitektur-waras.md
    ├── analisis-ide-pkm-2027-warwas-hepabreath.md
    ├── diagram-waras-mermaid.md
    └── archive/
        └── analisis-awal-bahasa-jawa.md
```

---

## Lisensi Model

| Model | Lisensi | Konsekuensi |
|---|---|---|
| Omnilingual ASR | Apache 2.0 | Bebas termasuk komersial; catat atribusi |
| MMS-1B-all / MMS-TTS | CC-BY-NC 4.0 | Non-komersial; PKM non-komersial dapat memakai dengan catatan |
| Komodo-7B-Instruct | Llama 2 | Bersyarat; cek model card |
| BGE-M3 | MIT | Bebas termasuk komersial |
| Whisper | MIT | Tidak dipakai untuk Madura |

---

## Referensi Kunci

- MMS: <https://www.jmlr.org/papers/volume25/23-1318/23-1318.pdf> · <https://huggingface.co/facebook/mms-1b-all>
- MMS-TTS Madura: <https://huggingface.co/facebook/mms-tts-mad>
- Omnilingual ASR: <https://github.com/facebookresearch/omnilingual-asr>
- Komodo-7B: <https://arxiv.org/abs/2403.09362>
- BGE-M3: <https://huggingface.co/BAAI/bge-m3>
- BM25/FTS5: <https://www.sqlite.org/fts5.html> · <https://doi.org/10.1561/1500000019>
- INMAD (Indonesia–Madura): <https://doi.org/10.1016/j.dib.2025.112046>
- NusaX: <https://aclanthology.org/2023.eacl-main.57>
- NusaWrites: <https://aclanthology.org/2023.ijcnlp-main.60>
- UU PDP 27/2022: <https://peraturan.bpk.go.id/Details/229798/uu-no-27-tahun-2022>
- Permenkes 24/2022: <https://peraturan.go.id/id/permenkes-no-24-tahun-2022>
- WHO AI Ethics: <https://www.who.int/publications/i/item/9789240029200>
