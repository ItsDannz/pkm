# Rencana Operasional WARAS — Bahasa Madura

**Keputusan tim:** Bahasa Madura dipilih sebagai bahasa daerah target (26 Desember 2026).  
**Skema:** PKM-PM (program pemberdayaan + media pendukung).  
**Dokumen terkait:** `analisis-ide-pkm-2027-warwas-hepabreath.md` (analisis), `riset-model-ai-dan-arsitektur-waras.md` (riset model & arsitektur).

> **Catatan:** semua bagian yang menyebut Bahasa Jawa/Blitar di dokumen sebelumnya sekarang berstatus arsip/pembanding. Dokumen ini adalah rencana operasional yang berlaku.

---

## 0. Ringkasan Perubahan dari Rencana Jawa

| Aspek | Rencana Jawa (lama) | Rencana Madura (berlaku) |
|---|---|---|
| Bahasa | Jawa (ngoko/krama) | **Madura (enjâ'-iyâ / engghi-enten / engghi-bhunten)** |
| Lokasi | Kabupaten Blitar | **Kabupaten di Madura: Bangkalan / Sampang / Pamekasan / Sumenep** |
| Mitra | Posyandu lansia Blitar | **Fasilitas layanan kesehatan (rumah sakit, puskesmas, atau posyandu)** di kabupaten terpilih |
| Nama program | WARAS | **Layanan Kesehatan Ramah Bahasa** (nama netral; "WARAS" bernuansa Jawa) |
| ASR utama | BuzzASR/javanese (Whisper fine-tune) | **MMS-1B `mad`** atau **Omnilingual ASR 300M/1B `mad_Latn`** |
| Whisper | Kandidat (fine-tune) | **Tidak dipakai** — tidak ada token Madura |
| LLM teks | Qwen3-4B/8B / Komodo | **Komodo-7B-Instruct** (mendukung Madura) |
| TTS | MMS-TTS `jav` / rekaman | **Rekaman penutur asli + MMS-TTS `mad` (eksperimental)** |
| Risiko utama | ASR lansia/bising | **ASR Madura belum tervalidasi + data tutur/ klinis langka** |

---

## 1. Mitra, Lokasi, dan Penutur Asli

### 1.1 Syarat lokasi

- Pilih **satu kabupaten** yang ada mitra nyata dan penutur asli: **Bangkalan, Sampang, Pamekasan, atau Sumenep**.
- Jika kampus di Surabaya/Jawa Timur: **Bangkalan** paling dekat (via Suramadu); Sampang/Pamekasan/Sumenep perlu cek jarak, waktu, dan biaya perjalanan.
- Pastikan lokasi **≤200 km** dari kampus sesuai panduan PKM-PM 2026.
- Mitra utama: **fasilitas layanan kesehatan (rumah sakit, puskesmas, atau posyandu) dan komunitas lansia** (surat kesediaan). Jenis mitra belum ditentukan.
- Mitra pendukung: kader, PKK, karang taruna, tokoh masyarakat.

### 1.2 Syarat penutur asli

- Minimal **2–3 penutur asli Madura** sebagai validator bahasa.
- Idealnya mencakup:
  - penutur lansia (untuk memeriksa istilah dan register yang wajar untuk pasien lansia);
  - penutur yang memahami **tingkat tutur** (enjâ'-iyâ, engghi-enten, engghi-bhunten);
  - penutur dari dialek kabupaten yang dipilih (Bangkalan/Sampang/Pamekasan/Sumenep).
- Minimal **1 klinisi** (dokter/perawat mitra) untuk validasi istilah medis dan red flags.

### 1.3 Pertanyaan yang harus dijawab sebelum menulis proposal

1. Kabupaten mana yang dipilih? Mengapa?
2. Nama fasilitas layanan kesehatan mitra (rumah sakit, puskesmas, atau posyandu)? Berapa lansia dan kader?
3. Berapa penutur asli yang bersedia? Dari usia dan desa mana?
4. Apakah tim bisa berkomunikasi dasar dalam bahasa Madura atau perlu penerjemah/validator?
5. Apakah mitra bersedia melanjutkan program setelah 5 bulan?

---

## 2. Judul dan Nama Program

### 2.1 Nama program

Gunakan nama netral: **“Layanan Kesehatan Ramah Bahasa”**. Jenis mitra (rumah sakit, puskesmas, atau posyandu) belum ditentukan.  
Hindari “WARAS” karena merupakan kata Jawa (waras = sehat) dan bisa membingungkan konteks.

### 2.2 Opsi judul (≤20 kata, tanpa akronim/brand)

1. **Pemberdayaan Kader dan Petugas Layanan Kesehatan melalui Media Dwibahasa dan Penerjemah Digital untuk Komunikasi Kesehatan Bahasa Madura di Kabupaten Bangkalan** (20 kata)
2. **Penguatan Komunikasi Kesehatan Lintas Bahasa melalui Pelatihan Kader dan Media Penerjemah Bahasa Madura di Layanan Kesehatan Kabupaten Sampang** (18 kata)
3. **Pendampingan Kader dan Petugas Layanan Kesehatan untuk Meningkatkan Pemahaman Istilah Kesehatan Pasien Berbahasa Madura di Kabupaten Pamekasan** (17 kata)
4. **Pemberdayaan Kader dan Petugas Kesehatan dalam Komunikasi Lintas Bahasa Berbasis Kamus dan Asisten Penerjemah Digital Bahasa Madura di Kabupaten Sumenep** (20 kata)

Ganti nama kabupaten sesuai mitra. Hindari kata “chatbot”, “AI”, “WARAS”, atau akronim lain di judul.

---

## 3. Stack Model AI untuk Madura (Final)

| Lapisan | Model | Ukuran | Lisensi | Alasan | Catatan risiko |
|---|---|---:|---|---|---|
| **ASR utama** | **MMS-1B-all `mad`** | 1B | CC-BY-NC 4.0 | Meta MMS mendukung `mad`; adapter per bahasa; satu model untuk banyak bahasa | Data MMS dominan bacaan/religius; kualitas percakapan lansia belum terbukti |
| **ASR alternatif** | **Omnilingual ASR 300M/1B `mad_Latn`** | 0,3B/1B | Apache 2.0 | 1.600+ bahasa; Madura ada; lebih baru; lisensi bebas | Perlu uji WER; 7B terlalu berat; klip standar ≤40 detik |
| **ASR yang tidak dipakai** | Whisper / Whisper fine-tune; Qwen3-ASR | — | — | Whisper tidak punya token Madura; Qwen3-ASR tidak mencakup Madura | — |
| **LLM teks** | **Komodo-7B-Instruct** | 7B | Llama 2 | Mendukung Indonesia + 11 bahasa daerah, termasuk **Madura**; bisa RAG | Bukan model klinis; halusinasi; lisensi Llama 2; perlu uji |
| **LLM alternatif** | Qwen3-4B/8B | 4B/8B | Apache 2.0 | Kuat untuk Indonesia/Jawa, tetapi **tidak mencantumkan Madura** | Tidak disarankan untuk Madura; hanya fallback Indonesia |
| **Retrieval** | BM25/FTS5 + BGE-M3 + RapidFuzz | — | MIT (BGE-M3) | Exact/fuzzy wajib untuk korpus kecil; BGE-M3 untuk variasi kalimat | Embedding mungkin lemah untuk Madura; jangan andalkan sendiri |
| **TTS** | **MMS-TTS `mad`** (eksperimental) + rekaman penutur asli | — | CC-BY-NC 4.0 | Tersedia untuk Madura; cocok prototipe | Pelafalan/register belum tentu tepat; rekaman lebih aman untuk frasa penting |
| **Safety** | Rules + template + guardrail | — | — | Red flag, dosis, diagnosis, PII harus deterministik | LLM tidak boleh menjawab red flag |

**Catatan lisensi:** MMS dan MMS-TTS berlisensi **CC-BY-NC 4.0** (non-komersial) — cocok untuk PKM, tidak untuk produk komersial. Omnilingual ASR **Apache 2.0**. Komodo **Llama 2**.

---

## 4. Data Bahasa Madura yang Harus Dibangun

### 4.1 Sumber yang sudah ada

- **NusaX** dan **NusaWrites**: korpus paralel umum, termasuk Madura; domain umum, bukan klinis.
- **INMAD (2025)**: ±23.086 baris / 11.548 pasangan paralel Inggris–Indonesia–Madura; **hanya register `engghi-enten`**; bukan klinis.
- **MMS/Omnilingual**: data tutur untuk latihan ASR; bukan data klinis.
- **Belum ada** korpus klinis Madura yang tervalidasi untuk anamnesis/edukasi pasien.

### 4.2 Korpus yang harus dibuat

| Komponen | Target |
|---|---|
| Istilah/frasa klinis | 100–150 entri prioritas: keluhan umum, hipertensi, diabetes, red flags, instruksi obat umum |
| Alur dialog | 20–30 skenario (keluhan, tanya istilah, edukasi, latihan kader, red flag) |
| Audio | 50–100 rekaman penutur asli (2–3 penutur; pria/wanita; lansia) |
| Pengguna uji | 10–20 kader/lansia |
| Register | Label `enjâ'-iyâ`, `engghi-enten`, `engghi-bhunten`; pilih yang sopan untuk lansia |
| Validasi | 2–3 penutur asli + 1–2 klinisi; catat kesepakatan |
| Red flags | Daftar gejala bahaya dalam bahasa Madura + padanan Indonesia |

### 4.3 Skema data minimal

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

Jangan mengarang istilah Madura di proposal sebelum divalidasi penutur asli; gunakan placeholder yang jelas.

---

## 5. Arsitektur Singkat (sama seperti dokumen riset)

```
HP/PWA
  │ teks/suara
  ▼
API FastAPI
  ▼
Orchestrator
  ├─ normalisasi + pilih bahasa
  ├─ safety filter (red flag, dosis, diagnosis, PII)
  ├─ intent
  ├─ retrieval (BM25/FTS5 + BGE-M3 + fuzzy)
  ├─ LLM opsional (Komodo-7B, hanya dengan konteks retrieval)
  ├─ template/guardrail + disclaimer
  └─ log anonim
  ▼
Teks + audio (rekaman / MMS-TTS-mad)
```

**Alur suara Madura:**

```
Suara → ASR (MMS-1B `mad` atau Omnilingual 1B `mad_Latn`)
      → teks + confidence
      → jika rendah: minta ulangi / ketik
      → safety → intent → retrieval → jawaban
```

**Offline:** kamus, retrieval, template, audio rekaman tetap jalan. ASR/LLM opsional saat tersedia.

---

## 6. Rencana Uji ASR Madura (Wajib Sebelum Klaim)

### 6.1 Protokol

- Rekam **50–100 frasa** kesehatan umum dari **10–20 penutur asli** (lansia, pria/wanita, kondisi bising, beberapa dialek jika memungkinkan).
- Uji dua model: **MMS-1B `mad`** vs **Omnilingual ASR 300M/1B `mad_Latn`**.
- Hitung WER/CER; bandingkan per usia, jenis kelamin, noise, panjang kalimat.
- Uji juga pada **frasa yang mengandung istilah klinis** (setelah divalidasi).
- Simpan hasil sebagai lampiran proposal.

### 6.2 Keputusan go/no-go

- Jika WER frasa terbatas **≤20%** dan kesalahan kritis rendah → suara boleh dipakai dengan konfirmasi.
- Jika WER lebih tinggi → **teks-first**; input suara hanya untuk frasa tertentu; jangan janjikan percakapan bebas.
- Jangan mengklaim “akurat” tanpa angka WER pada penutur sasaran.

### 6.3 Evaluasi lain

- Retrieval: Recall@1/@3 pada 50–100 query.
- LLM: akurasi klinis, critical safety error = 0, hallucination rate; bandingkan retrieval-only vs retrieval+LLM.
- Usability: SUS/UMUX, task success, waktu, pemahaman audio (kader/lansia).
- Program: pre-post pengetahuan/self-efficacy kader, teach-back pasien, FGD.

---

## 7. Rencana 5 Bulan

| Bulan | Fokus | Milestone |
|---|---|---|
| 1 | Mitra, penutur asli, etik, korpus | Surat mitra; 2–3 validator; 100–150 frasa; protokol etik; baseline; uji awal MMS/Omni |
| 2 | Media & chatbot | Kamus digital, retrieval, safety, UI PWA; rekaman audio; integrasi ASR; uji internal |
| 3 | Pelatihan & uji coba | Pelatihan kader; uji usability 10–20 pengguna; perbaikan; mulai pendampingan |
| 4 | Pendampingan & evaluasi | Pilot di mitra layanan; log anonim; pre-post; teach-back; FGD |
| 5 | Finalisasi & serah terima | Buku Pedoman Mitra; SOP; laporan; video; artikel/poster; monitoring 3 bulan |

**Catatan:** jika ASR Madura belum memadai pada bulan 2–3, luncurkan versi **teks + audio** dulu; suara menjadi fitur opsional.

---

## 8. Risiko Khusus Madura

| Risiko | Mitigasi |
|---|---|
| ASR Madura tidak akurat | Uji MMS vs Omnilingual; batasi frasa; konfirmasi; fallback teks; jangan janjikan suara bebas |
| Data tutur Madura langka | Kumpulkan sendiri 50–100 rekaman; kolaborasi dengan penutur asli; mulai dari bacaan terkontrol |
| Hanya ada data `engghi-enten` di INMAD | Bangun label register sendiri; validator penutur asli; jangan mengandalkan INMAD untuk klinis |
| Register salah | Enjâ'-iyâ untuk akrab; engghi-enten/bhunten untuk lansia; uji kesopanan |
| Lisensi NC (MMS) | PKM non-komersial; catat; gunakan Omnilingual (Apache 2.0) sebagai alternatif |
| Tim tidak fasih Madura | Wajib validator/co-facilitator penutur asli; pelatihan singkat; uji coba awal |
| Mitra jauh | Pilih kabupaten terdekat; cek 200 km; atur jadwal kunjungan |
| Klaim “pertama” berlebihan | Gunakan “sejauh penelusuran kami, belum banyak/belum ditemukan” |

---

## 9. Tindakan 14 Hari

- [ ] Pilih kabupaten + nama fasilitas layanan kesehatan mitra (rumah sakit, puskesmas, atau posyandu); minta surat kesediaan.
- [ ] Rekrut 2–3 penutur asli Madura (termasuk lansia) + 1 klinisi.
- [ ] Kumpulkan 50 frasa awal dan 20 penutur uji untuk WER.
- [ ] Uji MMS-1B `mad` dan Omnilingual 1B `mad_Latn` pada 30–50 frasa.
- [ ] Susun protokol etik dan consent (rekaman suara).
- [ ] Tetapkan judul final (ganti nama kabupaten).
- [ ] Susun anggaran perjalanan/lapangan (Madura) dan jadwal 5 bulan.
- [ ] Hapus semua placeholder “WARAS/Blitar/Jawa” dari calon proposal.

---

## 10. Sumber

1. MMS-1B-all — https://huggingface.co/facebook/mms-1b-all
2. MMS language coverage (`mad`, `jav`) — https://dl.fbaipublicfiles.com/mms/misc/language_coverage_mms.html
3. MMS paper — https://www.jmlr.org/papers/volume25/23-1318/23-1318.pdf
4. MMS-TTS Madura — https://huggingface.co/facebook/mms-tts-mad
5. Omnilingual ASR — https://github.com/facebookresearch/omnilingual-asr
6. Omnilingual ASR blog — https://ai.meta.com/blog/omnilingual-asr-advancing-automatic-speech-recognition
7. Komodo-7B — https://arxiv.org/abs/2403.09362
8. Komodo-7B base — https://huggingface.co/Yellow-AI-NLP/komodo-7b-base
9. INMAD dataset — https://doi.org/10.1016/j.dib.2025.112046
10. NusaX — https://aclanthology.org/2023.eacl-main.57
11. NusaWrites — https://aclanthology.org/2023.ijcnlp-main.60
12. Madurese speech levels — Davies (2010), *A Grammar of Madurese*; LINGTERSA (2023) — https://talenta.usu.ac.id/lingtersa/article/view/10765
13. BGE-M3 — https://huggingface.co/BAAI/bge-m3
14. RAGAS — https://aclanthology.org/2024.eacl-demo.16
15. UU PDP 27/2022 — https://peraturan.bpk.go.id/Details/229798/uu-no-27-tahun-2022
16. Permenkes 24/2022 — https://peraturan.go.id/id/permenkes-no-24-tahun-2022
