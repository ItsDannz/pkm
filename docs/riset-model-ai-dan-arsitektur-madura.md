# Riset Model AI dan Arsitektur Sistem — Bahasa Madura

**Proyek:** Layanan Kesehatan Ramah Bahasa — media pendukung PKM-PM  
**Fokus:** Asisten percakapan kesehatan dwibahasa Indonesia–Madura, input teks/suara, output teks/audio.  
**Batas layanan:** bukan diagnosis, bukan pemberi dosis, bukan interpretasi laboratorium, bukan pengganti tenaga kesehatan.  
**Tanggal:** 27 Desember 2026

> **Fokus dokumen:** hanya Bahasa Madura.

---

## 0. Ringkasan Stack

| Lapisan | Utama | Fallback / opsional | Fungsi | Lisensi / catatan |
|---|---|---|---|---|
| **ASR** | **Omnilingual ASR 1B `mad_Latn`** (kandidat utama; final setelah uji WER) | **MMS-1B-all `mad`** (pembanding/fallback); fallback terakhir: input teks | Suara Madura/Indonesia → teks + confidence | Omnilingual: Apache 2.0; MMS: CC-BY-NC 4.0 |
| **LLM teks** | **Komodo-7B-Instruct** (4-bit; opsional) | **Template-only** (default aman) | Merangkai jawaban dari konteks retrieval | Llama 2; bukan model klinis |
| **Retrieval** | **BM25 / SQLite FTS5 + RapidFuzz** | **BGE-M3** (hybrid opsional) | Mencari entri tervalidasi | BM25/FTS5 publik; BGE-M3 MIT |
| **TTS / audio** | **Rekaman penutur asli** | **MMS-TTS `mad`** (eksperimental); `mms-tts-ind` opsional | Membacakan jawaban | MMS-TTS: CC-BY-NC 4.0 |
| **Safety** | **Rules + template + retrieval-grounded generation** | Classifier intent opsional; **RAGAS untuk evaluasi** | Red flag, dosis, diagnosis, PII, eskalasi | Sistem tidak membuat keputusan klinis |
| **Deployment** | **Server lokal 1 GPU 24 GB VRAM** (disarankan; 16 GB minimum/uji) | Cloud GPU opsional; CPU teks-only; PWA/Android | Menjalankan API, ASR, retrieval, LLM opsional, TTS, SQLite | Data tetap lokal |

**Prinsip:** retrieval-first, safety by design, human-in-the-loop, offline-first, kecil dan teruji.

---

## 1. ASR Bahasa Madura

### 1.1 MMS-1B-all (`mad`) — Meta

| Aspek | Keterangan |
|---|---|
| Ukuran | 1B parameter; adapter per bahasa |
| Lisensi | CC-BY-NC 4.0 (non-komersial) |
| Bahasa | 1.162 bahasa; **Madura (`mad`)** tersedia untuk ASR |
| Data | MMS-lab (salah satu sumbernya bacaan teks religius) + FLEURS, Common Voice, VoxPopuli, MLS |
| Kelebihan | Matang; adapter bahasa; 1B cukup untuk server; proyek MMS punya TTS terpisah `mms-tts-mad` |
| Kekurangan | Bukan data percakapan klinis; kualitas Madura/lansia/bising belum teruji; lisensi NC |
| Peran | Pembanding wajib/fallback; bisa menjadi utama jika WER lebih baik |

### 1.2 Omnilingual ASR (`mad_Latn`) — Meta

| Aspek | Keterangan |
|---|---|
| Ukuran | 300M, 1B, 3B, 7B (CTC/LLM); pilot: 300M–1B; 7B ±15–17 GB VRAM |
| Lisensi | Apache 2.0 |
| Bahasa | 1.600+ bahasa; **Madura (`mad_Latn`)** tersedia |
| Data | ±4,3 juta jam; data publik + komunitas; 1.600+ bahasa |
| Kelebihan | Cakupan bahasa sangat luas; lisensi Apache; lebih baru (2025); pilihan ukuran fleksibel |
| Kekurangan | Model 7B berat; versi standar membatasi audio 40 detik; kualitas Madura/lansia belum teruji |
| Peran | **Kandidat utama** (1B) setelah uji WER |

### 1.3 Model yang tidak dipakai

| Model | Alasan |
|---|---|
| **Whisper large-v3 / fine-tune** | Tidak memiliki token Bahasa Madura; tidak dipakai untuk Madura |
| **Qwen3-ASR 1.7B** | 30 bahasa; Indonesia ada, **Madura tidak**; tidak relevan sebagai ASR Madura |
| **SeamlessM4T** | Cakupan bahasa tidak mencakup Madura; berat |
| **Model 30B+** | Terlalu berat untuk 5 bulan; tidak perlu |

### 1.4 Uji ASR dan aturan keputusan

- Rekam **50–100 frasa kesehatan** dari **10–20 penutur asli Madura** (lansia, pria/wanita, bising, beberapa dialek).
- Uji **MMS-1B `mad`** dan **Omnilingual 1B `mad_Latn`** pada data yang sama; hitung WER/CER, latency, kesalahan kritis.
- Jika Omnilingual setara/lebih baik → pilih Omnilingual (Apache, lebih baru).
- Jika MMS jelas lebih baik (selisih >3–5 poin) → MMS untuk PKM non-komersial.
- Jika WER frasa terbatas >20–25% → **teks-first**; suara hanya frasa tertentu + konfirmasi.

---

## 2. LLM Teks — Komodo-7B-Instruct

| Aspek | Keterangan |
|---|---|
| Ukuran | 7B parameter; 4-bit (opsional) di server |
| Lisensi | Llama 2 (bukan Apache 2.0); cek ketentuan model card |
| Bahasa | Indonesia, Inggris, dan 11 bahasa daerah Indonesia — **termasuk Madura** |
| Fungsi | Menyusun ulang jawaban dari konteks retrieval; pertanyaan klarifikasi; menyederhanakan bahasa; menerjemahkan penjelasan tervalidasi |
| Batas | Bukan model klinis; bisa halusinasi; tidak boleh diagnosis/dosis; tidak untuk red flag; hanya aktif jika konteks retrieval cukup |
| Fallback | **Template-only** — sistem tetap menjawab tanpa LLM |

**Catatan:** Qwen3-4B/8B tidak mencantumkan Madura, sehingga bukan pilihan untuk teks Madura. LLM hanya merangkai kalimat dari retrieval; bukan sumber pengetahuan medis.

---

## 3. Retrieval

| Komponen | Fungsi dan alasan |
|---|---|
| **BM25 / SQLite FTS5** | Algoritma ranking klasik (bukan model generatif; tidak perlu training). Cocok untuk korpus 100–150 entri, query pendek, exact match, offline, deterministik. SQLite FTS5 menyediakan `bm25()`. |
| **RapidFuzz** | Menangani typo/varian ejaan Madura sebelum/sesudah pencarian. |
| **BGE-M3** | Embedding multibahasa (568M; 100+ bahasa; 8.192 token; MIT) untuk variasi kalimat; opsional. Dukungan Madura belum tentu kuat; harus diuji; jangan menggantikan BM25. |

**Alur:** normalisasi teks → exact/fuzzy → BM25 top-k → (opsional) rerank BGE-M3 → ambil entri + skor + ID sumber. Jika skor rendah: klarifikasi atau eskalasi; jangan lanjut ke LLM.

### 3.1 Skema data korpus (Madura)

```json
{
  "id": "MD-012",
  "kategori": "keluhan_umum",
  "istilah_madura": "<isi setelah validasi penutur asli>",
  "variasi_dialek": [],
  "padanan_indonesia": ["pusing", "sakit kepala", "vertigo"],
  "register": ["engghi-enten", "engghi-bhunten"],
  "definisi_sederhana": "...",
  "pertanyaan_klarifikasi": ["..."],
  "red_flag": false,
  "audio": "audio/md_012_engghi_enten.mp3",
  "sumber": "validasi penutur asli + klinisi",
  "status_validasi": "tervalidasi",
  "validator": ["PN-01", "KL-01"],
  "versi": 1
}
```

**Data yang dibutuhkan:** 100–150 entri; 20–30 alur dialog; 50–100 audio penutur asli; 10–20 pengguna uji; 2–3 penutur asli + 1–2 klinisi; label register `enjâ'-iyâ`, `engghi-enten`, `engghi-bhunten`.

---

## 4. TTS dan Audio

| Sumber | Kelebihan | Keterbatasan | Penggunaan |
|---|---|---|---|
| **Rekaman penutur asli** | Pelafalan dan register terkontrol; bisa divalidasi; tanpa halusinasi | Hanya frasa tetap; butuh 2–3 penutur dan consent | **Utama** untuk frasa penting: red flag, instruksi obat, ajakan ke petugas |
| **MMS-TTS `mad`** | Tersedia untuk Madura; satu keluarga model | Eksperimental; pelafalan/istilah klinis belum tentu tepat; CC-BY-NC 4.0 | Kalimat dinamis/penjelasan umum, setelah uji |

`mms-tts-ind` dapat dipertimbangkan untuk audio Bahasa Indonesia; frasa kritis tetap memakai rekaman.

---

## 5. Safety, Evaluasi, dan Manusia

- **Rule engine deterministik:** red flag (nyeri dada, sesak berat, pingsan, kejang, perdarahan, bicara pelo, kelemahan separuh tubuh, dll.) → eskalasi; dosis/obat/diagnosis → template “tanyakan petugas/apoteker”.
- **Retrieval-grounded generation (RAG):** LLM hanya menerima top-k entri tervalidasi; jika konteks kurang → “tidak yakin”/klarifikasi.
- **PII:** nama, NIK, alamat, nomor telepon, tanggal lahir tidak disimpan; log anonim.
- **RAGAS** adalah alat evaluasi faithfulness/answer relevance, bukan kontrol keselamatan. Kontrol keselamatan: rules + template + review klinisi.
- **Human-in-the-loop:** kader/petugas mengonfirmasi tafsir ambigu dan mengambil alih eskalasi; sistem tidak membuat keputusan klinis.
- **Etika:** consent rekaman; UU PDP No. 27/2022; Permenkes No. 24/2022; WHO (2021, 2023).

---

## 6. Evaluasi dan Target

| Aspek | Metrik | Target indikatif |
|---|---|---|
| ASR | WER/CER per usia, noise, panjang kalimat; kesalahan kritis | WER frasa terbatas ≤20%; jika tidak → teks-first |
| Retrieval | Recall@1/@3, MRR pada 50–100 query | Recall@1 ≥90% |
| Jawaban | Akurasi klinis; critical safety error; hallucination | Akurasi ≥90%; critical error = 0 |
| Usability | SUS/UMUX, task success, waktu, pemahaman audio | Task success ≥85%; SUS ≥70 |
| Program | Pre-post kader, teach-back pasien, FGD | Peningkatan signifikan + triangulasi |
| Keberlanjutan | Kader champion, SOP, monitoring | Ada penanggung jawab & jadwal 3 bulan |

---

## 7. Lisensi Model

| Model | Lisensi | Konsekuensi |
|---|---|---|
| Omnilingual ASR | Apache 2.0 | Bebas termasuk komersial |
| MMS-1B-all / MMS-TTS | CC-BY-NC 4.0 | Non-komersial; catat atribusi |
| Komodo-7B-Instruct | Llama 2 | Bersyarat; cek model card |
| BGE-M3 | MIT | Bebas termasuk komersial |

---

## 8. Referensi Kunci

- MMS: <https://www.jmlr.org/papers/volume25/23-1318/23-1318.pdf> · <https://huggingface.co/facebook/mms-1b-all>
- MMS-TTS Madura: <https://huggingface.co/facebook/mms-tts-mad>
- Omnilingual ASR: <https://github.com/facebookresearch/omnilingual-asr>
- Komodo-7B: <https://arxiv.org/abs/2403.09362>
- BGE-M3: <https://huggingface.co/BAAI/bge-m3>
- BM25/FTS5: <https://www.sqlite.org/fts5.html> · <https://doi.org/10.1561/1500000019>
- INMAD (Indonesia–Madura): <https://doi.org/10.1016/j.dib.2025.112046>
- NusaX: <https://aclanthology.org/2023.eacl-main.57>
- NusaWrites: <https://aclanthology.org/2023.ijcnlp-main.60>
- Davies (2010), *A Grammar of Madurese*
- RAGAS: <https://aclanthology.org/2024.eacl-demo.16>
- UU PDP 27/2022: <https://peraturan.bpk.go.id/Details/229798/uu-no-27-tahun-2022>
- Permenkes 24/2022: <https://peraturan.go.id/id/permenkes-no-24-tahun-2022>
- WHO AI Ethics: <https://www.who.int/publications/i/item/9789240029200>
